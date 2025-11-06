# System Architecture & Patterns

---

## Overview

AdapQuest follows a **layered architecture** with clear separation of concerns:

```
┌─────────────────────────────────────────────────────────────┐
│                    Presentation Layer                       │
│  Thymeleaf Templates + Vanilla JS + D3.js                   │
└────────────────────────┬────────────────────────────────────┘
                         │ HTTP/JSON
┌────────────────────────▼────────────────────────────────────┐
│                    Controller Layer                         │
│  SurveyController, DemoController, ConsoleController        │
│  (Spring MVC REST Controllers)                              │
└────────────────────────┬────────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────────┐
│                     Service Layer                           │
│  SurveyManagerService, SessionService                       │
│  (Business Logic & Orchestration)                           │
└────────────────────────┬────────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────────┐
│                     Agent Layer                             │
│  Agent (interface) → AgentGeneric → AgentPrecise           │
│  (Adaptive Question Selection Logic)                        │
└────────────────────────┬────────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────────┐
│                  Inference Layer                            │
│  InferenceEngine (CreMA Loopy Belief Propagation)          │
│  ScoringFunction (Entropy | Mode)                           │
└────────────────────────┬────────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────────┐
│                 Persistence Layer                           │
│  JPA Repositories + PostgreSQL                              │
└─────────────────────────────────────────────────────────────┘
```

---

## Design Patterns Used

### 1. Strategy Pattern

**Location:** Agent selection

```java
if (survey.isAdaptive) {
    if (survey.isStructural) → AgentPreciseAdaptiveStructural
    else if (survey.isSimple) → AgentPreciseAdaptiveSimple
    else → AgentPreciseAdaptive
} else {
    → AgentPreciseNonAdaptive
}
```

### 2. Template Method Pattern

**Location:** `AgentGeneric.next()`

```java
public Question next() {
    if (mandatoryQuestions.notEmpty()) {
        return mandatoryQuestions.poll();  // Fixed behavior
    }
    return nextQuestion();  // Subclass-specific
}
```

### 3. Factory Pattern

**Location:** `SurveyManagerService.init()`

```java
private Agent createAgent(Survey survey) {
    ScoringFunction scoring = createScoringFunction(survey.getScoring());
    // ... factory logic
}
```

### 4. Repository Pattern

**Location:** Persistence layer

```java
@Repository
public interface SurveyRepository extends JpaRepository<Survey, Long> {
    List<String> findAllAccessCodes();
}
```

### 5. Observer Pattern (Implicit)

**Location:** State persistence

```java
// After each answer
agent.check(answer);
State state = agent.getState();
stateRepository.save(state);  // Persist state change
```

---

## Component Responsibilities

### Controllers

**Responsibility:** HTTP request/response handling, input validation

**Example:**
```java
@GetMapping("/question/{token}")
public ResponseEntity<ResponseQuestion> nextQuestion(@PathVariable String token) {
    // 1. Validate input (token)
    // 2. Delegate to service
    // 3. Convert to response format
    // 4. Return HTTP response
}
```

**No business logic in controllers.**

---

### Services

**Responsibility:** Business logic, orchestration, transaction management

#### SurveyManagerService

```java
public class SurveyManagerService {
    private Map<String, Agent> activeSurveys = new ConcurrentHashMap<>();

    public void init(SurveyData data) {
        Agent agent = createAgent(data.getSurvey());
        activeSurveys.put(data.getToken(), agent);
    }

    public Question nextQuestion(SurveyData data) {
        Agent agent = activeSurveys.get(data.getToken());
        return agent.next();
    }
}
```

**Key Insight:** The `activeSurveys` map is the in-memory session store.

#### SessionService

```java
public class SessionService {
    public Session registerNewSession(SurveyData data) {
        String token = UUID.randomUUID().toString();
        Session session = new Session()
            .setToken(token)
            .setSurvey(survey)
            .setStart(LocalDateTime.now());
        return sessionRepository.save(session);
    }

    public Long getRemainingTime(SurveyData data) {
        // Calculate time remaining based on duration
    }
}
```

