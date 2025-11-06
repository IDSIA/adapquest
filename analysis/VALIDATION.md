# Validation & Error Handling

Complete documentation of validation strategies and error handling.

---

## Validation Layers

### 1. Database Constraints (First Line)

**File:** Entity classes with JPA annotations

```java
@Entity
public class Survey {
    @Column(unique = true)
    private String accessCode;  // Database UNIQUE constraint

    @Column(length = 1048575)
    private String modelData;   // Max 1MB
}

@Entity
public class Session {
    @Column(unique = true)
    private String token;       // Database UNIQUE constraint
}
```

**Enforced by:** PostgreSQL
**Error:** SQL exception → 500 error

---

### 2. Controller Validation (Second Line)

**File:** `SurveyController.java`

#### Input Validation

```java
@PostMapping("/answer/{token}")
public ResponseEntity<SurveyData> checkAnswer(
    @PathVariable String token,
    @RequestParam("question") Long questionId,
    @RequestParam(value = "answers") Long[] answersId
) {
    // Check for null parameters
    if (questionId == null) {
        return new ResponseEntity<>(HttpStatus.BAD_REQUEST);
    }

    if (answersId == null) {
        return new ResponseEntity<>(HttpStatus.BAD_REQUEST);
    }

    // ... process
}
```

#### Token Validation

```java
try {
    Session session = sessions.getSession(token);
} catch (SessionException e) {
    logger.error(e.getMessage());
    return new ResponseEntity<>(HttpStatus.FORBIDDEN);
}
```

---

### 3. Service Layer Validation (Third Line)

**File:** `SurveyManagerService.java`

```java
public Question nextQuestion(SurveyData data) throws SurveyException {
    Agent agent = activeSurveys.get(data.getToken());

    if (agent == null) {
        throw new SurveyException("No active survey for token");
    }

    return agent.next();
}
```

---

### 4. Agent Validation (Fourth Line)

**File:** `AgentPreciseAdaptive.java`

```java
public Question nextQuestion() throws SurveyException {
    Question nextQuestion = null;
    // ... selection logic

    if (nextQuestion == null) {
        throw new SurveyException("No valid question found!");
    }

    return nextQuestion;
}
```

---

## Validation Strategies

### Client-Side Validation

**Current:** ❌ NOT IMPLEMENTED

**HTML5 validation missing:**

```html
<!-- Current (no validation) -->
<input type="radio" name="answerId" value="${answer.id}">

<!-- Should be: -->
<input type="radio" name="answerId" value="${answer.id}" required>
<button type="submit">Submit</button>
```

**JavaScript validation missing:** No checks before submission.

**Recommendation:**

```javascript
function validateForm() {
    const question = document.querySelector('[name="questionId"]').value;
    const answer = document.querySelector('[name="answerId"]:checked');

    if (!answer) {
        alert("Please select an answer");
        return false;
    }

    return true;
}

form.addEventListener('submit', (e) => {
    if (!validateForm()) {
        e.preventDefault();
    }
});
```

---

### Server-Side Validation (PRIMARY)

**All validation is server-side.**

#### Question Validation

```java
// Check question exists
Question q = questions.findQuestionBySurveyIdAndId(surveyId, questionId);
if (q == null) {
    return new ResponseEntity<>(HttpStatus.BAD_REQUEST);
}
```

#### Answer Validation

```java
// Check answer exists and belongs to question
QuestionAnswer qa = questionAnswers.findByIdAndQuestionId(answerId, questionId);
if (qa == null) {
    return new ResponseEntity<>(HttpStatus.BAD_REQUEST);
}
```

#### Multiple Choice Validation

```java
if (question.getMultipleChoice()) {
    Set<Long> checkedAnswers = new HashSet<>(Arrays.asList(answersId));

    // All checked answers must be valid
    for (Long answerId : checkedAnswers) {
        QuestionAnswer qa = questionAnswers.findById(answerId);
        if (qa == null || !qa.getQuestion().equals(question)) {
            return new ResponseEntity<>(HttpStatus.BAD_REQUEST);
        }
    }
}
```

---

## Error Handling

### Exception Hierarchy

```
Exception
└─ RuntimeException
   ├─ SessionException (invalid token, session not found)
   └─ SurveyException (no valid questions, survey finished)
```

### HTTP Status Codes

| Code | Meaning | Trigger |
|------|---------|---------|
| `200 OK` | Success | Normal operation |
| `204 NO_CONTENT` | Survey finished | Stopping criteria met, time expired |
| `400 BAD_REQUEST` | Invalid input | Null parameters, invalid IDs |
| `403 FORBIDDEN` | Invalid session | Token not found |
| `404 NOT_FOUND` | Resource not found | Invalid access code, no state |
| `500 INTERNAL_SERVER_ERROR` | Server error | Unexpected exception |

---

### Exception Handling Examples

#### SessionException

