# Batch/Grouping of Questions

Analysis of multi-question display and batch submission capabilities.

---

## Current Implementation

**Status:** ❌ NOT IMPLEMENTED

AdapQuest displays **one question at a time** in a sequential flow.

### Evidence

**File:** `survey.html`

```html
<form method="post">
    <input name="questionId" value="${question.id}">
    <div><!-- Single question display --></div>
    <input type="submit" value="▶">
</form>
```

**API:**
- `GET /survey/question/{token}` → Returns single `ResponseQuestion`
- `POST /survey/answer/{token}` → Accepts single answer

---

## Building Blocks Present

### 1. Question Ranking Endpoint

**Endpoint:** `GET /survey/rank/{token}`

**File:** `SurveyController.java:359-403`

```java
@GetMapping("/rank/{token}")
public ResponseEntity<List<ResponseQuestion>> rankQuestions(@PathVariable String token) {
    final List<Question> questions = manager.rankQuestions(data);
    final List<ResponseQuestion> responses = questions.stream()
        .map(Convert::toResponse)
        .collect(Collectors.toList());
    return new ResponseEntity<>(responses, HttpStatus.OK);
}
```

**Returns:** All available questions sorted by information gain (descending).

**Usage:**
```bash
curl http://localhost:8080/survey/rank/{token}

# Response: Array of questions, ordered by score
[
  {"id": 48, "score": 0.78, ...},
  {"id": 42, "score": 0.65, ...},
  {"id": 55, "score": 0.42, ...}
]
```

### 2. Multiple Answer Support

**File:** `SurveyController.java:210-302`

```java
@PostMapping(value = "/answer/{token}", consumes = APPLICATION_FORM_URLENCODED)
public ResponseEntity<SurveyData> checkAnswer(
    @PathVariable String token,
    @RequestParam("question") Long questionId,
    @RequestParam(value = "answers", required = false) Long[] answersId  // Array support
)
```

**Example:**
```http
POST /survey/answer/{token}
Content-Type: application/x-www-form-urlencoded

question=42&answers=105&question=43&answers=110
```

**Current Usage:** Only for multiple-choice questions (checkboxes). Not for batching separate questions.

---

## Implementation Path for Batching

### Option 1: Client-Side Batching

**Flow:**

1. Client calls `GET /survey/rank/{token}`
2. Client selects top N questions (e.g., N=3-5)
3. Client displays all N questions simultaneously
4. Client submits answers sequentially:
   ```javascript
   for (const answer of answers) {
     await fetch(`/survey/answer/${token}`, {
       method: 'POST',
       body: JSON.stringify({question: answer.questionId, answer: answer.answerId})
     });
   }
   ```

**Pros:**
- ✅ No backend changes needed
- ✅ Works with existing API

**Cons:**
- ❌ N sequential HTTP requests
- ❌ State updates after each answer (not truly parallel)
- ❌ Information gain recalculated after each answer (questions 2-N may become suboptimal)

---

### Option 2: Batch Submission Endpoint (Recommended)

**New Endpoint:** `POST /survey/answers/{token}` (plural)

**Request Format:**
```json
POST /survey/answers/{token}
Content-Type: application/json

{
  "answers": [
    {"question": 42, "answer": 105},
    {"question": 43, "answer": 110},
    {"question": 44, "answer": 115}
  ]
}
```

**Implementation:**

```java
@PostMapping("/answers/{token}")
public ResponseEntity<Void> checkAnswers(
    @PathVariable String token,
    @RequestBody RequestAnswerBatch request
) {
    Session session = sessions.getSession(token);
    SurveyData data = new SurveyData().setFromSession(session);

    // Process all answers
    for (RequestAnswer answerReq : request.answers) {
        QuestionAnswer qa = questionAnswers.findById(answerReq.answer);
        Answer answer = new Answer()
            .setSession(session)
            .setQuestionAnswer(qa);

        manager.checkAnswer(data, answer);
        answers.save(answer);
    }

    // Update session and save state once
    sessions.setLastAnswerTime(session);
    State state = manager.getState(data).setSession(session);
    statuses.save(state);

    return ResponseEntity.ok().build();
}
```

**Pros:**
- ✅ Single HTTP request
- ✅ Atomic state update
- ✅ Better performance

**Cons:**
- ❌ Requires backend modification
- ❌ All answers processed before recalculating (questions may not be independent)

---

### Option 3: Hybrid Approach (Optimal)

**Flow:**

1. **Selection Phase:** Backend selects batch of N questions with maximum joint information gain
2. **Display Phase:** Client shows all N questions
3. **Submission Phase:** Client submits all answers in one request
4. **Update Phase:** Backend processes answers and recalculates state

**Key Difference:** Use **joint information gain** instead of marginal.

**Algorithm:**

```java
public List<Question> selectQuestionBatch(int batchSize) {
    List<Question> batch = new ArrayList<>();
    TIntIntMap tempObservations = new TIntIntHashMap(observations);

    for (int i = 0; i < batchSize; i++) {
        Question best = null;
        double maxIG = -Double.MAX_VALUE;

        for (Question q : availableQuestions) {
            // Calculate info gain assuming previous questions in batch are answered
            double ig = calculateInfoGainWithTemp(q, tempObservations);

            if (ig > maxIG) {
                maxIG = ig;
                best = q;
            }
        }

        if (best == null) break;

        batch.add(best);
        availableQuestions.remove(best);

        // Simulate "average" answer for this question
        tempObservations.put(best.getVariable(), simulateAnswer(best));
    }

    return batch;
}

private int simulateAnswer(Question q) {
    // Use mode (most likely answer) or sample from distribution
    BayesianFactor PQ = inference.query(model, observations, q.getVariable());
    return argmax(PQ.getData());
}
```

