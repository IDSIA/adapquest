# Progressive Enhancement & Session Management

How the system evolves assessment confidence as more questions are answered.

---

## Session Lifecycle

### 1. Initialization (t=0)

```
Client → GET /survey/init/{accessCode}

Server:
  1. Create Session record (token, start time)
  2. Load Survey configuration
  3. Parse Bayesian model (UAI format)
  4. Create Agent instance
  5. Query all skills with empty observations

Initial State:
  observations = {}  (no evidence)
  All skills at maximum entropy (P = uniform distribution)

Example for 3-state skill "Java":
  P(Java=Beginner) = 0.33
  P(Java=Intermediate) = 0.33
  P(Java=Advanced) = 0.34
  Entropy H = -Σ p*log(p) = 1.0 (maximum uncertainty)

Response:
  {token, surveyId, start, remaining}
```

---

### 2. First Question (t=1)

```
Client → GET /survey/question/{token}

Server:
  Agent: next()
    → Check mandatoryQuestions queue
    → If empty: nextQuestion() (adaptive)

Since all skills have equal entropy (1.0):
  - All skills equally uncertain
  - Questions selected by skill order or randomly
  - First question typically demographic/prerequisite

Example:
  Question: "Have you programmed in Java before?"
  Answers:
    - Yes → variable=1, state=1
    - No → variable=1, state=0

Response:
  {id: 1, question: "...", answers: [...], score: 0.5}
```

---

### 3. First Answer (t=2)

```
Client → POST /survey/answer/{token} {question: 1, answer: "Yes"}

Server:
  1. Lookup QuestionAnswer: variable=1, state=1
  2. Update observations: observations[1] = 1
  3. Query all skills with new evidence

Updated State:
  P(Java=Beginner) = 0.2   (decreased)
  P(Java=Intermediate) = 0.5 (increased)
  P(Java=Advanced) = 0.3   (increased)
  Entropy H = 0.85 (reduced from 1.0)

  P(Python) still = [0.33, 0.33, 0.34] (no info yet)
  Entropy H = 1.0

State History:
  State 0: {Java: 1.0, Python: 1.0, SQL: 1.0}, totalAnswers: 0
  State 1: {Java: 0.85, Python: 1.0, SQL: 1.0}, totalAnswers: 1

Observation: Entropy decreased by 0.15 (information gained)
```

---

### 4. Subsequent Questions (t=3, 4, 5, ...)

Each answer:
1. Updates `observations` map
2. Reduces entropy for relevant skills
3. Triggers recomputation of all skill distributions
4. Generates new `State` snapshot
5. Recalculates information gain for remaining questions

**Typical Progression:**

```
Answer 1:  observations = {1: 1}
           Java entropy: 1.0 → 0.85

Answer 2:  observations = {1: 1, 5: 2}
           Java entropy: 0.85 → 0.65

Answer 3:  observations = {1: 1, 5: 2, 10: 1}
           Java entropy: 0.65 → 0.45

Answer 4:  observations = {1: 1, 5: 2, 10: 1, 15: 0}
           Java entropy: 0.45 → 0.35

...

Answer 10: observations = {...}
           Java entropy: 0.35 → 0.15  (high confidence)
```

**Entropy Reduction Curve:**

```
Entropy
1.0 │●
    │ ●
0.8 │  ●
    │   ●
0.6 │    ●
    │      ●
0.4 │        ●
    │          ●
0.2 │            ●●●●
    │
0.0 └────────────────────────→ Questions Answered
    0  2  4  6  8  10 12 14 16
```

**Typical pattern:** Fast reduction initially, then plateaus.

---

## Context Building

### How Previous Answers Affect Next Questions

#### Conditional Probabilities

**Bayesian Network Example:**

```
       Skill: Java
         /    \
        /      \
       Q1      Q2      Q3
   "Experience" "OOP" "Polymorphism"
```

**After answering Q1 ("Yes" to experience):**

