# Edge Cases & Gotchas

Critical edge cases, known issues, and handling strategies.

---

## 1. Browser Close/Refresh

### Problem

User closes browser or refreshes page mid-survey.

### Current Behavior

- ✅ **Session persists:** Token in database
- ✅ **Agent persists:** In memory (survives refresh if same server)
- ✅ **State persists:** History in database
- ❌ **No client-side persistence:** User must save token manually

### Recovery

```bash
# User can resume if they have the token
GET /survey/question/{saved-token}
```

**Gap:** No automatic token recovery if user loses it.

### Recommendation

```javascript
// Client-side: Save token to localStorage
localStorage.setItem('survey_token', token);

// On page load
const savedToken = localStorage.getItem('survey_token');
if (savedToken) {
    resumeSurvey(savedToken);
}
```

---

## 2. Server Restart

### Problem

Server restarts while users have active surveys.

### Current Behavior

- ✅ **Sessions persist:** In database
- ❌ **Agents lost:** In-memory `Map<token, Agent>` cleared
- ✅ **States persist:** History in database
- ❌ **Cannot resume:** `activeSurveys.get(token)` returns null

### Error

```java
// SurveyManagerService
Agent agent = activeSurveys.get(token);
// agent == null → NullPointerException
```

### Workaround

```java
public Agent getSurvey(SurveyData data) throws SurveyException {
    Agent agent = activeSurveys.get(data.getToken());

    if (agent == null) {
        // Attempt recovery
        Session session = sessionRepository.findByToken(data.getToken());
        if (session != null && session.getEnd() == null) {
            // Recreate agent from database state
            agent = recreateAgent(session);
            activeSurveys.put(data.getToken(), agent);
        } else {
            throw new SurveyException("Session expired or not found");
        }
    }

    return agent;
}

private Agent recreateAgent(Session session) {
    Survey survey = session.getSurvey();
    Agent agent = createAgent(survey, null);

    // Restore observations from answers
    List<Answer> answers = answerRepository.findAllBySession(session);
    for (Answer answer : answers) {
        agent.check(answer);
    }

    return agent;
}
```

**Not currently implemented.**

---

## 3. Time Limit Expiration

### Problem

Survey has time limit. What if user is mid-question when time expires?

### Current Behavior

```java
// SurveyController.nextQuestion()
if (sessions.getRemainingTime(data) <= 0) {
    manager.complete(data);
    sessions.endSurvey(session);
    return new ResponseEntity<>(HttpStatus.NO_CONTENT);
}
```

**User receives 204 NO_CONTENT. Current question is lost.**

### Edge Case

1. User receives question with 5 seconds remaining
2. User spends 30 seconds answering
3. User submits answer
4. **What happens?**

**Answer:** No explicit check in `checkAnswer()`. Answer is accepted.

### Recommendation

```java
@PostMapping("/answer/{token}")
public ResponseEntity<SurveyData> checkAnswer(...) {
    if (sessions.getRemainingTime(data) <= 0) {
        return new ResponseEntity<>(HttpStatus.REQUEST_TIMEOUT);
    }
    // ... process answer
}
```

---

## 4. Duplicate Answer Submission

### Problem

User submits same answer twice (double-click, network retry).

### Current Behavior

```java
// No idempotency check
answers.save(answer);  // Saves duplicate Answer record
agent.check(answer);   // Updates observations again
```

**Result:** Same answer recorded twice, observations may be inconsistent.

### Recommendation

```java
@PostMapping("/answer/{token}")
public ResponseEntity<SurveyData> checkAnswer(...) {
    // Check if this question already answered
    boolean alreadyAnswered = answerRepository.existsBySessionAndQuestionId(
        session, questionId
    );

    if (alreadyAnswered) {
        return new ResponseEntity<>(HttpStatus.CONFLICT);
    }

    // ... process answer
}
```

---

## 5. Questions With No Answers

### Problem

Question has no valid answers (data error).

### Current Behavior

```java
// Question.answersAvailable is empty or null
for (int i = 0; i < numStates; i++) {
    question.getQuestionAnswer(Q, i).observe(qi);
    // getQuestionAnswer returns null → NullPointerException
}
```

### Recommendation

```java
// In AgentPreciseAdaptive.nextQuestion()
if (question.getAnswersAvailable().isEmpty()) {
    logger.warn("Question {} has no answers", question.getId());
    continue;  // Skip this question
}
```

---

## 6. All Skills Complete But Questions Remain

### Problem

All skills reach upper threshold, but `questionTotalMin` not met.

### Current Behavior

```java
// AgentPreciseAdaptive.checkStop()
if (questionsDone.size() < survey.getQuestionTotalMin()
    && skills.stream().anyMatch(this::isSkillValid)) {
    return false;  // Keep going
}
```

**But all skills are invalid (mastered).** Loop continues, no valid questions → throws exception.

### Actual Behavior

```java
// nextQuestion()
if (nextQuestion == null)
    throw new SurveyException("No valid question found!");
```

**Controller catches this and returns 204 NO_CONTENT.**

**Gap:** Minimum total questions not guaranteed if skills complete early.

### Recommendation

```java
// Add to Survey configuration
private Boolean forceMinimumQuestions = false;

// In checkStop()
if (forceMinimumQuestions && questionsDone.size() < questionTotalMin) {
    // Continue even if all skills complete
    // Select questions randomly from depleted skills
    return false;
}
```

---

## 7. Negative Information Gain

### Problem

Sometimes `H(S) < H(S|Q)` (entropy increases).

### Current Behavior

```java
double infoGain = Math.max(0, HS - HSQ);
```

**Negative values are clamped to 0.**

### Root Cause

