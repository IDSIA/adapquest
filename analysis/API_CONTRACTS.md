# API Contracts & Backend Integration

Complete REST API documentation for AdapQuest backend.

---

## Table of Contents

1. [Base URL & Authentication](#base-url--authentication)
2. [API Endpoints](#api-endpoints)
3. [Request/Response Examples](#requestresponse-examples)
4. [Session Management](#session-management)
5. [Error Handling](#error-handling)
6. [Integration Patterns](#integration-patterns)

---

## Base URL & Authentication

### Base URL

```
http://localhost:8080/survey
```

**Customization:** Set via environment variable:

```bash
SERVER_SERVLET_CONTEXT-PATH=/custom-path
```

### Authentication

**Two modes:**

1. **API Key (Default):**
   ```bash
   MAGIC_API_KEY=your-secret-key
   ```
   - Used for admin console access
   - Not required for survey endpoints

2. **Keycloak (Optional):**
   ```bash
   KEYCLOAK_ENABLED=true
   KEYCLOAK_REALM=myrealm
   KEYCLOAK_AUTH_SERVER_URL=https://keycloak.example.com/auth
   KEYCLOAK_RESOURCE=adapquest-client
   KEYCLOAK_CREDENTIALS_SECRET=client-secret
   ```
   - Integrates with Keycloak for user authentication
   - Can restrict survey access by role

**Survey Endpoints:** No authentication required for anonymous surveys. Authentication via **session token** after initialization.

---

## API Endpoints

### 1. List Available Surveys

**Endpoint:** `GET /survey/codes`

**Description:** Returns list of all available survey access codes.

**Request:**
```http
GET /survey/codes HTTP/1.1
Host: localhost:8080
Accept: application/json
```

**Response:**
```json
HTTP/1.1 200 OK
Content-Type: application/json

[
  "DEMO2024",
  "PYTHON_ASSESSMENT",
  "JAVA_SKILLS_TEST"
]
```

**Status Codes:**
- `200 OK`: Success

---

### 2. Initialize Survey

**Endpoint:** `GET /survey/init/{accessCode}`

**Description:** Creates a new session for the specified survey. Returns unique token for subsequent requests.

**Request:**
```http
GET /survey/init/DEMO2024 HTTP/1.1
Host: localhost:8080
Accept: application/json
User-Agent: Mozilla/5.0 ...
```

**Response:**
```json
HTTP/1.1 200 OK
Content-Type: application/json

{
  "token": "a3f7b2c9-4d1e-4a2b-8f3c-9d7e6f5a4b3c",
  "surveyId": 1,
  "start": "2025-11-06T10:30:00",
  "remaining": 1800
}
```

**Status Codes:**
- `200 OK`: Session created successfully
- `404 NOT_FOUND`: Invalid access code
- `500 INTERNAL_SERVER_ERROR`: Server error

**Side Effects:**
- Creates `Session` record in database
- Initializes `Agent` in memory
- Saves initial `State` (all skills at max entropy)

**Important:** Store the `token` for all subsequent requests.

---

### 3. Get Next Question

**Endpoint:** `GET /survey/question/{token}`

**Description:** Returns the next question selected by the adaptive engine.

**Request:**
```http
GET /survey/question/a3f7b2c9-4d1e-4a2b-8f3c-9d7e6f5a4b3c HTTP/1.1
Host: localhost:8080
Accept: application/json
```

**Response:**
```json
HTTP/1.1 200 OK
Content-Type: application/json

{
  "id": 42,
  "name": "Q1_Java_Inheritance",
  "explanation": "This question assesses your understanding of OOP concepts.",
  "question": "What is inheritance in Java?",
  "answers": [
    {
      "id": 105,
      "text": "A way to reuse code from parent classes",
      "variable": 10,
      "state": 2
    },
    {
      "id": 106,
      "text": "A method to hide data",
      "variable": 10,
      "state": 1
    },
    {
      "id": 107,
      "text": "A loop construct",
      "variable": 10,
      "state": 0
    }
  ],
  "isExample": false,
  "isMandatory": false,
  "multipleChoice": false,
  "randomAnswers": true,
  "score": 0.42
}
```

**Status Codes:**
- `200 OK`: Question returned
- `204 NO_CONTENT`: Survey finished (call `/survey/results/{token}`)
- `403 FORBIDDEN`: Invalid token
- `500 INTERNAL_SERVER_ERROR`: Server error

**Survey Completion Scenarios:**

1. **Time Expired:**
   ```java
   if (sessions.getRemainingTime(data) <= 0) {
       return HttpStatus.NO_CONTENT;
   }
   ```

2. **Stopping Criteria Met:**
   ```java
   if (manager.isFinished(data)) {
       return HttpStatus.NO_CONTENT;
   }
   ```

3. **No Valid Questions:**
   ```java
   throw new SurveyException("No valid question found!");
   // Returns HttpStatus.NO_CONTENT
   ```

**Score Field:** The `score` field contains the **information gain** calculated by the adaptive engine. Higher score = more informative question.

---

### 4. Submit Answer (JSON)

**Endpoint:** `POST /survey/answer/{token}`

**Description:** Submits answer to current question. Updates internal state.

**Request:**
```http
POST /survey/answer/a3f7b2c9-4d1e-4a2b-8f3c-9d7e6f5a4b3c HTTP/1.1
Host: localhost:8080
Content-Type: application/json
Accept: application/json

{
  "question": 42,
  "answer": 105
}
```

**Response:**
```http
HTTP/1.1 200 OK
```

**Status Codes:**
- `200 OK`: Answer processed
- `400 BAD_REQUEST`: Invalid question/answer ID
- `403 FORBIDDEN`: Invalid token
- `500 INTERNAL_SERVER_ERROR`: Server error

**Side Effects:**
- Updates `observations` in Agent
- Saves `Answer` record
- Saves new `State` snapshot
- Updates `Session.lastAnswerTime`

---

### 5. Submit Answer (Form Data)

**Endpoint:** `POST /survey/answer/{token}`

**Description:** Alternative format for submitting answers, supports multiple answers.

**Request (Single Answer):**
```http
POST /survey/answer/a3f7b2c9-4d1e-4a2b-8f3c-9d7e6f5a4b3c HTTP/1.1
Host: localhost:8080
Content-Type: application/x-www-form-urlencoded

question=42&answers=105
```

**Request (Multiple Answers):**
```http
POST /survey/answer/a3f7b2c9-4d1e-4a2b-8f3c-9d7e6f5a4b3c HTTP/1.1
Host: localhost:8080
Content-Type: application/x-www-form-urlencoded

question=42&answers=105&answers=106&answers=107
```

**Response:**
```http
HTTP/1.1 200 OK
```

**Multiple Choice Handling:**

```java
// Controller code
if (question.getMultipleChoice()) {
    Set<Long> checkedAnswers = new HashSet<>(Arrays.asList(answersId));
    Set<Integer> variables = new HashSet<>(question.getVariables());

    // Add checked answers
    List<QuestionAnswer> answers = question.getAnswersAvailable().stream()
        .filter(qa -> checkedAnswers.contains(qa.getId()))
        .collect(Collectors.toList());

    // Add unchecked answers (state = 0)
    variables.forEach(v -> {
        if (!answersContainVariable(answers, v)) {
            answers.add(question.getQuestionAnswer(v, 0));
        }
    });

    // Process all answers
    answers.forEach(qa -> manager.checkAnswer(data, new Answer().setQuestionAnswer(qa)));
}
```

**Key Insight:** For multiple choice questions with `yesOnly=false`, unchecked boxes also contribute evidence (state=0).

---

### 6. Get Current State

**Endpoint:** `GET /survey/state/{token}`

**Description:** Returns current assessment state (skill scores, probabilities).

**Request:**
```http
GET /survey/state/a3f7b2c9-4d1e-4a2b-8f3c-9d7e6f5a4b3c HTTP/1.1
Host: localhost:8080
Accept: application/json
```

**Response:**
```json
HTTP/1.1 200 OK
Content-Type: application/json

{
  "skillDistribution": {
    "Java Programming": {
      "skillName": "Java Programming",
      "probabilities": [0.1, 0.7, 0.2],
      "stateNames": ["Beginner", "Intermediate", "Advanced"]
    },
    "Python Programming": {
      "skillName": "Python Programming",
      "probabilities": [0.5, 0.3, 0.2],
      "stateNames": ["Beginner", "Intermediate", "Advanced"]
    }
  },
  "scoreDistribution": {
    "Java Programming": 0.65,
    "Python Programming": 0.85
  },
  "questionsPerSkill": {
    "Java Programming": 5,
    "Python Programming": 2
  },
  "completedSkills": ["Java Programming"],
  "scoreAverage": 0.75,
  "totalAnswers": 7
}
```

**Status Codes:**
- `200 OK`: State returned
- `403 FORBIDDEN`: Invalid token
- `404 NOT_FOUND`: No state found

**Use Cases:**
- Display progress to user
- Show confidence levels
- Visualize skill assessment

---

### 7. Get All States (History)

**Endpoint:** `GET /survey/states/{token}`

**Description:** Returns complete history of states (one per answer).

**Request:**
```http
GET /survey/states/a3f7b2c9-4d1e-4a2b-8f3c-9d7e6f5a4b3c HTTP/1.1
Host: localhost:8080
Accept: application/json
```

**Response:**
```json
HTTP/1.1 200 OK
Content-Type: application/json

[
  {
    "scoreDistribution": {"Java Programming": 1.0, "Python Programming": 1.0},
    "scoreAverage": 1.0,
    "totalAnswers": 0
  },
  {
    "scoreDistribution": {"Java Programming": 0.85, "Python Programming": 1.0},
    "scoreAverage": 0.925,
    "totalAnswers": 1
  },
  {
    "scoreDistribution": {"Java Programming": 0.65, "Python Programming": 0.95},
    "scoreAverage": 0.80,
    "totalAnswers": 2
  }
]
```

**Status Codes:**
- `200 OK`: States returned
- `403 FORBIDDEN`: Invalid token
- `404 NOT_FOUND`: No states found

**Use Cases:**
- Visualize entropy reduction over time
- Generate learning curves
- Analyze assessment progression

---

### 8. Get All Answers

**Endpoint:** `GET /survey/answers/{token}`

**Description:** Returns all answers submitted in this session.

**Request:**
```http
GET /survey/answers/a3f7b2c9-4d1e-4a2b-8f3c-9d7e6f5a4b3c HTTP/1.1
Host: localhost:8080
Accept: application/json
```

**Response:**
```json
HTTP/1.1 200 OK
Content-Type: application/json

[
  {
    "id": 1,
    "isCorrect": true,
    "creation": "2025-11-06T10:31:05",
    "questionAnswer": {
      "id": 105,
      "text": "A way to reuse code from parent classes",
      "variable": 10,
      "state": 2
    }
  },
  {
    "id": 2,
    "isCorrect": false,
    "creation": "2025-11-06T10:32:15",
    "questionAnswer": {
      "id": 112,
      "text": "len()",
      "variable": 15,
      "state": 0
    }
  }
]
```

**Status Codes:**
- `200 OK`: Answers returned
- `403 FORBIDDEN`: Invalid token

---

### 9. Get Question Ranking

**Endpoint:** `GET /survey/rank/{token}`

**Description:** Returns ranked list of all available questions by information gain.

**Request:**
```http
GET /survey/rank/a3f7b2c9-4d1e-4a2b-8f3c-9d7e6f5a4b3c HTTP/1.1
Host: localhost:8080
Accept: application/json
```

**Response:**
```json
HTTP/1.1 200 OK
Content-Type: application/json

[
  {
    "id": 48,
    "name": "Q5_Python_Lists",
    "question": "How do you access the last element of a list?",
    "score": 0.78,
    ...
  },
  {
    "id": 42,
    "name": "Q1_Java_Inheritance",
    "question": "What is inheritance in Java?",
    "score": 0.42,
    ...
  },
  {
    "id": 55,
    "name": "Q8_Java_Polymorphism",
    "question": "Explain polymorphism.",
    "score": 0.21,
    ...
  }
]
```

**Status Codes:**
- `200 OK`: Rankings returned
- `204 NO_CONTENT`: Survey finished
- `403 FORBIDDEN`: Invalid token

**Use Case:** Useful for batch question displays. Client can select top N questions to show simultaneously.

---

### 10. Get Final Results

**Endpoint:** `GET /survey/results/{token}`

**Description:** Returns final assessment results.

**Request:**
```http
GET /survey/results/a3f7b2c9-4d1e-4a2b-8f3c-9d7e6f5a4b3c HTTP/1.1
Host: localhost:8080
Accept: application/json
```

**Response:**
```json
HTTP/1.1 200 OK
Content-Type: application/json

{
  "token": "a3f7b2c9-4d1e-4a2b-8f3c-9d7e6f5a4b3c",
  "start": "2025-11-06T10:30:00",
  "end": "2025-11-06T10:45:32",
  "duration": 932,
  "state": {
    "skillDistribution": {
      "Java Programming": {
        "skillName": "Java Programming",
        "probabilities": [0.05, 0.25, 0.70],
        "stateNames": ["Beginner", "Intermediate", "Advanced"]
      }
    },
    "scoreDistribution": {
      "Java Programming": 0.35
    },
    "scoreAverage": 0.35,
    "totalAnswers": 12
  }
}
```

**Status Codes:**
- `200 OK`: Results returned
- `403 FORBIDDEN`: Invalid token
- `404 NOT_FOUND`: No state found

**Interpretation:**
- **Low entropy (< 0.5):** High confidence in assessment
- **High entropy (> 0.8):** Low confidence, needs more questions
- **Probabilities:** Final skill level distribution

---

## Request/Response Examples

### Complete Survey Flow

```bash
# 1. Initialize survey
curl -X GET http://localhost:8080/survey/init/DEMO2024 \
  -H "Accept: application/json"

# Response:
{
  "token": "a3f7b2c9-4d1e-4a2b-8f3c-9d7e6f5a4b3c",
  "surveyId": 1,
  "start": "2025-11-06T10:30:00",
  "remaining": 1800
}

# 2. Get first question
curl -X GET http://localhost:8080/survey/question/a3f7b2c9-4d1e-4a2b-8f3c-9d7e6f5a4b3c \
  -H "Accept: application/json"

# Response:
{
  "id": 42,
  "question": "What is inheritance in Java?",
  "answers": [
    {"id": 105, "text": "A way to reuse code from parent classes", ...},
    {"id": 106, "text": "A method to hide data", ...}
  ],
  ...
}

# 3. Submit answer
curl -X POST http://localhost:8080/survey/answer/a3f7b2c9-4d1e-4a2b-8f3c-9d7e6f5a4b3c \
  -H "Content-Type: application/json" \
  -d '{"question": 42, "answer": 105}'

# Response: 200 OK

# 4. Get current state
curl -X GET http://localhost:8080/survey/state/a3f7b2c9-4d1e-4a2b-8f3c-9d7e6f5a4b3c \
  -H "Accept: application/json"

# Response:
{
  "scoreDistribution": {"Java Programming": 0.85},
  "totalAnswers": 1,
  ...
}

# 5. Repeat steps 2-4 until survey ends

# 6. Get final results
curl -X GET http://localhost:8080/survey/results/a3f7b2c9-4d1e-4a2b-8f3c-9d7e6f5a4b3c \
  -H "Accept: application/json"

# Response:
{
  "token": "...",
  "duration": 932,
  "state": {...}
}
```

---

## Session Management

### Session Lifecycle

```
┌─────────────────────────────────────────────────────────────┐
│                    Session Lifecycle                        │
└─────────────────────────────────────────────────────────────┘

1. INIT: GET /survey/init/{accessCode}
   → Create Session record (DB)
   → Generate UUID token
   → Initialize Agent (memory)
   → Save initial State (DB)

2. ACTIVE: Repeated calls
   → GET /survey/question/{token}
   → POST /survey/answer/{token}
   → Session.lastAnswerTime updated

3. COMPLETE: When stopping criteria met
   → Manager.complete(data) called
   → Session.end = now
   → Agent removed from memory

4. RESULTS: GET /survey/results/{token}
   → Retrieve final State from DB
```

### Session Storage

**Database (Persistent):**
- `Session` record
- `State` history
- `Answer` history

**Memory (Ephemeral):**
- `Agent` instance (adaptive engine)
- `observations` (evidence map)
- `questionsAvailable`, `questionsDone`

**Critical:** If server restarts, all active Agents are lost. Users would need to restart surveys.

---

### Time Limits

**Configuration:**

```java
// Survey configuration
Survey.duration = 1800;  // 30 minutes in seconds
```

**Enforcement:**

```java
// SurveyController.nextQuestion()
if (sessions.getRemainingTime(data) <= 0) {
    manager.complete(data);
    sessions.endSurvey(session);
    return HttpStatus.NO_CONTENT;
}

// SessionService.getRemainingTime()
public Long getRemainingTime(SurveyData data) {
    Survey survey = surveys.findById(data.getSurveyId());
    if (survey.getDuration() == null) {
        return Long.MAX_VALUE;  // Unlimited
    }

    Session session = sessions.findByToken(data.getToken());
    long elapsed = Duration.between(session.getStart(), LocalDateTime.now()).getSeconds();
    return Math.max(0, survey.getDuration() - elapsed);
}
```

**Client Responsibility:** Client should poll `/survey/question/{token}` to check for time expiration. Server returns `204 NO_CONTENT` when time is up.

---

## Error Handling

### HTTP Status Codes

| Code | Meaning | Scenarios |
|------|---------|-----------|
| `200 OK` | Success | Request processed successfully |
| `204 NO_CONTENT` | Survey finished | Time expired, stopping criteria met, or no questions left |
| `400 BAD_REQUEST` | Invalid input | Missing question/answer ID, malformed data |
| `403 FORBIDDEN` | Invalid token | Token not found or expired |
| `404 NOT_FOUND` | Resource not found | Invalid access code, no state found |
| `500 INTERNAL_SERVER_ERROR` | Server error | Unexpected exception |

### Error Response Format

**No standard error response body.** Only HTTP status codes are used.

**Example:**

```http
POST /survey/answer/invalid-token HTTP/1.1

HTTP/1.1 403 FORBIDDEN
```

**Recommendation for clients:** Check status code and handle accordingly.

---

### Exception Handling

**File:** `SurveyController.java`

```java
try {
    final Question q = manager.nextQuestion(data);
    return new ResponseEntity<>(Convert.toResponse(q), HttpStatus.OK);
} catch (SessionException e) {
    logger.error(e.getMessage());
    return new ResponseEntity<>(HttpStatus.INTERNAL_SERVER_ERROR);
} catch (SurveyException e) {
    if (e.getMessage().equals("Finished")) {
        logger.info("User with token={} has ended", token);
        manager.complete(data);
        sessions.endSurvey(session);
    }
    return new ResponseEntity<>(HttpStatus.NO_CONTENT);
}
```

**Key Exceptions:**

1. **SessionException:** Invalid token, session not found
2. **SurveyException("Finished"):** Stopping criteria met
3. **SurveyException("No valid question found!"):** All questions exhausted

---

## Integration Patterns

### Stateless REST Architecture

```
Client                          Server
  │                                │
  ├──── GET /init/{code} ────────→ │
  │                                ├─ Create Session + Agent
  │ ←──── {token} ─────────────────┤
  │                                │
  ├──── GET /question/{token} ────→ │
  │                                ├─ Lookup Agent by token
  │                                ├─ Agent.nextQuestion()
  │ ←──── {question} ──────────────┤
  │                                │
  ├──── POST /answer/{token} ─────→ │
  │       {answer}                  ├─ Lookup Agent by token
  │                                ├─ Agent.check(answer)
  │                                ├─ Save State
  │ ←──── 200 OK ──────────────────┤
  │                                │
```

**Key Pattern:** Token-based session management. All state is server-side.

---

### Caching Strategy

**Current Implementation:** No caching.

**Opportunities:**

1. **HTTP Caching:**
   ```http
   GET /survey/question/{token}
   Cache-Control: no-store  # Always fetch latest
   ```

2. **Server-Side Caching:**
   ```java
   // Cache inference results
   Map<Observations, Map<Variable, BayesianFactor>> queryCache;

   BayesianFactor cachedQuery(TIntIntMap obs, int var) {
       return queryCache
           .computeIfAbsent(obs.hashCode(), k -> new HashMap<>())
           .computeIfAbsent(var, v -> inference.query(model, obs, var));
   }
   ```

**Trade-off:** Memory vs compute time.

---

### Network Optimizations

**Current:** Each question requires 2 requests:
1. `GET /survey/question/{token}`
2. `POST /survey/answer/{token}`

**Alternative (Batch):**

```
POST /survey/answers/{token}
{
  "answers": [
    {"question": 42, "answer": 105},
    {"question": 43, "answer": 110},
    {"question": 44, "answer": 115}
  ]
}

Response:
{
  "nextQuestions": [...]  // Next batch
}
```

**Not currently implemented,** but `/survey/rank/{token}` provides building blocks.

---

### WebSocket Alternative

For real-time applications, consider WebSocket:

```javascript
const ws = new WebSocket('ws://localhost:8080/survey/stream');

ws.send(JSON.stringify({
  action: 'init',
  accessCode: 'DEMO2024'
}));

ws.onmessage = (event) => {
  const msg = JSON.parse(event.data);
  if (msg.type === 'question') {
    displayQuestion(msg.question);
  }
};

function submitAnswer(questionId, answerId) {
  ws.send(JSON.stringify({
    action: 'answer',
    question: questionId,
    answer: answerId
  }));
}
```

**Not currently implemented,** but the Agent architecture supports it.

---

### CORS Configuration

For browser-based clients:

```java
// Add to application.properties
spring.web.cors.allowed-origins=https://example.com
spring.web.cors.allowed-methods=GET,POST
spring.web.cors.allowed-headers=*
```

Or programmatically:

```java
@Configuration
public class CorsConfig implements WebMvcConfigurer {
    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/survey/**")
            .allowedOrigins("https://example.com")
            .allowedMethods("GET", "POST")
            .allowCredentials(true);
    }
}
```

---

## Summary

### API Surface

| Endpoint | Method | Purpose | Auth |
|----------|--------|---------|------|
| `/survey/codes` | GET | List surveys | None |
| `/survey/init/{code}` | GET | Start session | None |
| `/survey/question/{token}` | GET | Get next question | Token |
| `/survey/answer/{token}` | POST | Submit answer | Token |
| `/survey/state/{token}` | GET | Get current state | Token |
| `/survey/states/{token}` | GET | Get state history | Token |
| `/survey/answers/{token}` | GET | Get answer history | Token |
| `/survey/rank/{token}` | GET | Rank questions | Token |
| `/survey/results/{token}` | GET | Get final results | Token |

### Integration Checklist

- [x] Stateless REST API
- [x] Session token authentication
- [x] JSON request/response
- [x] Form data support
- [x] Multiple answer support
- [x] Time limit enforcement
- [x] State persistence
- [ ] Horizontal scalability (needs external session store)
- [ ] HTTP caching headers
- [ ] Batch question/answer endpoints
- [ ] WebSocket support
- [ ] GraphQL alternative

### Best Practices

1. **Always validate token:** Check for 403/404 responses
2. **Handle 204 NO_CONTENT:** Survey is finished, redirect to results
3. **Poll for questions:** Don't assume questions are always available
4. **Save token securely:** It's the only credential for the session
5. **Display remaining time:** Use `remaining` field from init response
6. **Show progress:** Use state endpoint for progress bars
7. **Implement retry logic:** Network failures can happen

**Golden Pattern:** The token-based session management is clean, simple, and production-ready. The lack of horizontal scalability is the main limitation for high-traffic scenarios.