```
P(Java=Beginner | Q1=Yes) = 0.2
P(Java=Intermediate | Q1=Yes) = 0.5
P(Java=Advanced | Q1=Yes) = 0.3

Information gain for Q2 (OOP):
  Current H(Java) = 0.85

  If user answers Q2 correctly (state=2):
    P(Java=Beginner | Q1=Yes, Q2=Correct) = 0.05
    P(Java=Intermediate | Q1=Yes, Q2=Correct) = 0.35
    P(Java=Advanced | Q1=Yes, Q2=Correct) = 0.60
    H(Java | Q2=Correct) = 0.55

  If user answers Q2 incorrectly (state=0):
    P(Java=Beginner | Q1=Yes, Q2=Wrong) = 0.70
    P(Java=Intermediate | Q1=Yes, Q2=Wrong) = 0.25
    P(Java=Advanced | Q1=Yes, Q2=Wrong) = 0.05
    H(Java | Q2=Wrong) = 0.65

  Expected H after Q2:
    E[H(Java | Q2)] = P(Correct) * 0.55 + P(Wrong) * 0.65
                    = 0.5 * 0.55 + 0.5 * 0.65 = 0.60

  Info Gain = 0.85 - 0.60 = 0.25
```

**Q2 is selected because it has high info gain.**

---

#### Direct Evidence Cascading

**File:** `QuestionAnswer.observe()`

```java
public void observe(TIntIntMap observations) {
    // Primary evidence
    observations.put(variable, state);

    // Cascading evidence
    if (directEvidence) {
        for (int i = 0; i < directEvidenceVariables.size(); i++) {
            observations.put(
                directEvidenceVariables.get(i),
                directEvidenceStates.get(i)
            );
        }
    }
}
```

**Example:**

```
Question: "Years of Java experience?"
Answers:
  - "0-1 years" → Beginner
    directEvidence: Set Q5=0, Q8=0 (no advanced topics)

  - "5+ years" → Advanced
    directEvidence: Set Q5=1, Q8=1 (assume advanced knowledge)
```

**Impact:** One answer provides evidence for multiple variables, accelerating convergence.

---

## Profile Building

### Aggregation Across Skills

**State Structure:**

```java
public class State {
    private Map<String, Double> score;           // Skill → entropy
    private Map<String, double[]> probabilities; // Skill → P distribution
    private Map<String, Long> questionsPerSkill; // Skill → count
    private Set<String> skillCompleted;          // Completed skills
    private Double scoreAverage;                 // Mean entropy
    private Integer totalAnswers;
}
```

**Example State Evolution:**

```json
State 0 (t=0):
{
  "score": {"Java": 1.0, "Python": 1.0, "SQL": 1.0},
  "probabilities": {
    "Java": [0.33, 0.33, 0.34],
    "Python": [0.33, 0.33, 0.34],
    "SQL": [0.33, 0.33, 0.34]
  },
  "questionsPerSkill": {"Java": 0, "Python": 0, "SQL": 0},
  "skillCompleted": [],
  "scoreAverage": 1.0,
  "totalAnswers": 0
}

State 5 (t=5):
{
  "score": {"Java": 0.45, "Python": 0.85, "SQL": 1.0},
  "probabilities": {
    "Java": [0.05, 0.70, 0.25],      // High confidence: Intermediate
    "Python": [0.40, 0.35, 0.25],    // Some info
    "SQL": [0.33, 0.33, 0.34]        // No info yet
  },
  "questionsPerSkill": {"Java": 3, "Python": 2, "SQL": 0},
  "skillCompleted": [],
  "scoreAverage": 0.77,
  "totalAnswers": 5
}

State 15 (t=15):
{
  "score": {"Java": 0.15, "Python": 0.25, "SQL": 0.35},
  "probabilities": {
    "Java": [0.02, 0.85, 0.13],      // Very high confidence
    "Python": [0.10, 0.20, 0.70],    // High confidence: Advanced
    "SQL": [0.20, 0.60, 0.20]        // Medium confidence
  },
  "questionsPerSkill": {"Java": 6, "Python": 5, "SQL": 4},
  "skillCompleted": ["Java"],         // Java completed (H < threshold)
  "scoreAverage": 0.25,               // Low average = high overall confidence
  "totalAnswers": 15
}
```