---

### Agents

**Responsibility:** Adaptive question selection, state management, stopping criteria

#### Class Hierarchy

```
Agent (interface)
└─ AgentGeneric<F>         # State management, question tracking
   └─ AgentPrecise         # Bayesian inference integration
      ├─ AgentPreciseAdaptive              # Information gain
      ├─ AgentPreciseAdaptiveSimple        # Multi-skill variant
      ├─ AgentPreciseAdaptiveStructural    # Graph approximation
      └─ AgentPreciseNonAdaptive           # Random/sequential
```

**Key Methods:**

- `next()`: Returns next question
- `check(Answer)`: Updates observations
- `isFinished()`: Checks stopping criteria
- `getState()`: Returns current assessment state

---

## Data Flow: Complete Cycle

### 1. Initialization

```
Client → GET /survey/init/DEMO2024
  ↓
Controller: initTest()
  ↓
SessionService: registerNewSession()
  → DB: Save Session
  ← Session with token
  ↓
SurveyManagerService: init()
  → Create Agent
  → Store in activeSurveys[token]
  ↓
Agent: getState()
  → Inference: Query all skills (initial = max entropy)
  ← Initial State
  ↓
  → DB: Save State
  ↓
← Response: {token, surveyId, start}
```

### 2. Question Request

```
Client → GET /survey/question/{token}
  ↓
Controller: nextQuestion()
  ↓
SurveyManagerService: nextQuestion(token)
  → Lookup Agent in activeSurveys[token]
  ↓
Agent: next()
  ├─ Check mandatoryQuestions queue
  └─ Or: nextQuestion() (adaptive)
     ├─ For each skill: Query P(S | observations)
     ├─ For each question: Calculate info gain
     └─ Select max info gain
  ↓
← Response: {id, question, answers, score}
```

### 3. Answer Submission

```
Client → POST /survey/answer/{token} {question, answer}
  ↓
Controller: checkAnswer()
  ↓
SurveyManagerService: checkAnswer(token, answer)
  → Lookup Agent in activeSurveys[token]
  ↓
Agent: check(answer)
  → Update observations map: observations[variable] = state
  ↓
Agent: getState()
  → Inference: Query all skills with new observations
  ← Updated State
  ↓
  → DB: Save Answer
  → DB: Save State
  ↓
← Response: 200 OK
```

---

## State Management

### In-Memory (Ephemeral)

```java
// SurveyManagerService
private Map<String, Agent> activeSurveys = new ConcurrentHashMap<>();

// Agent
private TIntIntMap observations = new TIntIntHashMap();
private LinkedList<Question> questions;
private LinkedList<Question> mandatoryQuestions;
```

**Lost on server restart.**

### Database (Persistent)

```sql
-- Session table
token, survey_id, start, end, user_agent

-- State table
id, session_id, scores, probabilities, total_answers, creation

-- Answer table
id, session_id, question_answer_id, is_correct, creation
```

**Survives server restart.**

**Recovery Strategy:** None implemented. If server restarts, users must start new sessions.

---

## Separation of Concerns

### UI Logic (Presentation)

**Location:** `survey.html`, `charts.js`

```html
<!-- Display question -->
<p th:text="${question.question}"></p>

<!-- Display answers -->
<input type="radio" th:value="${answer.id}">
```

**No adaptive logic in frontend.**

### Business Logic (Service/Agent)

**Location:** `AgentPreciseAdaptive.java`

```java
// Information gain calculation
double infoGain = Math.max(0, HS - HSQ);
```

**No presentation logic in backend.**

### Data Access Logic (Repository)

**Location:** `SurveyRepository.java`

```java
public interface SurveyRepository extends JpaRepository<Survey, Long> {
    @Query("SELECT s.accessCode FROM Survey s")
    List<String> findAllAccessCodes();
}
```

**No business logic in repositories.**

---