1. **Numerical instability:** Floating-point errors
2. **Model mismatch:** Question is actually confusing
3. **Approximate inference:** Loopy BP not exact

**This is expected and handled correctly.**

---

## 8. Multiple Choice: No Boxes Checked

### Problem

User submits multiple-choice question without checking any boxes.

### Current Behavior

```java
@RequestParam(value = "answers", required = false) Long[] answersId

if (answersId == null) {
    return new ResponseEntity<>(HttpStatus.BAD_REQUEST);
}
```

**Returns 400 BAD_REQUEST.**

### Alternative Interpretation

"No boxes checked" could mean "all variables = 0 state" (negative evidence).

```java
if (answersId == null || answersId.length == 0) {
    // Set all variables to state 0
    question.getVariables().forEach(v -> {
        Answer answer = new Answer()
            .setQuestionAnswer(question.getQuestionAnswer(v, 0));
        manager.checkAnswer(data, answer);
    });
}
```

**Not currently implemented.**

---

## 9. UAI Model Parse Errors

### Problem

Survey has invalid `modelData` (UAI format).

### Current Behavior

```java
// CreMA library throws exception during Agent initialization
agent = new AgentPreciseAdaptive(survey, seed, scoring);
// → Exception propagates to controller
```

**User sees 500 INTERNAL_SERVER_ERROR.**

### Recommendation

```java
// Validate model on survey creation
public void validateModel(String modelData) throws InvalidModelException {
    try {
        DAGModel<BayesianFactor> model = UAIParser.read(modelData);
        // Additional checks: variables match questions, etc.
    } catch (Exception e) {
        throw new InvalidModelException("Invalid UAI format: " + e.getMessage());
    }
}
```

---

## 10. Observations Map Size

### Problem

Very long surveys with many questions → large `observations` map.

### Current Impact

```java
// TIntIntHashMap observations
// Each entry: ~16 bytes (int key + int value + overhead)
// 1000 questions → ~16 KB

// Not a problem for typical surveys (< 100 questions)
```

**No issue in practice.**

---

## TODOs, FIXMEs, and Comments

### Found in Codebase

#### SurveyController.java:153

```java
// TODO: initialize a timer or timeout for the time-limit achieved
// when someone leave the survey
```

**Meaning:** Currently, time limit only checked on `/question` request. User could pause survey indefinitely.

**Recommendation:** Background job to expire sessions.

```java
@Scheduled(fixedRate = 60000)  // Every minute
public void expireTimedOutSessions() {
    List<Session> active = sessionRepository.findAllByEndIsNull();
    for (Session session : active) {
        if (isExpired(session)) {
            manager.complete(new SurveyData().setFromSession(session));
            session.setEnd(LocalDateTime.now());
            sessionRepository.save(session);
        }
    }
}
```

#### SurveyController.java:178

```java
// TODO: getActiveTests?
```

**Meaning:** Endpoint to list all active sessions. Not implemented.

#### Survey.java:155

```java
// TODO: maybe consider
//  (1) a pool of questions shared between surveys?
//  (2) group of questions instead of a single question?
```

**Meaning:** Future enhancements for question reuse.

---

## Known Limitations

### 1. No Client-Side Validation

Form validation is **server-side only**.

**Example:**
```html
<input type="radio" name="answerId" required>
```

**Missing:** HTML5 validation attributes, JavaScript validation.

---

### 2. No Retry Logic

Network failures require manual retry.

**Recommendation:**
```javascript
async function submitAnswerWithRetry(token, answer, maxRetries = 3) {
    for (let i = 0; i < maxRetries; i++) {
        try {
            const response = await fetch(`/survey/answer/${token}`, {
                method: 'POST',
                body: JSON.stringify(answer)
            });
            if (response.ok) return;
        } catch (error) {
            if (i === maxRetries - 1) throw error;
            await sleep(1000 * Math.pow(2, i));  // Exponential backoff
        }
    }
}
```

---

### 3. No Audio/File Upload Support

Current question types are text-only.

**Gap:** No support for:
- Audio responses
- File uploads
- Drawing/canvas inputs

**Workaround:** External service for media processing, then submit result as text.

---

### 4. No Undo

Once answer submitted, cannot change.

**Workaround:** Admin console could implement answer deletion.

---

### 5. No Question Preview

User cannot see how many questions remain.

**Workaround:** Use state API to show progress.

```javascript
async function showProgress() {
    const state = await fetch(`/survey/state/${token}`).then(r => r.json());
    const progress = state.totalAnswers; // No max available
    document.getElementById('progress').textContent = `${progress} questions answered`;
}
```

**Gap:** No way to know total questions (it's adaptive).

---

## Summary: Critical Edge Cases

| Edge Case | Current Behavior | Risk | Recommendation |
|-----------|------------------|------|----------------|
| **Browser close** | Session persists, agent in memory | Medium | localStorage token |
| **Server restart** | Agents lost, sessions intact | High | Agent recreation or Redis |
| **Time expiration** | Checked on question request only | Low | Check on answer submit |
| **Duplicate submission** | Accepted, duplicate records | Medium | Idempotency check |
| **No answers** | NullPointerException | Low | Skip validation |
| **Skill complete early** | May not meet minimum | Medium | Force minimum flag |
| **Negative info gain** | Clamped to 0 | None | Already handled |
| **No boxes checked** | 400 error | Low | Interpret as all-negative |
| **Invalid model** | 500 error | High | Validate on upload |
| **Long surveys** | No issues | None | Already efficient |

**Priority Fixes:**

1. ⚠️ **High:** Server restart recovery
2. ⚠️ **High:** Model validation
3. ⚠️ **Medium:** Duplicate submission prevention
4. ⚠️ **Medium:** LocalStorage token persistence