**Key Metrics:**

1. **Per-Skill Entropy:** How certain we are about each skill
2. **Average Entropy:** Overall assessment confidence
3. **Questions Per Skill:** Ensures balanced coverage
4. **Skill Completed:** Skills no longer need questions

---

## Completeness Detection

### Stopping Criteria (Priority Order)

**File:** `AgentPreciseAdaptive.checkStop()`

```java
1. questions.isEmpty() → COMPLETE
   "No more questions available"

2. questionsDone >= questionTotalMax → COMPLETE
   "Maximum questions reached"

3. globalMeanScore outside [lowerThreshold, upperThreshold] → COMPLETE
   "Assessment converged (high confidence)"

4. questionsDone < questionTotalMin AND validSkillsExist → INCOMPLETE
   "Need more questions for minimum coverage"

5. allSkillsDepleted → COMPLETE
   "All skills assessed sufficiently"

Otherwise → INCOMPLETE
   "Continue asking questions"
```

### Practical Examples

#### Example 1: Early Convergence

```
Config:
  questionTotalMin = 5
  questionTotalMax = 20
  globalMeanScoreUpperThreshold = 0.3

Progress:
  Q1-Q5: meanScore = 0.7 → Continue (below min)
  Q6: meanScore = 0.5 → Continue
  Q7: meanScore = 0.35 → Continue
  Q8: meanScore = 0.25 → STOP (below upper threshold)

Result: 8 questions (well below max)
```

#### Example 2: Uncertain Assessment

```
Config:
  questionTotalMin = 5
  questionTotalMax = 20
  globalMeanScoreUpperThreshold = 0.3
  globalMeanScoreLowerThreshold = 0.2

Progress:
  Q1-Q5: meanScore = 0.7 → Continue
  Q6-Q10: meanScore = 0.5 → Continue
  Q11-Q15: meanScore = 0.4 → Continue
  Q16-Q20: meanScore = 0.35 → STOP (max reached)

Result: 20 questions (uncertainty remains high)
Reason: User may be inconsistent, or model is poor
```

#### Example 3: Per-Skill Completion

```
Config:
  questionPerSkillMax = 5
  scoreUpperThreshold = 0.3

Progress:
  Java: Q1-Q3, H=0.45 → Q4, H=0.25 → STOP (Java complete)
  Python: Q5-Q7, H=0.50 → Q8, H=0.30 → Q9, H=0.28 → STOP
  SQL: Q10-Q14, H=0.40 → STOP (max per skill reached)

Result: Java completed early (high confidence)
        Python completed normally
        SQL forced stop (max questions)
```

---

## Dynamic Question Generation

### Question Availability Updates

**Initial State:**

```java
questionsAvailablePerSkill = {
  Java: [Q1, Q2, Q3, Q4, Q5],
  Python: [Q6, Q7, Q8, Q9, Q10],
  SQL: [Q11, Q12, Q13]
}
questionsDonePerSkill = {
  Java: [],
  Python: [],
  SQL: []
}
```

**After answering Q1 (Java question):**

```java
questionsAvailablePerSkill = {
  Java: [Q2, Q3, Q4, Q5],      // Q1 removed
  Python: [Q6, Q7, Q8, Q9, Q10],
  SQL: [Q11, Q12, Q13]
}
questionsDonePerSkill = {
  Java: [Q1],                   // Q1 added
  Python: [],
  SQL: []
}
```

**File:** `AgentGeneric.register()`

```java
private void register(Question question) {
    currentQuestion = question;
    answered = false;

    questions.remove(question);  // Remove from global pool

    // Remove from per-skill pool
    for (Skill skill : question.getSkills()) {
        questionsAvailablePerSkill.get(skill).remove(question);
    }
}
```

**On answer submission:**

```java
public void check(Answer answer) {
    answered = true;
    questionsDone.add(currentQuestion);

    // Add to per-skill done list
    for (Skill skill : currentQuestion.getSkills()) {
        questionsDonePerSkill.get(skill).add(currentQuestion);
    }

    // Update observations
    answer.getQuestionAnswer().observe(observations);
}
```

