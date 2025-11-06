# Data Structures & Schemas

Complete documentation of all data models, request/response formats, and type definitions.

---

## Table of Contents

1. [Core Entities](#core-entities)
2. [Question & Answer Models](#question--answer-models)
3. [Survey Configuration](#survey-configuration)
4. [Session & State](#session--state)
5. [Request Formats](#request-formats)
6. [Response Formats](#response-formats)
7. [TypeScript/JSON Schema Equivalents](#typescriptjson-schema-equivalents)

---

## Core Entities

### Survey

**File:** `AdapQuestBackend/src/main/java/ch/idsia/adaptive/backend/persistence/model/Survey.java`

```java
@Entity
public class Survey {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    // === Identification ===
    @Column(unique = true)
    private String accessCode;              // Unique survey access code

    private String language;                 // Language code (e.g., "en", "pt")
    @Column(length = 1023)
    private String description;              // Survey description

    // === Timing ===
    private Long duration;                   // Duration in seconds (null = unlimited)

    // === Model Configuration ===
    @Column(length = 1048575)  // 1MB
    private String modelData;                // Bayesian network in UAI format

    // === Adaptive Configuration ===
    private Boolean isAdaptive = true;       // Enable adaptive selection
    private Boolean isSimple = false;        // Flat structure (no skill grouping)
    private Boolean isStructural = false;    // Use structural approximation

    // Scoring function: "entropy" | "mode"
    private String scoring = "entropy";

    // === Question Constraints ===
    private Integer questionPerSkillMin = 0;
    private Integer questionPerSkillMax = Integer.MAX_VALUE;
    private Integer questionTotalMin = 0;
    private Integer questionTotalMax = Integer.MAX_VALUE;

    // === Score Thresholds ===
    private Double scoreUpperThreshold = 1.0;     // Stop if skill score > this
    private Double scoreLowerThreshold = 0.0;     // Stop if skill score < this
    private Double globalMeanScoreUpperThreshold = 1.0;
    private Double globalMeanScoreLowerThreshold = 0.0;

    // === Ordering ===
    private Boolean questionsAreRandom = false;   // Randomize question order
    private Boolean mixedSkillOrder = true;       // Mix skills or follow order
    @Convert(converter = ListStringConverter.class)
    @Column(name = "skillOrder", length = 1023)
    private List<String> skillOrder;              // Preferred skill order

    // === Relationships ===
    @OneToMany(cascade = CascadeType.ALL, fetch = FetchType.EAGER)
    private Set<Question> questions;

    @OneToMany(cascade = CascadeType.ALL, fetch = FetchType.EAGER)
    private Set<Skill> skills;

    @OneToMany(mappedBy = "survey", fetch = FetchType.LAZY)
    private Set<Session> sessions;
}
```

**Key Fields Explained:**

| Field | Type | Purpose | Default |
|-------|------|---------|---------|
| `accessCode` | String | Public identifier for survey (e.g., "DEMO2024") | Required |
| `modelData` | String | UAI format Bayesian network (up to 1MB) | Required |
| `isAdaptive` | Boolean | Enable adaptive selection vs sequential | `true` |
| `scoring` | String | "entropy" or "mode" | `"entropy"` |
| `questionPerSkillMin` | Integer | Minimum questions per skill | `0` |
| `questionPerSkillMax` | Integer | Maximum questions per skill | `MAX_INT` |
| `scoreUpperThreshold` | Double | Stop if entropy < this (high confidence) | `1.0` |
| `duration` | Long | Time limit in seconds | `null` (unlimited) |

---

### Question

**File:** `AdapQuestBackend/src/main/java/ch/idsia/adaptive/backend/persistence/model/Question.java`

```java
@Entity
public class Question implements Comparable<Question> {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    // === Content ===
    private String name = "";                    // Model variable name (e.g., "Q1_Java")
    @Column(length = 4096)
    private String question = "";                // Question text
    @Column(length = 4096)
    private String explanation = "";             // Help text / context

    // === Behavior ===
    private Double weight = 1.0;                 // Sort weight (lower = earlier)
    private Boolean isExample = false;           // Example question (no answer recorded)
    private Boolean mandatory = false;           // Must ask before adaptive
    private Boolean multipleChoice = false;      // Allow multiple answers
    private Boolean yesOnly = false;             // Only record "true" answers (for checkboxes)
    private Boolean randomAnswers = false;       // Shuffle answer order
    private Boolean multipleSkills = false;      // Affects multiple skills

    // === Metadata ===
    @Transient
    private Double score = NaN;                  // Info gain (set by agent)

    // === Relationships ===
    @OneToMany(mappedBy = "question", fetch = FetchType.LAZY, cascade = CascadeType.ALL)
    @OrderBy("id ASC")
    private List<QuestionAnswer> answersAvailable;

    @ManyToMany(fetch = FetchType.EAGER)
    private Set<Skill> skills;

    @ManyToOne(fetch = FetchType.LAZY)
    private Survey survey;

    // === Transient Helpers ===
    @Transient
    private Map<Integer, QuestionAnswer> qaMap = new HashMap<>();  // hash(var, state) → answer

    @Transient
    private Set<Integer> variables = new LinkedHashSet<>();        // All variable IDs

    // === Methods ===
    @PostLoad
    public void mapVariables() {
        // Build quick lookup map: hash(variable, state) → QuestionAnswer
        qaMap.putAll(answersAvailable.stream().collect(Collectors.toMap(
            k -> Objects.hash(k.getVariable(), k.getState()),
            v -> v
        )));
        variables.addAll(answersAvailable.stream()
            .map(QuestionAnswer::getVariable)
            .collect(Collectors.toSet())
        );
    }

    public QuestionAnswer getQuestionAnswer(Integer variable, Integer state) {
        return qaMap.get(Objects.hash(variable, state));
    }

    public Integer getVariable() {
        // Returns first variable (for single-variable questions)
        return new ArrayList<>(variables).get(0);
    }
}
```

**Question Types (Inferred):**

| Type | `multipleChoice` | Answer Structure | Evidence |
|------|------------------|------------------|----------|
| **Single Choice** | `false` | Multiple answers, pick one | Single variable → selected state |
| **Multiple Choice** | `true` | Multiple answers, pick many | Multiple variables → states |
| **Binary** | `false` | 2 answers (Yes/No) | Single variable → 0 or 1 |
| **Scale** | `false` | N answers (1-5) | Single variable → 0 to N-1 |

---

### QuestionAnswer

**File:** `AdapQuestBackend/src/main/java/ch/idsia/adaptive/backend/persistence/model/QuestionAnswer.java`

```java
@Entity
public class QuestionAnswer {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    // === Content ===
    @Column(length = 1024)
    private String text;                         // Answer text

    // === Model Mapping ===
    private Integer variable;                    // Bayesian model variable ID
    private Integer state;                       // State value (0, 1, 2, ...)
    private Boolean correct = false;             // Is this the correct answer?

    // === Direct Evidence (Advanced) ===
    private Boolean directEvidence = false;      // Add evidence directly?
    @Convert(converter = ListIntegerConverter.class)
    @Column(length = 255)
    private List<Integer> directEvidenceVariables;  // Additional variables to set
    @Convert(converter = ListIntegerConverter.class)
    @Column(length = 255)
    private List<Integer> directEvidenceStates;     // States for additional variables

    // === Relationships ===
    @ManyToOne(fetch = FetchType.LAZY)
    private Question question;

    // === Methods ===
    public void observe(TIntIntMap observations) {
        observations.put(variable, state);

        if (directEvidence && directEvidenceVariables != null) {
            for (int i = 0; i < directEvidenceVariables.size(); i++) {
                observations.put(
                    directEvidenceVariables.get(i),
                    directEvidenceStates.get(i)
                );
            }
        }
    }
}
```

**Direct Evidence Example:**

Suppose a question "Do you have Java experience?" with answer "Yes":

```java
QuestionAnswer yesAnswer = new QuestionAnswer()
    .setVariable(10)         // Q10 variable
    .setState(1)             // State 1 = "Yes"
    .setDirectEvidence(true)
    .setDirectEvidenceVariables([20, 21])   // Also affects Q20, Q21
    .setDirectEvidenceStates([1, 1]);       // Set them to state 1

// When user selects this answer:
observations.put(10, 1);  // Primary evidence
observations.put(20, 1);  // Cascade to Q20
observations.put(21, 1);  // Cascade to Q21
```

**Use Case:** Answering one question implies answers to others (e.g., "Years of experience" implies skill level).

---

### Skill

**File:** `AdapQuestBackend/src/main/java/ch/idsia/adaptive/backend/persistence/model/Skill.java`

```java
@Entity
public class Skill {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;                         // Skill name (e.g., "Java Programming")
    private Integer variable;                    // Model variable ID

    @OneToMany(cascade = CascadeType.ALL, fetch = FetchType.EAGER)
    @OrderBy("state ASC")
    private List<SkillState> states;             // Possible skill levels

    @ManyToOne(fetch = FetchType.LAZY)
    private Survey survey;
}
```

### SkillState

```java
@Entity
public class SkillState {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private Integer state;                       // State index (0, 1, 2, ...)
    private String name;                         // State name (e.g., "Beginner", "Advanced")

    @ManyToOne(fetch = FetchType.LAZY)
    private Skill skill;
}
```

**Example:**

```json
Skill: "Java Programming"
  variable: 5
  states:
    - state: 0, name: "Beginner"
    - state: 1, name: "Intermediate"
    - state: 2, name: "Advanced"
```

---

## Session & State

### Session

**File:** `AdapQuestBackend/src/main/java/ch/idsia/adaptive/backend/persistence/model/Session.java`

```java
@Entity
public class Session {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    // === Identification ===
    private String token;                        // Unique session token (UUID)
    private String userAgent;                    // Browser user agent
    private String remoteAddress;                // Client IP address

    // === Keycloak Integration (Optional) ===
    private String subject;                      // Keycloak subject ID
    private String field;                        // Custom field value
    private String name;                         // User name

    // === Timing ===
    private LocalDateTime start;                 // Session start time
    private LocalDateTime end;                   // Session end time
    private LocalDateTime lastAnswerTime;        // Last activity time

    // === Relationships ===
    @ManyToOne(fetch = FetchType.EAGER)
    private Survey survey;

    @OneToMany(mappedBy = "session", cascade = CascadeType.PERSIST, fetch = FetchType.LAZY)
    private Set<State> states;                   // History of states

    @OneToMany(mappedBy = "session", fetch = FetchType.LAZY)
    private Set<Answer> answers;                 // History of answers
}
```

**Key Concept:** Each session has a unique `token` (UUID). This token is used for all subsequent API calls. Sessions are **stateless** from the API perspective—the Agent is stored in memory on the server.

---

### State

**File:** `AdapQuestBackend/src/main/java/ch/idsia/adaptive/backend/persistence/model/State.java`

```java
@Entity
public class State {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    // === Snapshot Data ===
    @ElementCollection
    @MapKeyColumn(name = "skill_name")
    @Column(name = "skill")
    private Map<String, Skill> skills;           // Skill name → Skill object

    @ElementCollection
    @MapKeyColumn(name = "skill_name")
    @Column(name = "score")
    private Map<String, Double> score;           // Skill name → score (entropy or mode)

    private Double scoreAverage;                 // Mean of all skill scores

    @Convert(converter = MapStringDoubleArrayConverter.class)
    @Column(length = 16383)
    private Map<String, double[]> probabilities; // Skill name → probability distribution

    @ElementCollection
    @MapKeyColumn(name = "skill_name")
    @Column(name = "questions")
    private Map<String, Long> questionsPerSkill; // Skill name → count of questions done

    @ElementCollection
    @CollectionTable(name = "state_skill_completed")
    private Set<String> skillCompleted;          // Set of completed skill names

    private Integer totalAnswers;                // Total answers given so far

    // === Metadata ===
    private LocalDateTime creation;              // When this state was created

    // === Relationships ===
    @ManyToOne(fetch = FetchType.LAZY)
    private Session session;
}
```

**Usage:** A new `State` is saved to the database after **each answer**. This creates a complete history of the user's progression through the survey.

**Example State Progression:**

```
State 1: {totalAnswers: 0, scoreAverage: 1.0, skills: {Java: 1.0, Python: 1.0}}
State 2: {totalAnswers: 1, scoreAverage: 0.9, skills: {Java: 0.8, Python: 1.0}}
State 3: {totalAnswers: 2, scoreAverage: 0.7, skills: {Java: 0.6, Python: 0.8}}
...
```

---

### Answer

**File:** `AdapQuestBackend/src/main/java/ch/idsia/adaptive/backend/persistence/model/Answer.java`

```java
@Entity
public class Answer {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private Boolean isCorrect;                   // Was this answer correct?
    private LocalDateTime creation;              // When answered

    @ManyToOne(fetch = FetchType.EAGER)
    private Session session;

    @ManyToOne(fetch = FetchType.EAGER)
    private QuestionAnswer questionAnswer;       // The selected answer
}
```

---

## Request Formats

### RequestAnswer (JSON)

**File:** `AdapQuestExchange/.../requests/RequestAnswer.java`

```java
public class RequestAnswer {
    public Long question;    // Question ID
    public Long answer;      // Answer ID (single selection)
}
```

**Example:**

```json
POST /survey/answer/{token}
Content-Type: application/json

{
  "question": 42,
  "answer": 105
}
```

---

### RequestAnswer (Form Data)

**Form Fields:**

```html
POST /survey/answer/{token}
Content-Type: application/x-www-form-urlencoded

question=42&answers=105&answers=106&answers=107
```

**Java Controller:**

```java
@PostMapping(value = "/answer/{token}", consumes = APPLICATION_FORM_URLENCODED)
public ResponseEntity<SurveyData> checkAnswer(
    @PathVariable("token") String token,
    @RequestParam("question") Long questionId,
    @RequestParam(value = "answers", required = false) Long[] answersId
)
```

**Multiple Choice Support:** The `answers` parameter can contain multiple IDs for checkbox questions.

---

## Response Formats

### ResponseData (Init)

**File:** `AdapQuestExchange/.../responses/ResponseData.java`

```java
public class ResponseData {
    public String token;             // Session token (UUID)
    public Long surveyId;            // Survey ID
    public LocalDateTime start;      // Session start time
    public Long remaining;           // Remaining time in seconds (null if unlimited)
}
```

**Example:**

```json
GET /survey/init/DEMO2024

{
  "token": "a3f7b2c9-4d1e-4a2b-8f3c-9d7e6f5a4b3c",
  "surveyId": 1,
  "start": "2025-11-06T10:30:00",
  "remaining": 1800
}
```

---

### ResponseQuestion

**File:** `AdapQuestExchange/.../responses/ResponseQuestion.java`

```java
public class ResponseQuestion {
    public Long id;                      // Question ID
    public String name;                  // Model variable name
    public String explanation;           // Help text
    public String question;              // Question text
    public List<ResponseAnswer> answers; // Answer options
    public Boolean isExample;            // Is example question?
    public Boolean isMandatory;          // Is mandatory?
    public Boolean multipleChoice;       // Allow multiple selections?
    public Boolean randomAnswers;        // Shuffle answers?
    public Double score;                 // Information gain score
}

public class ResponseAnswer {
    public Long id;                      // Answer ID
    public String text;                  // Answer text
    public Integer variable;             // Model variable
    public Integer state;                // State value
}
```

**Example:**

```json
GET /survey/question/{token}

{
  "id": 42,
  "name": "Q1_Java_Inheritance",
  "explanation": "This question assesses your understanding of OOP concepts.",
  "question": "What is inheritance in Java?",
  "answers": [
    {"id": 105, "text": "A way to reuse code from parent classes", "variable": 10, "state": 2},
    {"id": 106, "text": "A method to hide data", "variable": 10, "state": 1},
    {"id": 107, "text": "A loop construct", "variable": 10, "state": 0}
  ],
  "isExample": false,
  "isMandatory": false,
  "multipleChoice": false,
  "randomAnswers": true,
  "score": 0.42
}
```

---

### ResponseState

**File:** `AdapQuestExchange/.../responses/ResponseState.java`

```java
public class ResponseState {
    public Map<String, ResponseSkillState> skillDistribution;  // Skill → distribution
    public Map<String, Double> scoreDistribution;              // Skill → score
    public Map<String, Long> questionsPerSkill;                // Skill → count
    public Set<String> completedSkills;                        // Completed skill names
    public Double scoreAverage;                                // Mean score
    public Integer totalAnswers;                               // Total answers
}

public class ResponseSkillState {
    public String skillName;
    public double[] probabilities;       // P(state_0), P(state_1), ...
    public List<String> stateNames;      // ["Beginner", "Intermediate", ...]
}
```

**Example:**

```json
GET /survey/state/{token}

{
  "skillDistribution": {
    "Java Programming": {
      "skillName": "Java Programming",
      "probabilities": [0.1, 0.7, 0.2],
      "stateNames": ["Beginner", "Intermediate", "Advanced"]
    }
  },
  "scoreDistribution": {
    "Java Programming": 0.65
  },
  "questionsPerSkill": {
    "Java Programming": 5
  },
  "completedSkills": [],
  "scoreAverage": 0.65,
  "totalAnswers": 5
}
```

---

### ResponseResult (Final)

**File:** `AdapQuestExchange/.../responses/ResponseResult.java`

```java
public class ResponseResult {
    public String token;
    public LocalDateTime start;
    public LocalDateTime end;
    public Long duration;                // Session duration in seconds
    public ResponseState state;          // Final state
}
```

---

## TypeScript/JSON Schema Equivalents

### Survey Schema (TypeScript)

```typescript
interface Survey {
  id: number;
  accessCode: string;               // Unique identifier
  description?: string;
  language?: string;
  duration?: number;                // Seconds

  // Adaptive configuration
  isAdaptive: boolean;
  isSimple: boolean;
  isStructural: boolean;
  scoring: "entropy" | "mode";

  // Constraints
  questionPerSkillMin: number;
  questionPerSkillMax: number;
  questionTotalMin: number;
  questionTotalMax: number;

  // Thresholds
  scoreUpperThreshold: number;      // 0-1
  scoreLowerThreshold: number;      // 0-1
  globalMeanScoreUpperThreshold: number;
  globalMeanScoreLowerThreshold: number;

  // Ordering
  questionsAreRandom: boolean;
  mixedSkillOrder: boolean;
  skillOrder?: string[];

  // Data
  modelData: string;                // UAI format Bayesian network
  questions: Question[];
  skills: Skill[];
}
```

### Question Schema (TypeScript)

```typescript
interface Question {
  id: number;
  name: string;                     // Model variable name
  question: string;                 // Question text (max 4096 chars)
  explanation?: string;             // Help text (max 4096 chars)
  weight: number;                   // Sort order
  isExample: boolean;
  mandatory: boolean;
  multipleChoice: boolean;
  yesOnly: boolean;
  randomAnswers: boolean;
  multipleSkills: boolean;
  answersAvailable: QuestionAnswer[];
  skills: Skill[];
}

interface QuestionAnswer {
  id: number;
  text: string;                     // Answer text (max 1024 chars)
  variable: number;                 // Model variable ID
  state: number;                    // State value (0, 1, 2, ...)
  correct: boolean;
  directEvidence: boolean;
  directEvidenceVariables?: number[];
  directEvidenceStates?: number[];
}
```

### Skill Schema (TypeScript)

```typescript
interface Skill {
  id: number;
  name: string;
  variable: number;                 // Model variable ID
  states: SkillState[];
}

interface SkillState {
  state: number;                    // 0, 1, 2, ...
  name: string;                     // "Beginner", "Intermediate", ...
}
```

### Session Schema (TypeScript)

```typescript
interface Session {
  id: number;
  token: string;                    // UUID
  userAgent?: string;
  remoteAddress?: string;
  subject?: string;                 // Keycloak ID
  field?: string;
  name?: string;
  start: string;                    // ISO 8601 datetime
  end?: string;
  lastAnswerTime?: string;
  survey: Survey;
}
```

### State Schema (TypeScript)

```typescript
interface State {
  id: number;
  skills: Record<string, Skill>;          // Skill name → Skill
  score: Record<string, number>;          // Skill name → score (0-1)
  scoreAverage: number;
  probabilities: Record<string, number[]>; // Skill name → distribution
  questionsPerSkill: Record<string, number>;
  skillCompleted: string[];
  totalAnswers: number;
  creation: string;                       // ISO 8601 datetime
}
```

### API Response Schemas (TypeScript)

```typescript
// POST /survey/init/{accessCode}
interface InitResponse {
  token: string;
  surveyId: number;
  start: string;                    // ISO 8601
  remaining?: number;               // Seconds
}

// GET /survey/question/{token}
interface QuestionResponse {
  id: number;
  name: string;
  explanation?: string;
  question: string;
  answers: {
    id: number;
    text: string;
    variable: number;
    state: number;
  }[];
  isExample: boolean;
  isMandatory: boolean;
  multipleChoice: boolean;
  randomAnswers: boolean;
  score?: number;                   // Information gain
}

// GET /survey/state/{token}
interface StateResponse {
  skillDistribution: Record<string, {
    skillName: string;
    probabilities: number[];        // [P(state_0), P(state_1), ...]
    stateNames: string[];           // ["Beginner", "Intermediate", ...]
  }>;
  scoreDistribution: Record<string, number>;
  questionsPerSkill: Record<string, number>;
  completedSkills: string[];
  scoreAverage: number;
  totalAnswers: number;
}

// GET /survey/results/{token}
interface ResultResponse {
  token: string;
  start: string;
  end: string;
  duration: number;                 // Seconds
  state: StateResponse;
}
```

---

## Data Serialization/Deserialization

### UAI Format (Bayesian Network)

**File:** `Survey.modelData`

The Bayesian network is stored as a string in UAI format:

```
BAYES
5
2 3 3 2 2
5
1 0
2 1 0
2 2 1
1 3
1 4

4
 0.5 0.5

12
 0.4 0.3 0.3
 0.2 0.5 0.3

...
```

**Structure:**
- Line 1: `BAYES` (network type)
- Line 2: Number of variables
- Line 3: Cardinality of each variable
- Line 4: Number of factors (CPTs)
- Lines 5+: Variable indices for each factor
- Then: Probability tables

**Parsing:** Handled by CreMA library (`ch.idsia.crema.IO.UAIParser`)

---

### Custom Converters

**ListStringConverter:** Converts `List<String>` to comma-separated string

```java
// Java
List<String> skillOrder = ["Java", "Python", "SQL"];

// Database
skillOrder = "Java,Python,SQL"
```

**MapStringDoubleArrayConverter:** Converts `Map<String, double[]>` to JSON

```java
// Java
Map<String, double[]> probabilities = {
    "Java": [0.1, 0.7, 0.2],
    "Python": [0.5, 0.3, 0.2]
};

// Database
probabilities = '{"Java":[0.1,0.7,0.2],"Python":[0.5,0.3,0.2]}'
```

---

## Summary Table

| Entity | Purpose | Key Fields | Storage |
|--------|---------|------------|---------|
| **Survey** | Survey definition | accessCode, modelData, constraints | PostgreSQL |
| **Question** | Question content | question, explanation, answers | PostgreSQL |
| **QuestionAnswer** | Answer option | text, variable, state | PostgreSQL |
| **Skill** | Target assessment variable | name, variable, states | PostgreSQL |
| **Session** | User session | token (UUID), survey, timing | PostgreSQL |
| **State** | Snapshot of assessment | scores, probabilities, counts | PostgreSQL |
| **Answer** | User response | questionAnswer, isCorrect | PostgreSQL |
| **Agent** | Adaptive engine instance | observations, questions, state | **In-memory only** |

**Critical:** The `Agent` (adaptive engine) is NOT persisted to the database. It's stored in memory:

```java
// SurveyManagerService.java
private final Map<String, Agent> activeSurveys = new ConcurrentHashMap<>();
```

This means:
- ✅ Fast access
- ❌ Lost on server restart
- ❌ Not horizontally scalable

To make it scalable, you'd need to externalize the Agent state (Redis, etc.).
