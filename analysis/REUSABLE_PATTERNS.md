# Reusable Patterns & Code Gold ⭐

Extractable patterns, algorithms, and utilities that can be adapted for other adaptive questionnaire systems.

---

## Table of Contents

1. [Information Gain Calculator](#1-information-gain-calculator-)
2. [Session-Token Pattern](#2-session-token-pattern-)
3. [Multi-Agent Strategy](#3-multi-agent-strategy-)
4. [State Snapshot Pattern](#4-state-snapshot-pattern-)
5. [Stopping Criteria Chain](#5-stopping-criteria-chain-)
6. [Skill Validity Checker](#6-skill-validity-checker-)
7. [Question-Answer Mapping](#7-question-answer-mapping-)
8. [Mandatory Queue Pattern](#8-mandatory-queue-pattern-)
9. [Direct Evidence Cascading](#9-direct-evidence-cascading-)
10. [Scoring Function Strategy](#10-scoring-function-strategy-)

---

## 1. Information Gain Calculator ⭐⭐⭐⭐⭐

**Reusability: MAXIMUM**

**Location:** `AgentPreciseAdaptive.java:135-186`

### Pattern Description

Calculates expected information gain for each question by simulating all possible answers and measuring entropy reduction.

### Core Algorithm (Pseudocode)

```python
def calculate_information_gain(question, skill, current_observations):
    """
    Calculate expected information gain for a question.

    Returns: float (0 to 1, higher = more informative)
    """
    # Current uncertainty about skill
    P_skill = inference.query(model, current_observations, skill.variable)
    H_current = entropy(P_skill)

    # Expected uncertainty after asking question
    P_question = inference.query(model, current_observations, question.variable)
    H_expected = 0

    for answer_state in question.possible_states:
        # Simulate: "What if user answers with this state?"
        hypothetical_obs = current_observations.copy()
        hypothetical_obs[question.variable] = answer_state

        # Query skill uncertainty in this hypothetical scenario
        P_skill_given_answer = inference.query(model, hypothetical_obs, skill.variable)
        H_conditional = entropy(P_skill_given_answer)

        # Weight by probability of this answer
        prob_answer = P_question[answer_state]
        H_expected += prob_answer * H_conditional

    # Information gain = uncertainty reduction
    info_gain = max(0, H_current - H_expected)

    return info_gain


def entropy(probability_distribution):
    """Shannon entropy: H = -Σ p(x) * log2(p(x))"""
    H = 0
    for p in probability_distribution:
        if p > 0:
            H -= p * math.log2(p)
    return H
```

### Java Implementation

```java
public Question nextQuestion() {
    Question bestQuestion = null;
    double maxInfoGain = -Double.MAX_VALUE;

    for (Skill skill : skills) {
        BayesianFactor PS = inference.query(model, observations, skill.getVariable());
        double HS = scoring.score(PS);

        if (!isSkillValid(skill, HS)) continue;

        for (Question question : questionsAvailablePerSkill.get(skill)) {
            BayesianFactor PQ = inference.query(model, observations, question.getVariable());
            int numStates = model.getSize(question.getVariable());

            double expectedEntropy = 0;

            for (int i = 0; i < numStates; i++) {
                TIntIntMap hypotheticalObs = new TIntIntHashMap(observations);
                question.getQuestionAnswer(question.getVariable(), i).observe(hypotheticalObs);

                BayesianFactor PSgivenQ = inference.query(model, hypotheticalObs, skill.getVariable());
                double HSgivenQ = scoring.score(PSgivenQ);
                double probAnswer = PQ.getValue(i);

                expectedEntropy += probAnswer * HSgivenQ;
            }

            double infoGain = Math.max(0, HS - expectedEntropy);

            if (infoGain > maxInfoGain) {
                maxInfoGain = infoGain;
                bestQuestion = question;
            }
        }
    }

    return bestQuestion;
}
```

### Adaptation for DSPy/LLM

```python
def calculate_information_gain_llm(question, skill, conversation_history):
    """LLM-based information gain estimation"""

    # Get current skill assessment
    current_prompt = f"""
    Based on this conversation:
    {format_history(conversation_history)}

    Estimate the skill level for "{skill.name}".
    Respond with uncertainty (0-10, 10=completely uncertain).
    """
    current_uncertainty = llm(current_prompt)

    # Simulate each possible answer
    expected_uncertainty = 0
    for answer in question.possible_answers:
        hypothetical_prompt = f"""
        Based on this conversation:
        {format_history(conversation_history)}

        If the user answers "{answer.text}" to "{question.text}",
        estimate the skill level for "{skill.name}".
        Respond with uncertainty (0-10).
        """
        conditional_uncertainty = llm(hypothetical_prompt)
        prob_answer = 1.0 / len(question.possible_answers)  # Uniform prior
        expected_uncertainty += prob_answer * conditional_uncertainty

    # Information gain = uncertainty reduction
    info_gain = current_uncertainty - expected_uncertainty

    return max(0, info_gain)
```

### Key Takeaways

✅ **Generalizable:** Works with any inference engine (Bayesian, neural, LLM)
✅ **Proven:** Information-theoretic foundation
✅ **Effective:** Minimizes questions needed for accurate assessment

---

## 2. Session-Token Pattern ⭐⭐⭐⭐⭐

**Reusability: MAXIMUM**

### Pattern Description

Stateless REST API with server-side session management via UUID tokens.

### Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                   Client (Stateless)                        │
│  Stores only: token (UUID string)                           │
└────────────────────────┬────────────────────────────────────┘
                         │
                         │ HTTP + token
                         │
┌────────────────────────▼────────────────────────────────────┐
│                   Server (Stateful)                         │
│                                                              │
│  Database (Persistent):                                     │
│    ├─ Session {token, start, end, survey}                   │
│    ├─ State {scores, probabilities, timestamp}              │
│    └─ Answer {question, answer, timestamp}                  │
│                                                              │
│  Memory (Ephemeral):                                        │
│    └─ Map<token, Agent> activeSurveys                       │
│         └─ Agent {observations, questions, state}           │
└─────────────────────────────────────────────────────────────┘
```

### Code Template

```java
// Service layer
@Service
public class SessionService {
    private final SessionRepository sessions;

    public Session registerNewSession(SurveyData data) {
        String token = UUID.randomUUID().toString();
        Session session = new Session()
            .setToken(token)
            .setSurvey(data.getSurvey())
            .setStart(LocalDateTime.now())
            .setUserAgent(data.getUserAgent())
            .setRemoteAddress(data.getRemoteAddress());

        sessions.save(session);
        return session;
    }

    public Session getSession(String token) throws SessionException {
        return sessions.findByToken(token)
            .orElseThrow(() -> new SessionException("Invalid token"));
    }
}

// Manager layer
@Service
public class SurveyManagerService {
    private final Map<String, Agent> activeSurveys = new ConcurrentHashMap<>();

    public void init(SurveyData data) {
        Agent agent = createAgent(data.getSurvey());
        activeSurveys.put(data.getToken(), agent);
    }

    public Question nextQuestion(SurveyData data) {
        Agent agent = activeSurveys.get(data.getToken());
        return agent.next();
    }

    public void complete(SurveyData data) {
        activeSurveys.remove(data.getToken());
    }
}

// Controller layer
@RestController
@RequestMapping("/survey")
public class SurveyController {
    @GetMapping("/init/{code}")
    public ResponseEntity<ResponseData> initSurvey(@PathVariable String code) {
        Session session = sessionService.registerNewSession(code);
        surveyManager.init(session.getToken(), code);
        return ResponseEntity.ok(new ResponseData(session.getToken()));
    }

    @GetMapping("/question/{token}")
    public ResponseEntity<ResponseQuestion> nextQuestion(@PathVariable String token) {
        Question q = surveyManager.nextQuestion(token);
        return ResponseEntity.ok(Convert.toResponse(q));
    }

    @PostMapping("/answer/{token}")
    public ResponseEntity<Void> submitAnswer(
        @PathVariable String token,
        @RequestBody AnswerRequest request
    ) {
        surveyManager.checkAnswer(token, request);
        return ResponseEntity.ok().build();
    }
}
```

### Key Benefits

✅ **Stateless Client:** No complex state management on client
✅ **Simple Auth:** Token is the only credential
✅ **Scalable (with modification):** Move `activeSurveys` to Redis for horizontal scaling
✅ **Secure:** UUIDs are non-guessable

### Horizontal Scaling Modification

```java
// Replace in-memory map with Redis
@Service
public class SurveyManagerService {
    private final RedisTemplate<String, Agent> redis;

    public void init(SurveyData data) {
        Agent agent = createAgent(data.getSurvey());
        redis.opsForValue().set(data.getToken(), agent, 24, TimeUnit.HOURS);
    }

    public Question nextQuestion(SurveyData data) {
        Agent agent = redis.opsForValue().get(data.getToken());
        return agent.next();
    }
}
```

---

## 3. Multi-Agent Strategy ⭐⭐⭐⭐

**Reusability: HIGH**

### Pattern Description

Strategy pattern for selecting different adaptive algorithms at runtime.

### Class Hierarchy

```
Agent (interface)
  ├─ next(): Question
  ├─ check(Answer): void
  └─ isFinished(): boolean

AgentGeneric<F> (abstract)
  ├─ questions: LinkedList<Question>
  ├─ observations: TIntIntMap
  └─ nextQuestion(): Question (abstract)

AgentPrecise extends AgentGeneric<BayesianFactor>
  ├─ inference: InferenceEngine
  └─ scoring: ScoringFunction

├─ AgentPreciseAdaptive (info gain selection)
├─ AgentPreciseAdaptiveSimple (multi-skill variant)
├─ AgentPreciseAdaptiveStructural (graph approximation)
└─ AgentPreciseNonAdaptive (random/sequential)
```

### Factory Pattern

```java
public Agent createAgent(Survey survey, Long seed) {
    if (!survey.getIsAdaptive()) {
        return new AgentPreciseNonAdaptive(survey, seed);
    }

    ScoringFunction scoring;
    if (survey.getScoring().equals("mode")) {
        scoring = new ScoringFunctionBayesianMode();
    } else {
        scoring = new ScoringFunctionExpectedEntropy();
    }

    if (survey.getIsStructural()) {
        return new AgentPreciseAdaptiveStructural(survey, seed, scoring);
    } else if (survey.getIsSimple()) {
        return new AgentPreciseAdaptiveSimple(survey, seed, scoring);
    } else {
        return new AgentPreciseAdaptive(survey, seed, scoring);
    }
}
```

### Adaptation for Your Project

```python
from abc import ABC, abstractmethod

class Agent(ABC):
    @abstractmethod
    def next_question(self) -> Question:
        pass

    @abstractmethod
    def check_answer(self, answer: Answer) -> None:
        pass

    @abstractmethod
    def is_finished(self) -> bool:
        pass

class LLMAgent(Agent):
    """DSPy-based adaptive agent"""

    def next_question(self):
        prompt = f"""
        Given conversation history: {self.history}
        Select the most informative question from: {self.available_questions}
        """
        return llm(prompt)

class BayesianAgent(Agent):
    """Traditional Bayesian agent"""

    def next_question(self):
        # Use information gain calculation
        return max(self.questions, key=lambda q: self.calculate_info_gain(q))

class HybridAgent(Agent):
    """Combines LLM and Bayesian approaches"""

    def next_question(self):
        # Use Bayesian for first pass filtering
        top_k = self.bayesian_ranking(k=10)
        # Use LLM for final selection
        return self.llm_select(top_k)

# Factory
def create_agent(config: AgentConfig) -> Agent:
    if config.mode == "llm":
        return LLMAgent(config)
    elif config.mode == "bayesian":
        return BayesianAgent(config)
    elif config.mode == "hybrid":
        return HybridAgent(config)
    else:
        raise ValueError(f"Unknown mode: {config.mode}")
```

---

## 4. State Snapshot Pattern ⭐⭐⭐⭐⭐

**Reusability: MAXIMUM**

### Pattern Description

Immutable state snapshots saved after each significant action, enabling:
- Complete history tracking
- Time-travel debugging
- Undo/redo functionality
- Progress visualization

### Implementation

```java
@Entity
public class State {
    @Id
    @GeneratedValue
    private Long id;

    // Immutable snapshot data
    private Map<String, Double> scores;
    private Map<String, double[]> probabilities;
    private Integer totalAnswers;
    private Double scoreAverage;
    private LocalDateTime creation;

    @ManyToOne
    private Session session;
}

// Save after each answer
public void checkAnswer(Answer answer) {
    agent.check(answer);

    State snapshot = agent.getState()
        .setSession(session)
        .setCreation(LocalDateTime.now());

    stateRepository.save(snapshot);
}
```

### Benefits

✅ **Complete History:** See assessment evolution over time
✅ **Debugging:** Replay sessions to find issues
✅ **Analytics:** Analyze learning curves
✅ **Recoverability:** Restore from any point

### TypeScript/JSON Version

```typescript
interface StateSnapshot {
  timestamp: string;  // ISO 8601
  scores: Record<string, number>;
  probabilities: Record<string, number[]>;
  totalAnswers: number;
  metadata?: Record<string, any>;
}

class StateHistory {
  private snapshots: StateSnapshot[] = [];

  saveSnapshot(state: AssessmentState) {
    this.snapshots.push({
      timestamp: new Date().toISOString(),
      scores: {...state.scores},
      probabilities: {...state.probabilities},
      totalAnswers: state.totalAnswers
    });
  }

  getHistory(): StateSnapshot[] {
    return this.snapshots;
  }

  getStateAt(index: number): StateSnapshot {
    return this.snapshots[index];
  }

  visualizeProgress(): ChartData {
    return this.snapshots.map(s => ({
      x: s.totalAnswers,
      y: s.scores['targetSkill']
    }));
  }
}
```

---

## 5. Stopping Criteria Chain ⭐⭐⭐⭐

**Reusability: HIGH**

### Pattern Description

Multiple configurable stopping conditions evaluated in priority order.

### Implementation

```java
public boolean checkStop() {
    // Priority 1: Hard limits
    if (questions.isEmpty()) {
        logger.debug("No more questions");
        return true;
    }

    if (questionsDone.size() >= survey.getQuestionTotalMax()) {
        logger.debug("Max questions reached");
        return true;
    }

    // Priority 2: Minimum requirements
    if (questionsDone.size() < survey.getQuestionTotalMin()) {
        if (skills.stream().anyMatch(this::isSkillValid)) {
            return false;  // Keep going, haven't met minimum
        }
    }

    // Priority 3: Score thresholds
    double meanScore = calculateMeanScore();
    if (meanScore < survey.getGlobalMeanScoreLowerThreshold() ||
        meanScore > survey.getGlobalMeanScoreUpperThreshold()) {
        logger.debug("Score threshold reached");
        return true;
    }

    // Priority 4: Resource depletion
    if (questionsAvailablePerSkill.values().stream().allMatch(Collection::isEmpty)) {
        logger.debug("All skills depleted");
        return true;
    }

    return false;
}
```

### Configuration Model

```java
public class StoppingCriteria {
    // Hard limits
    private Integer maxTotalQuestions;
    private Integer maxQuestionsPerSkill;
    private Long maxDurationSeconds;

    // Minimum requirements
    private Integer minTotalQuestions;
    private Integer minQuestionsPerSkill;

    // Score thresholds
    private Double scoreUpperThreshold;   // Stop if confidence too high
    private Double scoreLowerThreshold;   // Stop if confidence too low
    private Double globalScoreUpper;
    private Double globalScoreLower;

    // Custom conditions
    private List<Predicate<State>> customConditions;
}
```

### Adaptation for DSPy

```python
class StoppingCriteria:
    def __init__(self, config: StoppingConfig):
        self.config = config

    def should_stop(self, state: AssessmentState) -> tuple[bool, str]:
        """Returns (should_stop, reason)"""

        # Hard limits
        if state.total_questions >= self.config.max_questions:
            return True, "Maximum questions reached"

        if state.elapsed_time >= self.config.max_duration:
            return True, "Time limit exceeded"

        # Minimum requirements
        if state.total_questions < self.config.min_questions:
            return False, "Minimum not met"

        # LLM-based confidence check
        confidence = self.assess_confidence(state)
        if confidence >= self.config.confidence_threshold:
            return True, f"High confidence achieved ({confidence:.2f})"

        # Custom LLM stopping logic
        if self.llm_should_stop(state):
            return True, "LLM recommends stopping"

        return False, "Continue"

    def assess_confidence(self, state: AssessmentState) -> float:
        prompt = f"""
        Given these answers: {state.answers}
        How confident are you about the skill assessment? (0-1)
        """
        return float(llm(prompt))

    def llm_should_stop(self, state: AssessmentState) -> bool:
        prompt = f"""
        Given: {state.total_questions} questions asked
        Scores: {state.scores}
        Should we stop the assessment? (yes/no)
        """
        return llm(prompt).lower() == "yes"
```

---

## 6. Skill Validity Checker ⭐⭐⭐⭐

### Pattern Description

Multi-constraint validation to determine if a skill needs more assessment.

### Implementation (Java)

```java
public boolean isSkillValid(Skill skill, double currentScore) {
    Long questionsDone = questionsDonePerSkill.get(skill).size();

    // Constraint 1: Resource availability
    if (questionsAvailablePerSkill.get(skill).isEmpty()) {
        return false;
    }

    // Constraint 2: Minimum coverage
    if (questionsDone <= survey.getQuestionPerSkillMin()) {
        return true;  // Must ask minimum
    }

    // Constraint 3: Maximum coverage
    if (questionsDone > survey.getQuestionPerSkillMax()) {
        return false;  // Asked too many
    }

    // Constraint 4: Global minimum
    if (this.questionsDone.size() < survey.getQuestionTotalMin()) {
        return true;  // Keep asking for global minimum
    }

    // Constraint 5: Score convergence
    if (currentScore > survey.getScoreUpperThreshold()) {
        return false;  // High confidence, stop
    }
    if (currentScore < survey.getScoreLowerThreshold()) {
        return false;  // Low confidence, stop
    }

    return true;
}
```

### Configuration

```java
public class SkillConstraints {
    private Integer minQuestions = 0;
    private Integer maxQuestions = Integer.MAX_VALUE;
    private Double scoreUpperThreshold = 1.0;
    private Double scoreLowerThreshold = 0.0;
    private Boolean requireAllSkills = false;
}
```

---

## 7. Question-Answer Mapping ⭐⭐⭐

### Pattern Description

Fast lookup of answer options by variable-state pairs using hash maps.

### Implementation

```java
@Entity
public class Question {
    @Transient
    private Map<Integer, QuestionAnswer> qaMap = new HashMap<>();

    @PostLoad
    public void mapVariables() {
        qaMap.putAll(answersAvailable.stream().collect(Collectors.toMap(
            k -> Objects.hash(k.getVariable(), k.getState()),
            v -> v
        )));
    }

    public QuestionAnswer getQuestionAnswer(Integer variable, Integer state) {
        return qaMap.get(Objects.hash(variable, state));
    }
}
```

### TypeScript Version

```typescript
class Question {
  private answerMap: Map<string, Answer>;

  constructor(answers: Answer[]) {
    this.answerMap = new Map(
      answers.map(a => [`${a.variable}_${a.state}`, a])
    );
  }

  getAnswer(variable: number, state: number): Answer | undefined {
    return this.answerMap.get(`${variable}_${state}`);
  }
}
```

---

## 8. Mandatory Queue Pattern ⭐⭐⭐⭐

### Pattern Description

Priority queue ensures certain questions are asked before adaptive selection begins.

### Implementation

```java
public Question next() {
    // Priority 1: Mandatory questions
    if (!mandatoryQuestions.isEmpty()) {
        return mandatoryQuestions.poll();  // FIFO
    }

    // Priority 2: Adaptive selection
    return nextQuestion();
}
```

### Use Cases

- Demographic questions
- Prerequisite checks
- Consent forms
- Warm-up questions

---

## 9. Direct Evidence Cascading ⭐⭐⭐

### Pattern Description

One answer can trigger evidence for multiple variables.

### Implementation

```java
public void observe(TIntIntMap observations) {
    // Primary evidence
    observations.put(variable, state);

    // Cascading evidence
    if (directEvidence && directEvidenceVariables != null) {
        for (int i = 0; i < directEvidenceVariables.size(); i++) {
            observations.put(
                directEvidenceVariables.get(i),
                directEvidenceStates.get(i)
            );
        }
    }
}
```

### Example

```java
// Question: "Do you have programming experience?"
// Answer: "Yes" (state=1)
QuestionAnswer yes = new QuestionAnswer()
    .setVariable(1)  // Q1
    .setState(1)     // Yes
    .setDirectEvidence(true)
    .setDirectEvidenceVariables([10, 11, 12])  // Also set Q10, Q11, Q12
    .setDirectEvidenceStates([1, 1, 1]);       // All to "Yes"
```

---

## 10. Scoring Function Strategy ⭐⭐⭐⭐

### Pattern Description

Pluggable scoring functions for different assessment goals.

### Interface

```java
public interface ScoringFunction<F extends GenericFactor> {
    double score(F factor);
}
```

### Implementations

#### Entropy Scoring (Default)

```java
public class ScoringFunctionExpectedEntropy implements ScoringFunction<BayesianFactor> {
    @Override
    public double score(BayesianFactor factor) {
        double entropy = 0;
        for (double p : factor.getData()) {
            if (p > 0) {
                entropy -= p * Math.log(p) / Math.log(2);
            }
        }
        return entropy;
    }
}
```

#### Mode Scoring

```java
public class ScoringFunctionBayesianMode implements ScoringFunction<BayesianFactor> {
    @Override
    public double score(BayesianFactor factor) {
        double[] data = factor.getData();
        int maxIndex = 0;
        double maxValue = data[0];

        for (int i = 1; i < data.length; i++) {
            if (data[i] > maxValue) {
                maxValue = data[i];
                maxIndex = i;
            }
        }

        return maxIndex;  // Returns state index
    }
}
```

### Custom Scoring Functions

```java
// Variance-based
public class ScoringFunctionVariance implements ScoringFunction<BayesianFactor> {
    @Override
    public double score(BayesianFactor factor) {
        double mean = calculateMean(factor);
        double variance = 0;
        for (int i = 0; i < factor.getData().length; i++) {
            double diff = i - mean;
            variance += factor.getData()[i] * diff * diff;
        }
        return Math.sqrt(variance);
    }
}

// Confidence interval width
public class ScoringFunctionConfidenceInterval implements ScoringFunction<BayesianFactor> {
    private final double confidenceLevel = 0.95;

    @Override
    public double score(BayesianFactor factor) {
        // Calculate 95% confidence interval width
        // ...
    }
}
```

---

## Summary Table

| Pattern | Reusability | Complexity | Dependencies | Value |
|---------|-------------|------------|--------------|-------|
| **Information Gain** | ⭐⭐⭐⭐⭐ | Medium | Inference engine | Maximum |
| **Session-Token** | ⭐⭐⭐⭐⭐ | Low | None | Maximum |
| **Multi-Agent Strategy** | ⭐⭐⭐⭐ | Medium | None | High |
| **State Snapshot** | ⭐⭐⭐⭐⭐ | Low | Database | Maximum |
| **Stopping Criteria** | ⭐⭐⭐⭐ | Low | None | High |
| **Skill Validity** | ⭐⭐⭐⭐ | Low | None | High |
| **Question-Answer Map** | ⭐⭐⭐ | Low | None | Medium |
| **Mandatory Queue** | ⭐⭐⭐⭐ | Low | None | High |
| **Direct Evidence** | ⭐⭐⭐ | Medium | Inference engine | Medium |
| **Scoring Strategy** | ⭐⭐⭐⭐ | Low | None | High |

**Recommendation:** Focus on patterns rated ⭐⭐⭐⭐⭐ for maximum impact in your DSPy-based system.