---

## Visualization of Progression

### D3.js Chart

**File:** `charts.js`

```javascript
// Fetch state history
d3.json(`/survey/states/${token}`)
  .then(states => {
    const data = states.map(state => ({
      x: state.totalAnswers,
      y: state.scoreAverage
    }));

    // Plot entropy over time
    const line = d3.line()
      .x(d => xScale(d.x))
      .y(d => yScale(d.y));

    svg.append("path")
      .datum(data)
      .attr("d", line)
      .attr("stroke", "steelblue");
  });
```

**Typical Chart:**

```
Entropy
1.0 │●
    │ ●
0.8 │  ●●
    │    ●
0.6 │     ●
    │      ●●
0.4 │        ●
    │         ●●
0.2 │           ●●●
    │
0.0 └──────────────────→ Questions
    0  2  4  6  8  10 12
```

**Insights:**

- Steep slope: Fast learning (informative questions)
- Plateau: Slow learning (uninformative questions or ceiling reached)
- Jagged: Inconsistent answers or confusing questions

---

## Context Passing Between Questions

### Observations Map

**Data Structure:** `TIntIntMap` (primitive int map from GNU Trove)

```java
TIntIntMap observations = new TIntIntHashMap();

// After each answer
observations.put(questionVariable, answerState);

// Passed to inference engine
BayesianFactor P_S = inference.query(model, observations, skillVariable);
```

**Example:**

```java
observations = {
  1: 1,    // Q1 = Yes (has experience)
  5: 2,    // Q5 = Correct (knows OOP)
  10: 1,   // Q10 = Intermediate answer
  15: 0,   // Q15 = Wrong answer
  20: 1    // Q20 = Yes
}
```

**All accumulated evidence used for ALL subsequent queries.**

---

## Recovery & Resume

### Session Persistence

**Database:**

```sql
-- Session persists
SELECT * FROM session WHERE token = 'abc123';

-- State history persists
SELECT * FROM state WHERE session_id = 1 ORDER BY creation ASC;

-- Answers persist
SELECT * FROM answer WHERE session_id = 1 ORDER BY creation ASC;
```

**Agent does NOT persist** (in-memory only).

### Recovery Implementation (Proposed)

```java
public Agent recoverAgent(Session session) {
    Survey survey = session.getSurvey();
    Agent agent = createAgent(survey, null);

    // Restore all answers
    List<Answer> answers = answerRepository.findAllBySessionOrderByCreationAsc(session);
    for (Answer answer : answers) {
        agent.check(answer);
    }

    return agent;
}
```

**Not currently implemented** but straightforward to add.

---

## Summary

### How System Evolves

1. **Initialization:** All skills at max entropy (uniform prior)
2. **First Questions:** Mandatory or random (no prior information)
3. **Observation Accumulation:** Each answer updates evidence map
4. **Probability Updates:** Bayesian inference recalculates all skills
5. **Question Selection:** Next question chosen by max info gain
6. **Entropy Reduction:** Confidence increases with each answer
7. **Convergence Check:** Stopping criteria evaluated after each answer
8. **Completion:** Survey ends when criteria met or questions exhausted

### Key Mechanisms

- ✅ **Bayesian Inference:** Updates probabilities given evidence
- ✅ **Information Gain:** Selects most informative questions
- ✅ **State Snapshots:** Complete history tracking
- ✅ **Stopping Criteria:** Multiple configurable conditions
- ✅ **Skill Validity:** Per-skill and global constraints
- ✅ **Context Passing:** Observations map shared across all queries
- ⚠️ **Recovery:** Database supports it, code doesn't implement it

### Adaptation for DSPy/LLM

Replace Bayesian inference with LLM prompts:

```python
# Instead of: P(Skill | observations)
# Use:
prompt = f"""
Based on previous answers:
{format_observations(observations)}

Estimate skill level for "{skill.name}".
Respond with confidence (0-1) and distribution.
"""
skill_assessment = llm(prompt)
```

**Keep everything else the same:** State snapshots, stopping criteria, session management.