**Complexity:** O(batchSize × questions × states × inference_time)

---

## Validation Strategies

### Per-Question Validation (Current)

```java
// Validate each answer individually
for (RequestAnswer answerReq : request.answers) {
    if (answerReq.question == null || answerReq.answer == null) {
        return ResponseEntity.badRequest().build();
    }

    QuestionAnswer qa = questionAnswers.findById(answerReq.answer);
    if (qa == null || !qa.getQuestion().getId().equals(answerReq.question)) {
        return ResponseEntity.badRequest().build();
    }
}
```

### Batch Validation

```java
// Validate all answers together
Set<Long> questionIds = request.answers.stream()
    .map(a -> a.question)
    .collect(Collectors.toSet());

// Check for duplicates
if (questionIds.size() != request.answers.size()) {
    return ResponseEntity.badRequest().body("Duplicate questions in batch");
}

// Check all questions are from current session
List<Question> questions = questionRepository.findAllById(questionIds);
if (questions.size() != questionIds.size()) {
    return ResponseEntity.badRequest().body("Invalid question IDs");
}
```

---

## Navigation Patterns

### Linear (Current)

```
Q1 → Submit → Q2 → Submit → Q3 → Submit → Results
```

**Pros:** Simple, clear progression
**Cons:** Slower, more HTTP requests

### Paginated Batch

```
Page 1: Q1, Q2, Q3 → Submit All → Page 2: Q4, Q5, Q6 → Submit All → Results
```

**Pros:** Faster, fewer requests
**Cons:** Cannot go back (without complexity)

### Free Navigation (Not Implemented)

```
Page 1: Q1, Q2, Q3
  ↓
[Previous] [Next]
  ↓
Page 2: Q4, Q5, Q6
  ↓
[Previous] [Submit All]
```

**Requires:**
- Session state for "current page"
- Ability to revisit previous questions
- Deferred answer submission

**Complexity:** High (need to track partial answers)

---

## Partial Save (Not Implemented)

### Problem

If user closes browser mid-batch, progress is lost.

### Solution: Auto-save Draft Answers

```javascript
// Client-side
function saveDraft() {
  const answers = collectAnswers();
  localStorage.setItem('draft_' + token, JSON.stringify(answers));
}

// Debounced auto-save every 5 seconds
setInterval(saveDraft, 5000);

// Restore on page load
function restoreDraft() {
  const draft = localStorage.getItem('draft_' + token);
  if (draft) {
    populateForm(JSON.parse(draft));
  }
}
```

**Server-side alternative:**

```java
@PostMapping("/draft/{token}")
public ResponseEntity<Void> saveDraft(
    @PathVariable String token,
    @RequestBody DraftAnswers draft
) {
    // Save to database without updating observations
    draftRepository.save(new Draft()
        .setSession(session)
        .setAnswers(draft.answers)
        .setTimestamp(LocalDateTime.now())
    );
    return ResponseEntity.ok().build();
}
```

---

## Recommendations for Your DSPy Project

### For 3-5 Questions Per Page

**Approach:** Hybrid with batch selection

```python
# Backend (DSPy)
def select_question_batch(session_id: str, batch_size: int = 5):
    """Select optimal batch of questions"""
    conversation = get_conversation(session_id)
    available_questions = get_available_questions(session_id)

    selected = []
    for i in range(batch_size):
        # Use DSPy to select best question given current conversation + selected
        prompt = f"""
        Conversation so far: {conversation}
        Questions already in this batch: {selected}
        Available questions: {available_questions}

        Select the most informative question to add to this batch.
        """
        question = llm(prompt)
        selected.append(question)
        available_questions.remove(question)

    return selected

# Frontend
async function displayBatch() {
  const batch = await fetch(`/api/questions/batch/${token}?size=5`);
  const questions = await batch.json();

  // Display all questions
  questions.forEach(q => renderQuestion(q));
}

async function submitBatch() {
  const answers = collectAllAnswers();

  await fetch(`/api/answers/batch/${token}`, {
    method: 'POST',
    body: JSON.stringify({answers})
  });

  // Load next batch
  displayBatch();
}
```

### Validation Strategy

```python
# Validate batch before processing
def validate_batch(answers: List[Answer]) -> ValidationResult:
    # Check all questions are from active batch
    active_batch = get_active_batch(session_id)
    for answer in answers:
        if answer.question_id not in active_batch:
            return ValidationResult(valid=False, error="Question not in current batch")

    # Check all questions answered
    if len(answers) != len(active_batch):
        return ValidationResult(valid=False, error="Incomplete batch")

    # Check valid answer IDs
    for answer in answers:
        if not is_valid_answer(answer.question_id, answer.answer_id):
            return ValidationResult(valid=False, error="Invalid answer")

    return ValidationResult(valid=True)
```

---

## Summary

| Feature | Current | Needed for Batching |
|---------|---------|---------------------|
| **Question Ranking** | ✅ Implemented | Ready to use |
| **Batch Selection** | ❌ Not implemented | Need joint info gain |
| **Batch Submission** | ⚠️ Partial (multiple choice only) | Need new endpoint |
| **Batch Validation** | ❌ Not implemented | Need to implement |
| **Navigation** | ✅ Linear only | Optional enhancement |
| **Partial Save** | ❌ Not implemented | Optional enhancement |
| **Progress Indicator** | ⚠️ Via state API | Need page tracking |

**Bottom Line:** AdapQuest has the *foundation* for batching (ranking endpoint), but does not implement true multi-question pages. You'll need to build the batch selection and submission logic yourself.

**Recommendation:** Start with Option 1 (client-side batching with sequential submission) for MVP, then upgrade to Option 3 (joint info gain batching) for production.