```java
@GetMapping("/question/{token}")
public ResponseEntity<ResponseQuestion> nextQuestion(@PathVariable String token) {
    try {
        Session session = sessions.getSession(token);
        // ... process
    } catch (SessionException e) {
        logger.error(e.getMessage());
        return new ResponseEntity<>(HttpStatus.FORBIDDEN);
    }
}
```

#### SurveyException

```java
try {
    Question q = manager.nextQuestion(data);
    return new ResponseEntity<>(Convert.toResponse(q), HttpStatus.OK);
} catch (SurveyException e) {
    if (e.getMessage().equals("Finished")) {
        manager.complete(data);
        sessions.endSurvey(session);
    }
    return new ResponseEntity<>(HttpStatus.NO_CONTENT);
}
```

#### Generic Exception

```java
} catch (Exception e) {
    logger.error("Unexpected error", e);
    return new ResponseEntity<>(HttpStatus.INTERNAL_SERVER_ERROR);
}
```

---

## Question Type Validation

### Single Choice

**Requirements:**
- Exactly one answer selected
- Answer belongs to question

```java
if (!question.getMultipleChoice() && answersId.length != 1) {
    return new ResponseEntity<>(HttpStatus.BAD_REQUEST);
}
```

### Multiple Choice

**Requirements:**
- One or more answers selected
- All answers belong to question
- If `yesOnly=true`, only checked boxes matter

```java
if (question.getMultipleChoice()) {
    Set<Long> checkedAnswers = new HashSet<>(Arrays.asList(answersId));

    for (QuestionAnswer qa : question.getAnswersAvailable()) {
        boolean isChecked = checkedAnswers.contains(qa.getId());

        if (question.getYesOnly() && !isChecked) {
            continue;  // Skip unchecked if yesOnly
        }

        // Record all answers (checked = state 1, unchecked = state 0)
        int state = isChecked ? qa.getState() : 0;
        // ... process
    }
}
```

---

## Time Limit Validation

**Check on question request:**

```java
if (sessions.getRemainingTime(data) <= 0) {
    logger.info("User with token={} has ended with no remaining time", token);
    manager.complete(data);
    sessions.endSurvey(session);
    return new ResponseEntity<>(HttpStatus.NO_CONTENT);
}
```

**NOT checked on answer submission** (gap).

**Recommendation:** Add check to answer endpoint.

---

## Session State Validation

### Valid Transitions

```
INIT → ACTIVE → FINISHED

Valid:
  INIT → GET /question → ACTIVE
  ACTIVE → POST /answer → ACTIVE
  ACTIVE → GET /question → FINISHED (if stopping criteria met)
  FINISHED → GET /results → FINISHED

Invalid:
  INIT → POST /answer (no current question)
  FINISHED → GET /question (survey already ended)
  FINISHED → POST /answer (survey already ended)
```

### Enforcement

```java
// Check if survey already finished
if (manager.isFinished(data)) {
    logger.info("User with token={} has ended", token);
    manager.complete(data);
    sessions.endSurvey(session);
    return new ResponseEntity<>(HttpStatus.NO_CONTENT);
}
```

---

## Error Response Format

**Current:** No response body for errors, only status codes.

**Example:**

```http
POST /survey/answer/invalid-token

HTTP/1.1 403 FORBIDDEN
(empty body)
```

**Recommendation:** Structured error responses.

```json
{
  "error": "SessionNotFound",
  "message": "No active session found for token",
  "timestamp": "2025-11-06T10:30:00Z"
}
```

**Implementation:**

```java
public class ErrorResponse {
    private String error;
    private String message;
    private LocalDateTime timestamp;
}

@ExceptionHandler(SessionException.class)
public ResponseEntity<ErrorResponse> handleSessionException(SessionException e) {
    ErrorResponse error = new ErrorResponse()
        .setError("SessionNotFound")
        .setMessage(e.getMessage())
        .setTimestamp(LocalDateTime.now());

    return ResponseEntity.status(HttpStatus.FORBIDDEN).body(error);
}
```

---

## Validation Summary

### Strengths

✅ **Comprehensive server-side validation**
✅ **Database constraints**
✅ **Multiple validation layers**
✅ **Clear exception handling**

### Weaknesses

❌ **No client-side validation** (UX issue)
❌ **No structured error responses** (API issue)
❌ **Time limit check missing on answer submit**
❌ **No idempotency checks** (duplicate submission)

### Recommendations

1. ✅ Add HTML5/JavaScript form validation
2. ✅ Add structured error responses
3. ✅ Add time limit check to answer endpoint
4. ✅ Add idempotency checks (prevent duplicate answers)
5. ✅ Add request validation annotations (JSR-303)

**Example with JSR-303:**

```java
public class RequestAnswer {
    @NotNull(message = "Question ID is required")
    @Positive(message = "Question ID must be positive")
    public Long question;

    @NotNull(message = "Answer ID is required")
    @Positive(message = "Answer ID must be positive")
    public Long answer;
}

@PostMapping("/answer/{token}")
public ResponseEntity<SurveyData> checkAnswer(
    @PathVariable String token,
    @Valid @RequestBody RequestAnswer answer  // @Valid triggers validation
)
```