## Technology Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Backend Framework** | Spring Boot 2.x | REST API, dependency injection |
| **Persistence** | Hibernate/JPA | ORM |
| **Database** | PostgreSQL 13 | Relational storage |
| **Inference** | CreMA library | Bayesian inference |
| **Template Engine** | Thymeleaf | Server-side HTML rendering |
| **Frontend** | Vanilla JS | Client-side interactions |
| **Visualization** | D3.js v6 | Charts (entropy over time) |
| **Build** | Maven | Dependency management |
| **Containerization** | Docker | Deployment |

---

## Configuration Management

### Environment Variables

```bash
# Database
DB_DBMS=postgres
DB_URL=jdbc:postgresql://localhost:5432/adapquest
DB_USER=postgres
DB_PASSWORD=secret

# API Key (simple auth)
MAGIC_API_KEY=random-secret-key

# Keycloak (optional)
KEYCLOAK_ENABLED=false
KEYCLOAK_REALM=myrealm
KEYCLOAK_AUTH_SERVER_URL=https://keycloak.example.com/auth
KEYCLOAK_RESOURCE=adapquest-client

# Customization
ADAPQUEST_PAGE_TITLE=AdapQuest
ADAPQUEST_EXIT_URL=https://example.com/survey-complete
SERVER_SERVLET_CONTEXT-PATH=/
```

### application.properties

```properties
spring.datasource.url=${DB_URL}
spring.datasource.username=${DB_USER}
spring.datasource.password=${DB_PASSWORD}
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=false
```

---

## Scalability Considerations

### Current Limitations

1. **In-Memory Session Store:** `Map<token, Agent>` not shared across instances
2. **No Caching:** Inference queries repeated
3. **No Load Balancing:** Sticky sessions required if scaling horizontally

### Scalability Improvements

#### 1. External Session Store (Redis)

```java
@Configuration
public class RedisConfig {
    @Bean
    public RedisTemplate<String, Agent> redisTemplate() {
        // Configure Redis for Agent serialization
    }
}

// In SurveyManagerService
private RedisTemplate<String, Agent> sessionStore;

public void init(SurveyData data) {
    Agent agent = createAgent(data.getSurvey());
    sessionStore.opsForValue().set(data.getToken(), agent, 24, TimeUnit.HOURS);
}
```

#### 2. Caching Layer

```java
@Cacheable(value = "inference", key = "#observations + #variable")
public BayesianFactor query(TIntIntMap observations, int variable) {
    return inference.query(model, observations, variable);
}
```

#### 3. Async Processing

```java
@Async
public CompletableFuture<Question> nextQuestionAsync(SurveyData data) {
    return CompletableFuture.supplyAsync(() -> {
        Agent agent = activeSurveys.get(data.getToken());
        return agent.next();
    });
}
```

---

## Security Architecture

### Authentication

1. **No Auth for Surveys:** Public access via access code
2. **Token-Based Sessions:** UUID tokens (non-guessable)
3. **Optional Keycloak:** For authenticated surveys

### Authorization

1. **Survey Access:** Anyone with access code
2. **Admin Console:** Requires MAGIC_API_KEY or Keycloak admin role

### Data Privacy

1. **Anonymous Sessions:** No PII required
2. **Optional User Tracking:** Via Keycloak subject field
3. **IP Logging:** For analytics only

---

## Summary

### Architectural Strengths

✅ **Clean Separation:** Controllers, services, agents, persistence
✅ **Pluggable Agents:** Easy to add new adaptive algorithms
✅ **State Persistence:** Complete history tracking
✅ **RESTful API:** Stateless, token-based

### Architectural Weaknesses

❌ **In-Memory Sessions:** Not horizontally scalable
❌ **No Caching:** Repeated expensive inference calls
❌ **Monolithic:** Frontend tightly coupled to backend

### Recommendations for Your Project

1. ✅ **Adopt:** Layered architecture, agent strategy pattern
2. 🔧 **Modify:** Replace Bayesian inference with DSPy
3. ⚠️ **Avoid:** In-memory session storage (use Redis from start)
4. ✅ **Keep:** State snapshot pattern, token-based auth
