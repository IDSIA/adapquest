# Adaptive Logic Deep Dive

**⭐ CRITICAL: This is the heart of the adaptive questionnaire system**

---

## Table of Contents

1. [Overview](#overview)
2. [Core Algorithm](#core-algorithm)
3. [Mathematical Foundation](#mathematical-foundation)
4. [Implementation Details](#implementation-details)
5. [Decision Inputs](#decision-inputs)
6. [Confidence & Completeness](#confidence--completeness)
7. [Branching Logic](#branching-logic)
8. [Pseudocode](#pseudocode)
9. [Code Walkthrough](#code-walkthrough)

---

## Overview

AdapQuest uses **Bayesian inference** combined with **information gain** metrics to select the optimal next question. This is NOT a heuristic or rule-based system—it's grounded in probability theory and information theory.

### Key Concept

The system maintains a **probability distribution** over each skill variable. After each answer, it updates these distributions using **Bayesian conditioning**. The next question is chosen to **maximize the expected reduction in entropy** (uncertainty).

---

## Core Algorithm

**File:** `AgentPreciseAdaptive.java:135-186`

```java
@Override
public Question nextQuestion() throws SurveyException {
    Question nextQuestion = null;
    double maxIG = -Double.MAX_VALUE;

    // Iterate over all skills
    for (Skill skill : skills) {
        Integer S = skill.getVariable();

        // Query current skill distribution: P(S | evidence)
        BayesianFactor PS = inference.query(model, observations, S);
        double HS = scoring.score(PS);  // Current entropy/uncertainty

        if (!isSkillValid(skill, HS)) {
            continue;  // Skip invalid skills
        }

        // Evaluate all available questions for this skill
        for (Question question : questionsAvailablePerSkill.get(skill)) {
            Integer Q = question.getVariable();

            // Query question distribution: P(Q | evidence)
            BayesianFactor PQ = inference.query(model, observations, Q);
            int numStates = model.getSize(Q);

            double HSQ = 0;  // Expected conditional entropy

            // For each possible answer to this question
            for (int i = 0; i < numStates; i++) {
                // Create hypothetical observations: "What if user answers state i?"
                TIntIntMap qi = new TIntIntHashMap(observations);
                question.getQuestionAnswer(Q, i).observe(qi);

                // Query skill distribution given this answer: P(S | evidence + Q=i)
                BayesianFactor PSqi = inference.query(model, qi, S);
                double Pqi = PQ.getValue(i);  // Probability of answer state i
                double HSqi = scoring.score(PSqi);  // Entropy of S given Q=i
                HSqi = Double.isNaN(HSqi) ? 0.0 : HSqi;

                // Weighted conditional entropy
                HSQ += HSqi * Pqi;
            }

            // Information Gain = current entropy - expected entropy after answer
            double infoGain = Math.max(0, HS - HSQ);
            question.setScore(infoGain);

            logger.debug("skill={} question={} infoGain={}",
                skill.getName(), question.getName(), infoGain);

            // Track best question
            if (infoGain > maxIG) {
                maxIG = infoGain;
                nextQuestion = question;
            }
        }
    }

    if (nextQuestion == null)
        throw new SurveyException("No valid question found!");

    return nextQuestion;
}
```

---

## Mathematical Foundation

### Entropy-Based Scoring (Default)

**File:** `ScoringFunctionExpectedEntropy.java`

```java
score(P) = H(P) = -Σ P(s) * log₂(P(s))
```

- **High entropy** (H ≈ 1): Maximum uncertainty, don't know the skill level
- **Low entropy** (H ≈ 0): High certainty, confident about skill level

### Information Gain

```
IG(Q, S) = H(S) - E[H(S|Q)]

Where:
  H(S) = current entropy of skill S
  E[H(S|Q)] = expected entropy after asking question Q
            = Σ P(Q=i) * H(S | Q=i)
```

**Interpretation:**
- **High IG**: Question will significantly reduce uncertainty
- **Low IG**: Question won't tell us much new information

### Mode-Based Scoring (Alternative)

**File:** `ScoringFunctionBayesianMode.java`

```java
score(P) = argmax_s P(s)  // Index of most likely state
```

Used when you want to track the most likely skill level rather than uncertainty.

---

## Implementation Details

### Inference Engine

**File:** `InferenceLBP.java`

Uses **Loopy Belief Propagation** from the CreMA library:

```java
@Override
public BayesianFactor query(DAGModel<BayesianFactor> model,
                             TIntIntMap observations,
                             int variable) {
    LoopyBeliefPropagation<BayesianFactor> lbp =
        new LoopyBeliefPropagation<>();

    return lbp.query(model, observations, variable);
}
```

**Complexity:** O(iterations × edges × states²) per query

**Key Point:** The algorithm performs MANY queries:
- One query per skill to get H(S)
- One query per question to get P(Q)
- One query per question per answer state to get P(S|Q=i)

For a survey with:
- 5 skills
- 20 questions per skill (100 total)
- 4 answer states per question

**Queries per call to nextQuestion():** ≈ 5 + 100 + (100 × 4) = **505 inference queries**

This is the performance bottleneck.

---

## Decision Inputs

### Primary Inputs

| Input | Type | Source | Purpose |
|-------|------|--------|---------|
| **observations** | `TIntIntMap` | Accumulated answers | Evidence: {variable → state} |
| **model** | `DAGModel<BayesianFactor>` | Survey configuration | Bayesian network structure |
| **skills** | `List<Skill>` | Survey | Target assessment variables |
| **questionsAvailablePerSkill** | `Map<Skill, List<Question>>` | Agent state | Remaining questions per skill |
| **questionsDone** | `List<Question>` | Agent state | Already asked questions |

### Secondary Inputs (Constraints)

| Parameter | Type | Default | Effect |
|-----------|------|---------|--------|
| `questionPerSkillMin` | Integer | 0 | Forces asking minimum questions per skill |
| `questionPerSkillMax` | Integer | MAX_INT | Caps questions per skill |
| `scoreUpperThreshold` | Double | 1.0 | Stop if skill score too high (mastered) |
| `scoreLowerThreshold` | Double | 0.0 | Stop if skill score too low (failed) |
| `questionTotalMin` | Integer | 0 | Minimum total questions |
| `questionTotalMax` | Integer | MAX_INT | Maximum total questions |

### Derived Inputs

- **Current skill entropy:** `H(S) = scoring.score(P(S | observations))`
- **Question probability:** `P(Q | observations)`
- **Hypothetical skill entropy:** `H(S | Q=i)` for each answer state i

---

## Confidence & Completeness

### Confidence Score

There is NO explicit "confidence score" field. Instead, **entropy is the confidence metric**:

```java
Confidence = 1 - H(S)

Where:
  H(S) ∈ [0, 1] (normalized entropy)

Interpretation:
  Confidence = 0.9 → High confidence (H = 0.1, low uncertainty)
  Confidence = 0.1 → Low confidence (H = 0.9, high uncertainty)
```

To extract confidence:

```java
State state = manager.getState(surveyData);
Map<String, Double> scores = state.getScore();  // Skill name → score

// If using entropy scoring (default):
double entropy = scores.get("ProgrammingSkill");  // e.g., 0.2
double confidence = 1.0 - entropy;  // 0.8 = 80% confident
```

### Completeness Metric

**File:** `AgentPreciseAdaptive.checkStop():88-132`

The survey is "complete" when `checkStop()` returns `true`:

```java
public boolean checkStop() {
    // 1. No more questions?
    if (questions.isEmpty()) return true;

    // 2. Too many questions asked?
    if (questionsDone.size() >= survey.getQuestionTotalMax()) return true;

    // 3. Not enough questions AND valid skills remain?
    if (questionsDone.size() < survey.getQuestionTotalMin()
        && skills.stream().anyMatch(this::isSkillValid)) {
        return false;  // Keep going
    }

    // 4. Check global mean score threshold
    double meanScore = skills.stream()
        .mapToDouble(skill -> {
            BayesianFactor pS = inference.query(model, observations, skill.getVariable());
            return scoring.score(pS);
        })
        .average()
        .orElse(0.0);

    if (meanScore < survey.getGlobalMeanScoreLowerThreshold()
        || meanScore > survey.getGlobalMeanScoreUpperThreshold()) {
        return true;  // Mean score outside acceptable range
    }

    // 5. All skills depleted?
    return questionsAvailablePerSkill.values().stream().allMatch(Collection::isEmpty);
}
```

**Completeness Indicators:**

1. ✅ All questions exhausted
2. ✅ Max total questions reached
3. ✅ Global mean score converged (outside [lower, upper] threshold)
4. ✅ All skills completed (no valid skills remaining)

---

## Branching Logic

### Skill Validity Rules

**File:** `AgentPreciseAdaptive.isSkillValid():33-85`

A skill is considered **valid** (eligible for more questions) if:

```java
public boolean isSkillValid(Skill skill, double score) {
    Long questionsDone = questionsDonePerSkill.get(skill).size();

    // Condition 1: Must have questions available
    if (questionsAvailablePerSkill.get(skill).isEmpty()) {
        return false;  // ❌ No questions left
    }

    // Condition 2: Below minimum questions? Keep asking
    if (questionsDone <= survey.getQuestionPerSkillMin()) {
        return true;  // ✅ Need more questions for coverage
    }

    // Condition 3: Above maximum questions? Stop
    if (questionsDone > survey.getQuestionPerSkillMax()) {
        return false;  // ❌ Too many questions for this skill
    }

    // Condition 4: Below total minimum? Keep asking
    if (this.questionsDone.size() < survey.getQuestionTotalMin()) {
        return true;  // ✅ Need more total questions
    }

    // Condition 5: Score outside acceptable range? Stop
    if (score > survey.getScoreUpperThreshold()) {
        return false;  // ❌ Skill mastered (high confidence, low entropy)
    }
    if (score < survey.getScoreLowerThreshold()) {
        return false;  // ❌ Skill failed (high confidence, high entropy)
    }

    return true;  // ✅ Skill is valid
}
```

### Skip Logic

**Implicit Skip Logic:**

Questions are "skipped" if their skill is invalid:

```java
for (Skill skill : skills) {
    if (!isSkillValid(skill, HS)) {
        continue;  // ⏭️ Skip all questions for this skill
    }
    // ... evaluate questions for valid skill
}
```

**Explicit Skip Logic (Mandatory Questions):**

**File:** `AgentGeneric.next():206-229`

```java
public Question next() throws SurveyException {
    if (!answered && currentQuestion != null) {
        return currentQuestion;  // Wait for current answer
    }

    if (finished) {
        throw new SurveyException("Finished");
    }

    Question next;

    // Priority 1: Mandatory questions first
    if (!mandatoryQuestions.isEmpty()) {
        next = mandatoryQuestions.poll();  // FIFO queue
    } else {
        // Priority 2: Adaptive selection
        next = nextQuestion();  // Calls AgentPreciseAdaptive.nextQuestion()
    }

    register(next);  // Mark as current/done
    return next;
}
```

**Key Insight:** Mandatory questions are asked BEFORE any adaptive logic runs. This ensures demographic/prerequisite questions come first.

---

## Pseudocode

```python
# Initialization
observations = {}  # Empty evidence
mandatoryQuestions = Queue(questions.filter(q => q.mandatory))
questionsAvailable = questions.filter(q => !q.mandatory)
finished = False

# Main Loop
while not finished:
    # Get next question
    if mandatoryQuestions.not_empty():
        question = mandatoryQuestions.dequeue()
    else:
        question = select_adaptive_question()

    # Present to user
    answer = display_and_wait(question)

    # Update observations
    observations[question.variable] = answer.state

    # Add any direct evidence
    if answer.directEvidence:
        for (var, state) in answer.directEvidenceVariables:
            observations[var] = state

    # Check stopping criteria
    finished = check_stop()

# Adaptive Question Selection
def select_adaptive_question():
    best_question = None
    max_info_gain = -∞

    for skill in skills:
        # Current skill uncertainty
        P_S = inference.query(model, observations, skill.variable)
        H_S = entropy(P_S)

        # Skip invalid skills
        if not is_skill_valid(skill, H_S):
            continue

        for question in questions_available[skill]:
            # Expected uncertainty after asking this question
            P_Q = inference.query(model, observations, question.variable)
            expected_H_S_given_Q = 0

            for answer_state in question.answer_states:
                # Hypothetical: "What if answer is state i?"
                temp_obs = observations.copy()
                temp_obs[question.variable] = answer_state

                P_S_given_Q = inference.query(model, temp_obs, skill.variable)
                H_S_given_Q = entropy(P_S_given_Q)

                prob_answer = P_Q[answer_state]
                expected_H_S_given_Q += prob_answer * H_S_given_Q

            # Information gain
            info_gain = H_S - expected_H_S_given_Q

            if info_gain > max_info_gain:
                max_info_gain = info_gain
                best_question = question

    return best_question

# Stopping Criteria
def check_stop():
    # Hard limits
    if len(questions_available) == 0:
        return True
    if len(questions_done) >= max_total_questions:
        return True

    # Soft limits
    if len(questions_done) < min_total_questions:
        if any(is_skill_valid(s) for s in skills):
            return False  # Keep going

    # Global score threshold
    mean_score = mean([score(skill) for skill in skills])
    if mean_score < lower_threshold or mean_score > upper_threshold:
        return True

    # All skills depleted
    if all(len(questions_available[s]) == 0 for s in skills):
        return True

    return False

# Skill Validity
def is_skill_valid(skill, current_score):
    questions_done = count(questions_done_per_skill[skill])

    if len(questions_available[skill]) == 0:
        return False
    if questions_done <= min_per_skill:
        return True
    if questions_done > max_per_skill:
        return False
    if len(all_questions_done) < min_total:
        return True
    if current_score > upper_threshold or current_score < lower_threshold:
        return False

    return True
```

---

## Code Walkthrough

### Example Scenario

**Setup:**
- 2 skills: "Java", "Python"
- 4 questions per skill
- Entropy scoring
- No constraints (all defaults)

**Step 1: User answers first question**

```java
// Initial state
observations = {}  // Empty

// First question (mandatory or first adaptive selection)
Question q1 = agent.next();
// Suppose q1 is about Java, variable=10

// User answers: "Beginner" (state=0)
observations.put(10, 0);  // {10 → 0}

// Save state
State s1 = agent.getState();
// s1.scores = {"Java": 0.85, "Python": 1.0}
// (Java has lower entropy now, Python still uncertain)
```

**Step 2: Select next question**

```java
// Call nextQuestion()
Question q2 = agent.nextQuestion();

// For Java skill:
BayesianFactor P_Java = inference.query(model, observations, JAVA_VAR);
// P_Java ≈ [0.7, 0.2, 0.1]  (70% beginner, 20% intermediate, 10% advanced)
double H_Java = entropy(P_Java);  // ≈ 0.85

// For Python skill:
BayesianFactor P_Python = inference.query(model, observations, PYTHON_VAR);
// P_Python ≈ [0.33, 0.33, 0.34]  (uniform, no info yet)
double H_Python = entropy(P_Python);  // ≈ 1.0 (max uncertainty)

// Both skills are valid, so evaluate all 8 questions

// Example: Evaluate Java question "What is inheritance?"
Question qJava2 = ...;
BayesianFactor P_qJava2 = inference.query(model, observations, qJava2.variable);
// P_qJava2 ≈ [0.6, 0.3, 0.1, 0.0]  (4 answer options)

// For answer state 0 (wrong answer):
TIntIntMap tempObs = observations.clone();
tempObs.put(qJava2.variable, 0);
BayesianFactor P_Java_given_wrong = inference.query(model, tempObs, JAVA_VAR);
// P_Java_given_wrong ≈ [0.9, 0.08, 0.02]
double H_Java_given_wrong = entropy(P_Java_given_wrong);  // ≈ 0.45

// Weighted:
double expectedH_Java = 0.6 * 0.45 + 0.3 * 0.5 + 0.1 * 0.8 + 0.0 * 1.0 = 0.50

// Info gain for this Java question:
double IG_Java_q2 = 0.85 - 0.50 = 0.35

// Now evaluate Python question "What is a list?"
// ... similar process ...
double IG_Python_q1 = 1.0 - 0.65 = 0.35

// Suppose IG_Python_q1 = 0.35 wins
q2 = pythonQuestion1;
```

**Key Observation:** Python questions have higher info gain initially because we know nothing about Python yet (high entropy). Once we gather some Python info, Java questions may become more valuable again.

---

## Optimization Opportunities

### Current Bottleneck

The algorithm queries the inference engine **hundreds of times** per question selection:

```
Time complexity: O(skills × questions × answer_states × inference_time)
```

For 5 skills × 20 questions × 4 states = **400 inference queries** per call to `nextQuestion()`.

### Potential Optimizations

1. **Caching:** Cache inference results for repeated queries with same observations
2. **Batch Inference:** Modify inference engine to answer multiple queries at once
3. **Approximation:** Use sampling instead of exact inference
4. **Pruning:** Only evaluate top-K questions by heuristic, then compute exact IG
5. **Parallelization:** Compute info gain for questions in parallel

**Trade-off:** AdapQuest prioritizes correctness over speed. For real-time applications, caching is the easiest win.

---

## Integration with DSPy (For Your Project)

AdapQuest uses Bayesian models. Your project uses DSPy (LLMs). Here's how to adapt:

### Replace Inference with LLM Calls

```python
# Instead of:
P_S = inference.query(model, observations, skill)

# Use:
prompt = f"""
Given previous answers:
{format_observations(observations)}

What is the probability distribution for {skill.name}?
Respond with JSON: {{"beginner": 0.X, "intermediate": 0.Y, "advanced": 0.Z}}
"""
P_S = llm(prompt)
```

### Replace Information Gain with LLM Ranking

```python
# Instead of calculating IG for each question:
questions_with_ig = [
    (q, calculate_info_gain(q, skill, observations))
    for q in available_questions
]

# Use LLM to rank:
prompt = f"""
Given previous answers: {observations}
Current skill assessment: {skill_state}

Rank these questions by how useful they'd be:
{format_questions(available_questions)}

Return top 3 question IDs.
"""
top_questions = llm(prompt)
```

### Hybrid Approach

Keep AdapQuest's structure but replace the inference engine:

1. ✅ Keep: Session management, stopping criteria, skill validity
2. 🔄 Replace: `InferenceEngine` with `DSPyInferenceEngine`
3. 🔄 Replace: `ScoringFunction` with LLM-based scoring

This lets you reuse the solid engineering patterns while using LLM intelligence.

---

## Summary

| Aspect | Implementation |
|--------|---------------|
| **Algorithm** | Information gain maximization |
| **Foundation** | Bayesian inference (Loopy Belief Propagation) |
| **Metric** | Shannon entropy (default) or mode (alternative) |
| **Input** | Accumulated observations (evidence) |
| **Output** | Single question with highest expected info gain |
| **Stopping** | Multi-criteria: limits + score thresholds |
| **Branching** | Skill validity checks + mandatory queue |
| **Performance** | O(skills × questions × states) inference queries |
| **Strengths** | Mathematically rigorous, proven algorithm |
| **Weaknesses** | Computationally expensive, requires Bayesian model |

**Golden Takeaway:** The `nextQuestion()` method is the crown jewel. The information gain calculation is production-ready and reusable for any adaptive system, even with LLM-based inference.
