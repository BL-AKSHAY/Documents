# EJET Practice AI API Documentation

> **Service:** `EJET-ReviewAI-Wrapper-Services` (Practice AI Module)  
> **Global API Prefix:** `/api/v1`  
> **Swagger UI (non-production):** `GET /api/docs/practice-ai`  
> **Postman Collection:** [EJET-PracticeAi-Services.postman_collection.json](../postman/EJET-PracticeAi-Services.postman_collection.json)

---

## Table of Contents

1. [Global Conventions & Status Lifecycle](#1-global-conventions--status-lifecycle)
2. [Practice Authentication](#2-practice-authentication)
3. [Practice Progress, Tracking & Reattempts](#3-practice-progress-tracking--reattempts)
4. [Practice Quiz Section](#4-practice-quiz-section)
5. [Practice Technical Section](#5-practice-technical-section)
6. [Practice Coding Section (Single & Multi-File)](#6-practice-coding-section-single--multi-file)
7. [Practice Evaluations & Retries](#7-practice-evaluations--retries)
8. [Practice Sources](#8-practice-sources)
9. [AI Assistant (RAG Q&A & History)](#9-ai-assistant-rag-qa--history)
10. [Mentor & Admin Practice Dashboard](#10-mentor--admin-practice-dashboard)
11. [Internal Practice Sync & Attendance Stats](#11-internal-practice-sync--attendance-stats)

> **See also:** Core ReviewAI APIs are documented in [REVIEW_AI_API_DOCUMENTATION.md](./REVIEW_AI_API_DOCUMENTATION.md).

---

## 1. Global Conventions & Status Lifecycle

- **Success Envelope (`TransformInterceptor`):** `{ "success": true, "data": ..., "timestamp": "<ISO8601>" }`
- **Error Envelope (`HttpExceptionFilter`):** `{ "statusCode": 4xx/5xx, "code": "...", "message": "...", "error": { "code": "...", "message": "...", "details": ... } }`
- **Auth Modes:**
  - `JwtAuthGuard`: `Authorization: Bearer <jwt_token>`
  - `RolesGuard`: Role-restricted mentor/admin endpoints
  - `ApiKeyGuard`: `x-api-key: <INTERNAL_API_KEY>`
  - `@Public()`: No JWT required

### Practice Status Lifecycle (`PracticeStatus`)

`NOT_STARTED` → `IN_PROGRESS` → `EVALUATION_PENDING` → `COMPLETED` (or `EVALUATION_FAILED`).  
If `attemptCount < maxAttempts` (or `maxAttempts === -1` for unlimited), calling `POST /practices/:practiceId/reattempt` resets the session back to `IN_PROGRESS`.

---

## 2. Practice Authentication

### 2.1 Learner Login via Google (Practice AI)

Accepts a Google Sign-In credential JWT in `Authorization: Bearer <google_credential>`, proxies login to the Attendance/Learner Service, and if `practiceId` is provided, initializes/resumes practice progress (enforcing device lock on unsubmitted sessions) and returns attempt limits.

- **Endpoint:** `GET /api/v1/practice-user/me`
- **Auth:** Public (requires Google credential Bearer token)

**Headers:** `Authorization: Bearer <google_credential>`, optional `x-device-id`, `user-agent`  
**Query Parameters:** `practiceId` (optional MongoDB ObjectId)

**Sample Request:**
```http
GET /api/v1/practice-user/me?practiceId=66f1234567890abcdef12346 HTTP/1.1
Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...
x-device-id: web-device-01
```

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "learner": {
      "learnerId": 6087,
      "name": "Akshay",
      "email": "akshay.jangra@bridgelabz.com",
      "image": "https://lh3.googleusercontent.com/a/..."
    },
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "practiceId": "66f1234567890abcdef12346",
    "isPracticeSubmitted": false,
    "sessionToken": "d4e5f6a7-1111-2222-3333-444455556666",
    "practiceStatus": "IN_PROGRESS",
    "attemptCount": 0,
    "maxAttempts": 3,
    "canReattempt": true,
    "practiceType": "self"
  },
  "timestamp": "2026-12-02T10:00:00.000Z"
}
```

**Errors:** `400 Bad Request` (invalid `practiceId` format), `401 Unauthorized`, `403 Forbidden` (`DEVICE_LOCKED`), `404 Not Found` (practice not found), `503 Service Unavailable`.

---

## 3. Practice Progress, Tracking & Reattempts

### 3.1 Initialize or Resume Practice Progress

Creates or resumes `PracticeProgress`, binds the device (`DEVICE_LOCKED` `403` if another `x-device-id` attempts to resume an unsubmitted session), and generates per-learner quiz question & option shuffle orders.

- **Endpoint:** `POST /api/v1/practices/:practiceId/progress/init`
- **Auth:** JWT Bearer
- **Headers:** Optional `x-device-id`, `user-agent`

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "id": "66f1234567890abcdef88888",
    "userId": 6087,
    "practiceId": "66f1234567890abcdef12346",
    "status": "IN_PROGRESS",
    "startedAt": "2026-12-02T10:00:00.000Z",
    "timeSpentMs": 0,
    "attemptCount": 0,
    "activeDeviceId": "web-device-01",
    "activeSessionToken": "d4e5f6a7-1111-2222-3333-444455556666",
    "sessionToken": "d4e5f6a7-1111-2222-3333-444455556666",
    "practiceType": "self",
    "createdAt": "2026-12-02T10:00:00.000Z",
    "updatedAt": "2026-12-02T10:00:00.000Z"
  },
  "timestamp": "2026-12-02T10:00:00.000Z"
}
```

---

### 3.2 Get Practice Progress State

Returns the learner's practice progress enriched with `maxAttempts` and `practiceType`.

- **Endpoint:** `GET /api/v1/practices/:practiceId/progress/state`
- **Auth:** JWT Bearer

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "id": "66f1234567890abcdef88888",
    "userId": 6087,
    "practiceId": "66f1234567890abcdef12346",
    "status": "IN_PROGRESS",
    "timeSpentMs": 120000,
    "attemptCount": 0,
    "maxAttempts": 3,
    "practiceType": "self"
  },
  "timestamp": "2026-12-02T10:02:00.000Z"
}
```

---

### 3.3 Update Time Spent

Updates `timeSpentMs` and `lastActiveAt` on the practice session.

- **Endpoint:** `PATCH /api/v1/practices/:practiceId/progress/time`
- **Auth:** JWT Bearer

**Sample Request:**
```json
{
  "timeSpentMs": 180000
}
```

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "id": "66f1234567890abcdef88888",
    "userId": 6087,
    "practiceId": "66f1234567890abcdef12346",
    "timeSpentMs": 180000,
    "lastActiveAt": "2026-12-02T10:03:00.000Z"
  },
  "timestamp": "2026-12-02T10:03:00.000Z"
}
```

---

### 3.4 Submit Full Practice

Finalizes the practice attempt, increments `attemptCount`, generates a `trackingId`, marks `status = EVALUATION_PENDING`, and publishes 3 section grading events (`quiz`, `technical`, `coding`) via RabbitMQ (or evaluates in-process if RabbitMQ is disabled). Idempotent if already submitted.

- **Endpoint:** `POST /api/v1/practices/:practiceId/submit`
- **Auth:** JWT Bearer

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "trackingId": "4f8d2b1c-9999-4a12-8b34-1234567890ab",
    "status": "EVALUATION_PENDING",
    "alreadySubmitted": false,
    "practiceId": "66f1234567890abcdef12346",
    "submittedAt": "2026-12-02T10:20:00.000Z",
    "attemptCount": 1,
    "grading": {
      "quiz": { "status": "queued" },
      "technical": { "status": "queued" },
      "coding": { "status": "queued" }
    }
  },
  "timestamp": "2026-12-02T10:20:00.000Z"
}
```

---

### 3.5 Clear Practice Progress

Deletes grading records and the `PracticeProgress` record for the learner and practice.

- **Endpoint:** `DELETE /api/v1/practices/:practiceId/delete-progress`
- **Auth:** JWT Bearer

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "success": true,
    "message": "Practice progress cleared successfully"
  },
  "timestamp": "2026-12-02T10:22:00.000Z"
}
```

---

### 3.6 Get Submission Status (Public)

Returns submission status, attempt counters (`attemptCount`, `maxAttempts`, `canReattempt`), and per-section grading status.

- **Endpoint:** `GET /api/v1/practices/:practiceId/submission-status`
- **Auth:** Public
- **Query Parameters:** `learnerId` (`number`, required)

**Sample Request:**
```http
GET /api/v1/practices/66f1234567890abcdef12346/submission-status?learnerId=6087 HTTP/1.1
```

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "alreadySubmitted": true,
    "practiceId": "66f1234567890abcdef12346",
    "practiceType": "self",
    "submittedAt": "2026-12-02T10:20:00.000Z",
    "attemptCount": 1,
    "maxAttempts": 3,
    "canReattempt": true,
    "quizSubmittedAt": "2026-12-02T10:20:00.000Z",
    "technicalSubmittedAt": "2026-12-02T10:20:00.000Z",
    "codingSubmittedAt": "2026-12-02T10:20:00.000Z",
    "grading": {
      "quiz": { "status": "ready", "completedAt": "2026-12-02T10:20:02.000Z" },
      "technical": { "status": "ready", "completedAt": "2026-12-02T10:20:10.000Z" },
      "coding": { "status": "ready", "completedAt": "2026-12-02T10:20:15.000Z" }
    }
  },
  "timestamp": "2026-12-02T10:20:20.000Z"
}
```

---

### 3.7 Reopen Practice for Reattempt

Reopens a previously submitted practice if `attemptCount < maxAttempts` (or `maxAttempts === -1`). Clears grading records and resets submission timestamps while keeping saved answers.

- **Endpoint:** `POST /api/v1/practices/:practiceId/reattempt`
- **Auth:** JWT Bearer

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "practiceId": "66f1234567890abcdef12346",
    "attemptsUsed": 1,
    "maxAttempts": 3,
    "status": "IN_PROGRESS"
  },
  "timestamp": "2026-12-02T10:25:00.000Z"
}
```

**Errors:** `400 Bad Request` (not yet submitted), `409 Conflict` (attempt limit reached).

---

### 3.8 Poll Evaluation Status & Results by Tracking ID (Public)

Polls real-time evaluation progress using the `trackingId` returned by `POST /submit`. Once `status === "COMPLETED"`, `results` contains `quiz`, `technical`, and `coding` evaluation payloads.

- **Endpoints (aliases):**
  - `GET /api/v1/practices/:practiceId/status/:trackingId`
  - `GET /api/v1/practices/status/:trackingId`
- **Auth:** Public

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "trackingId": "4f8d2b1c-9999-4a12-8b34-1234567890ab",
    "status": "COMPLETED",
    "practiceId": "66f1234567890abcdef12346",
    "userId": 6087,
    "submittedAt": "2026-12-02T10:20:00.000Z",
    "quizSubmittedAt": "2026-12-02T10:20:00.000Z",
    "technicalSubmittedAt": "2026-12-02T10:20:00.000Z",
    "codingSubmittedAt": "2026-12-02T10:20:00.000Z",
    "grading": {
      "quiz": { "status": "ready", "completedAt": "2026-12-02T10:20:02.000Z" },
      "technical": { "status": "ready", "completedAt": "2026-12-02T10:20:10.000Z" },
      "coding": { "status": "ready", "completedAt": "2026-12-02T10:20:15.000Z" }
    },
    "results": {
      "quiz": [],
      "technical": [],
      "coding": []
    },
    "error": null
  },
  "timestamp": "2026-12-02T10:20:20.000Z"
}
```

---

### 3.9 Get All Practices Taken by Authenticated User

Returns all `PracticeProgress` records for the logged-in learner enriched with `practiceName`.

- **Endpoint:** `GET /api/v1/user-practices`
- **Auth:** JWT Bearer

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": [
    {
      "id": "66f1234567890abcdef88888",
      "userId": 6087,
      "practiceId": "66f1234567890abcdef12346",
      "practiceName": "Java-Practice-01",
      "status": "COMPLETED",
      "attemptCount": 1,
      "submittedAt": "2026-12-02T10:20:00.000Z"
    }
  ],
  "timestamp": "2026-12-02T10:30:00.000Z"
}
```

---

## 4. Practice Quiz Section

### 4.1 Fetch Quiz Section & Shuffled Questions
- **Endpoint:** `GET /api/v1/practices/:practiceId/quiz`
- **Auth:** JWT Bearer
- **Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "title": "Quiz",
    "totalQuestions": 10,
    "timeLimitMs": null,
    "questions": [
      {
        "id": "6a8462e4526fbfef88207ffd",
        "position": 0,
        "type": "MCQ",
        "question": "Which collection allows duplicate elements in Java?",
        "options": [
          { "id": "A", "text": "HashSet" },
          { "id": "B", "text": "ArrayList" }
        ],
        "difficulty": "basic"
      }
    ]
  },
  "timestamp": "2026-12-02T10:00:00.000Z"
}
```

### 4.2 Fetch Quiz State
- **Endpoint:** `GET /api/v1/practices/:practiceId/quiz/state`
- **Auth:** JWT Bearer
- **Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "progressId": "66f1234567890abcdef88888",
    "timeSpentMs": 45000,
    "submittedAt": null,
    "autosavedAt": "2026-12-02T10:01:00.000Z",
    "answers": { "6a8462e4526fbfef88207ffd": ["B"] },
    "reviewList": []
  },
  "timestamp": "2026-12-02T10:01:05.000Z"
}
```

### 4.3 Autosave Quiz Answer
- **Endpoint:** `PATCH /api/v1/practices/:practiceId/quiz/answers`
- **Auth:** JWT Bearer
- **Sample Request:** `{ "questionId": "6a8462e4526fbfef88207ffd", "answer": ["B"] }`
- **Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "questionId": "6a8462e4526fbfef88207ffd",
    "answer": ["B"],
    "autosavedAt": "2026-12-02T10:01:10.000Z"
  },
  "timestamp": "2026-12-02T10:01:10.000Z"
}
```

### 4.4 Toggle Quiz Review Flag
- **Endpoint:** `PATCH /api/v1/practices/:practiceId/quiz/review`
- **Auth:** JWT Bearer
- **Sample Request:** `{ "questionId": "6a8462e4526fbfef88207ffd", "review": true }`
- **Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": { "questionId": "6a8462e4526fbfef88207ffd", "review": true },
  "timestamp": "2026-12-02T10:01:20.000Z"
}
```

### 4.5 Submit Practice Quiz Section
- **Endpoint:** `POST /api/v1/practices/:practiceId/quiz/submit`
- **Auth:** JWT Bearer
- **Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": { "submittedAt": "2026-12-02T10:05:00.000Z" },
  "timestamp": "2026-12-02T10:05:00.000Z"
}
```

---

## 5. Practice Technical Section

### 5.1 Fetch Technical Section & Questions
Returns technical questions along with any previously saved `answerText` per question.
- **Endpoint:** `GET /api/v1/practices/:practiceId/technical`
- **Auth:** JWT Bearer
- **Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "title": "Technical Concepts",
    "questions": [
      {
        "id": "6a8462e4526fbfef88208001",
        "position": 0,
        "difficulty": "basic",
        "conceptQuestion": "What is Encapsulation?",
        "answerText": ""
      }
    ]
  },
  "timestamp": "2026-12-02T10:05:00.000Z"
}
```

### 5.2 Fetch Technical State
- **Endpoint:** `GET /api/v1/practices/:practiceId/technical/state`
- **Auth:** JWT Bearer
- **Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "progressId": "66f1234567890abcdef88888",
    "submittedAt": null,
    "answers": {
      "6a8462e4526fbfef88208001": {
        "answerText": "Encapsulation bundles data and methods together.",
        "savedAt": "2026-12-02T10:06:00.000Z"
      }
    }
  },
  "timestamp": "2026-12-02T10:06:05.000Z"
}
```

### 5.3 Save Technical Text Answer
- **Endpoint:** `PUT /api/v1/practices/:practiceId/technical/questions/:questionId/answer`
- **Auth:** JWT Bearer
- **Sample Request:**
```json
{
  "answerText": "Encapsulation is the bundling of data with the methods that operate on that data."
}
```
- **Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "questionId": "6a8462e4526fbfef88208001",
    "answerText": "Encapsulation is the bundling of data with the methods that operate on that data.",
    "savedAt": "2026-12-02T10:06:30.000Z"
  },
  "timestamp": "2026-12-02T10:06:30.000Z"
}
```

### 5.4 Submit Technical Section
- **Endpoint:** `POST /api/v1/practices/:practiceId/technical/submit`
- **Auth:** JWT Bearer
- **Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": { "submittedAt": "2026-12-02T10:08:00.000Z" },
  "timestamp": "2026-12-02T10:08:00.000Z"
}
```

---

## 6. Practice Coding Section (Single & Multi-File)

### 6.1 List Supported Languages (Judge0 CE)
Returns Judge0 CE languages (cached 1 hour). Pass `id` as `languageId` when saving or running code.
- **Endpoint:** `GET /api/v1/practices/:practiceId/coding/languages`
- **Auth:** JWT Bearer
- **Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": [
    { "id": 62, "name": "Java (OpenJDK 13.0.1)" },
    { "id": 71, "name": "Python (3.8.1)" },
    { "id": 63, "name": "JavaScript (Node.js 12.14.0)" }
  ],
  "timestamp": "2026-12-02T10:08:00.000Z"
}
```

### 6.2 Fetch Coding Section & Questions
- **Endpoint:** `GET /api/v1/practices/:practiceId/coding`
- **Auth:** JWT Bearer
- **Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "title": "Coding Challenges",
    "questions": [
      {
        "id": "6a8462e4526fbfef88209001",
        "position": 0,
        "difficulty": "basic",
        "title": "Reverse String",
        "codingProblem": "Write a program to reverse an input string.",
        "codingInstructions": "Read one line from stdin.",
        "starterCode": "public class Main {}",
        "topics": ["Strings"]
      }
    ]
  },
  "timestamp": "2026-12-02T10:08:05.000Z"
}
```

### 6.3 Fetch Coding State
- **Endpoint:** `GET /api/v1/practices/:practiceId/coding/state`
- **Auth:** JWT Bearer
- **Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "progressId": "66f1234567890abcdef88888",
    "submittedAt": null,
    "answers": {
      "6a8462e4526fbfef88209001": {
        "code": "public class Main { ... }",
        "files": [{ "path": "Main.java", "content": "public class Main { ... }" }],
        "entryFile": "Main.java",
        "language": "Java",
        "languageId": 62,
        "savedAt": "2026-12-02T10:10:00.000Z",
        "lastRunResult": {
          "stdout": "cba\n",
          "stderr": "",
          "compileError": "",
          "exitCode": "0",
          "durationMs": 55,
          "ranAt": "2026-12-02T10:10:00.000Z"
        }
      }
    }
  },
  "timestamp": "2026-12-02T10:10:05.000Z"
}
```

### 6.4 Save Code Answer (Single or Multi-File)
- **Endpoint:** `PUT /api/v1/practices/:practiceId/coding/questions/:questionId/answer`
- **Auth:** JWT Bearer
- **Request Body (`SaveCodeDto`):** Provide either `files` (+ `entryFile` if multiple files) OR legacy `code`, plus optional `languageId` and `language`.
- **Sample Request:**
```json
{
  "files": [
    { "path": "Main.java", "content": "public class Main { public static void main(String[] a){ Helper.run(); } }" },
    { "path": "Helper.java", "content": "public class Helper { static void run(){ System.out.println(\"OK\"); } }" }
  ],
  "entryFile": "Main.java",
  "languageId": 62,
  "language": "Java"
}
```
- **Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "questionId": "6a8462e4526fbfef88209001",
    "savedAt": "2026-12-02T10:11:00.000Z"
  },
  "timestamp": "2026-12-02T10:11:00.000Z"
}
```

### 6.5 Compile and Run Code
- **Endpoint:** `POST /api/v1/practices/:practiceId/coding/questions/:questionId/run`
- **Auth:** JWT Bearer
- **Request Body (`RunCodeDto`):** Same `files`/`entryFile`/`code`, plus required `languageId` (`number >= 1`) and `language` (`string`), and optional `stdin`.
- **Sample Request:**
```json
{
  "files": [{ "path": "Main.java", "content": "public class Main { public static void main(String[] a){ System.out.println(\"OK\"); } }" }],
  "entryFile": "Main.java",
  "languageId": 62,
  "language": "Java",
  "stdin": ""
}
```
- **Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "stdout": "OK\n",
    "stderr": "",
    "compileError": "",
    "exitCode": "0",
    "durationMs": 48,
    "ranAt": "2026-12-02T10:12:00.000Z"
  },
  "timestamp": "2026-12-02T10:12:01.000Z"
}
```

### 6.6 Submit Coding Section
- **Endpoint:** `POST /api/v1/practices/:practiceId/coding/submit`
- **Auth:** JWT Bearer
- **Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": { "submittedAt": "2026-12-02T10:15:00.000Z" },
  "timestamp": "2026-12-02T10:15:00.000Z"
}
```

---

## 7. Practice Evaluations & Retries

### 7.1 Get Evaluations by Section
- **Endpoint:** `GET /api/v1/practices/:practiceId/evaluations/:section` (`quiz` | `coding` | `technical`)
- **Auth:** JWT Bearer
- **Sample Response (`200 OK` for `technical`):**
```json
{
  "success": true,
  "data": [
    {
      "id": "6a8462e4526fbfef8820a001",
      "evaluationId": "eval-prac-tech-1",
      "practiceProgressId": "66f1234567890abcdef88888",
      "evaluationType": "concept_text",
      "evaluations": [
        {
          "question_id": "6a8462e4526fbfef88208001",
          "question_text": "What is Encapsulation?",
          "transcription": "Encapsulation bundles data and methods together.",
          "feedback_text": "Accurate explanation.",
          "correctness_score": 8.5,
          "improvement_suggestions": ["Mention access modifiers"]
        }
      ],
      "conceptPerfSummary": { "summaryScores": 8.5, "summaryGrade": "A" }
    }
  ],
  "timestamp": "2026-12-02T10:25:00.000Z"
}
```

### 7.2 Retry All Practice Evaluations (Admin)
- **Endpoint:** `POST /api/v1/practices/:practiceId/evaluations/retry`
- **Auth:** JWT Bearer (`super_admin`, `coe_admin`)
- **Sample Request:** `{ "progressId": "66f1234567890abcdef88888" }`
- **Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": { "success": true, "message": "Retry triggered for evaluations" },
  "timestamp": "2026-12-02T10:26:00.000Z"
}
```

### 7.3 Retry Section Evaluation (Admin)
- **Endpoint:** `POST /api/v1/practices/:practiceId/evaluations/retry-section`
- **Auth:** JWT Bearer (`super_admin`, `coe_admin`)
- **Sample Request:** `{ "progressId": "66f1234567890abcdef88888", "section": "coding" }`
- **Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": { "success": true, "message": "Retry triggered for coding section" },
  "timestamp": "2026-12-02T10:27:00.000Z"
}
```

---

## 8. Practice Sources

### 8.1 Get All Learning Sources for Practice
- **Endpoint:** `GET /api/v1/practices/:practiceId/sources`
- **Auth:** JWT Bearer
- **Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": [
    {
      "id": "6a8462e4526fbfef8820b001",
      "name": "Java OOP Guide.pdf",
      "type": "pdf",
      "url": "https://cdn.example.com/java-oop.pdf",
      "content": null,
      "summary": "Covers classes, objects, inheritance, polymorphism, and encapsulation.",
      "createdAt": "2026-12-01T09:00:00.000Z"
    }
  ],
  "timestamp": "2026-12-02T10:00:00.000Z"
}
```

---

## 9. AI Assistant (RAG Q&A & History)

### 9.1 Ask a Question to the AI Assistant
Maps `:practiceId` to `knowledge_base_id` internally and forwards the query to the RAG AI engine.

- **Endpoint:** `POST /api/v1/practices/:practiceId/ai-assistant/ask`
- **Auth:** JWT Bearer

**Sample Request:**
```json
{
  "question": "What is Encapsulation",
  "conversation_id": "",
  "user_id": "user-1",
  "client_id": "conversation-cl-1",
  "metadata": { "additionalProp1": {} }
}
```

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "status": {
      "success": true,
      "message": "Answer Retrieved for user-1",
      "error_message": null
    },
    "data": {
      "user_id": "user-1",
      "knowledge_base_id": "66f1234567890abcdef12346",
      "conversation_id": "CONV_ID_6ED23EAF373B4721A34D39BC3E2D6080",
      "answer": "Encapsulation isolates an object's internal state from direct external modification.",
      "sources": [
        "CHU_ID_37EB0AD84BD1478896F85BAF48DA1B56",
        "CHU_ID_6D740514AC794539803AEE5A4453CA2F"
      ],
      "metadata": {}
    }
  },
  "timestamp": "2026-12-02T10:15:00.000Z"
}
```

---

### 9.2 Get AI Assistant Conversation History
- **Endpoint:** `GET /api/v1/practices/:practiceId/ai-assistant/conversations/:conversationId`
- **Auth:** JWT Bearer

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "status": {
      "success": true,
      "message": "Conversation history retrieved successfully",
      "error_message": null
    },
    "data": {
      "knowledge_base_id": "66f1234567890abcdef12346",
      "conversation_id": "CONV_ID_6ED23EAF373B4721A34D39BC3E2D6080",
      "user_id": "user-1",
      "messages": [
        {
          "role": "user",
          "content": "What is Encapsulation?",
          "created_at": "2026-12-02T10:15:00.000Z"
        },
        {
          "role": "assistant",
          "content": "Encapsulation isolates an object's internal state from direct external modification.",
          "created_at": "2026-12-02T10:15:02.000Z"
        }
      ]
    }
  },
  "timestamp": "2026-12-02T10:16:00.000Z"
}
```

---

## 10. Mentor & Admin Practice Dashboard

> All endpoints require `JwtAuthGuard` + `RolesGuard` with roles: `mentor`, `super_admin`, `coe_admin`, `coe_report_admin`, `coe_report_viewer`.

### 10.1 Practice Dashboard (Summary & Paginated List)
- **Endpoint:** `GET /api/v1/mentor-practice/learner-practices`
- **Query Parameters:** `coe_id`, `lab_id`, `learnerId`, `learner_name`, `practiceName`, `status`, `sort` (`latest` | `oldest`), `page`, `limit`, `from_date`, `to_date`, `lab_type`, `semester`.
- **Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "summary": {
      "totalLearners": 40,
      "totalPractices": 80,
      "totalCompletedPractices": 60,
      "totalInProgress": 15,
      "totalEvaluationPending": 3,
      "totalEvaluationFailed": 0,
      "totalNotStarted": 2
    },
    "practices": [
      {
        "practiceProgressId": "66f1234567890abcdef88888",
        "learnerId": 6087,
        "learnerName": "Akshay",
        "email": "akshay@example.com",
        "institutionEmail": "akshay@college.edu",
        "learnerCode": "BL-6087",
        "rollNo": "ROLL001",
        "coeName": "COE Mumbai",
        "labName": "Lab A",
        "practiceId": "66f1234567890abcdef12346",
        "practiceTitle": "Java OOP Practice",
        "practiceName": "Java-Practice-01",
        "practiceLevel": "Intermediate",
        "submissionDate": "2026-12-02T10:20:00.000Z",
        "status": "COMPLETED",
        "gradingStatus": { "quiz": "ready", "technical": "ready", "coding": "ready" }
      }
    ],
    "pagination": { "page": 1, "limit": 10, "totalItems": 80, "totalPages": 8 }
  },
  "timestamp": "2026-12-02T11:00:00.000Z"
}
```

### 10.2 Get Unique Practice Names
- **Endpoint:** `GET /api/v1/mentor-practice/practice-names`
- **Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": { "practiceNames": ["Java-Practice-01", "Spring-Practice-02"] },
  "timestamp": "2026-12-02T11:00:00.000Z"
}
```

### 10.3 Get All Practices for a Specific Learner
- **Endpoint:** `GET /api/v1/mentor-practice/learners/:learnerId/practices`
- **Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "learner": {
      "learnerId": 6087,
      "name": "Akshay",
      "learnerCode": "BL-6087",
      "rollNo": "ROLL001",
      "email": "akshay@example.com",
      "institutionEmail": "akshay@college.edu",
      "coeName": "COE Mumbai",
      "labName": "Lab A"
    },
    "stats": {
      "totalPractices": 4,
      "completedPractices": 3,
      "inProgress": 1,
      "evaluationPending": 0,
      "evaluationFailed": 0,
      "notStarted": 0
    },
    "practices": [],
    "pagination": { "page": 1, "limit": 10, "totalItems": 4, "totalPages": 1 }
  },
  "timestamp": "2026-12-02T11:05:00.000Z"
}
```

### 10.4 Get Detailed Practice View
- **Endpoint:** `GET /api/v1/mentor-practice/learners/:learnerId/practices/:practiceProgressId`
- **Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "learner": { "learnerId": 6087, "name": "Akshay" },
    "practice": {
      "practiceId": "66f1234567890abcdef12346",
      "title": "Java OOP Practice",
      "practiceName": "Java-Practice-01",
      "level": "Intermediate",
      "description": "Practice OOP concepts"
    },
    "progress": {
      "practiceProgressId": "66f1234567890abcdef88888",
      "startedAt": "2026-12-02T10:00:00.000Z",
      "submittedAt": "2026-12-02T10:20:00.000Z",
      "status": "COMPLETED",
      "timeSpentMs": 1200000,
      "gradingStatus": {
        "quiz": { "status": "ready" },
        "technical": { "status": "ready" },
        "coding": { "status": "ready" }
      }
    },
    "evaluations": {
      "quiz": { "evaluationId": "...", "quizDetails": [], "quizSummary": {}, "quizAiEvaluation": {} },
      "technical": { "conceptPerfSummary": {}, "evaluations": [] },
      "coding": { "codingPerfSummary": {}, "evaluations": [] }
    }
  },
  "timestamp": "2026-12-02T11:10:00.000Z"
}
```

---

## 11. Internal Practice Sync & Attendance Stats

> All internal endpoints require `x-api-key: <INTERNAL_API_KEY>`.

### 11.1 Sync Practice from Content AI
- **Endpoint:** `POST /api/v1/internal/practices/sync`
- **Sample Request:**
```json
{
  "id": "66f1234567890abcdef12346",
  "title": "Java OOP Practice",
  "practiceName": "Java-Practice-01",
  "level": "Intermediate",
  "description": "Practice OOP concepts",
  "languages": "Java",
  "maxAttempts": 3,
  "practiceType": "self",
  "quizQuestions": [],
  "codingQuestions": [],
  "technicalQuestions": [],
  "sources": []
}
```
- **Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": { "success": true, "practiceId": "66f1234567890abcdef12346" },
  "timestamp": "2026-12-02T09:00:00.000Z"
}
```

### 11.2 Update Practice Metadata
- **Endpoint:** `PATCH /api/v1/internal/practices/:practiceId`
- **Sample Request:** `{ "maxAttempts": 5, "practiceType": "lab" }`
- **Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "success": true,
    "message": "Practice updated successfully",
    "data": { "id": "66f1234567890abcdef12346", "maxAttempts": 5, "practiceType": "lab" }
  },
  "timestamp": "2026-12-02T09:05:00.000Z"
}
```

### 11.3 Cascading Delete Practice
- **Endpoint:** `DELETE /api/v1/internal/practices/:practiceId`
- **Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": { "success": true, "practiceId": "66f1234567890abcdef12346" },
  "timestamp": "2026-12-02T09:10:00.000Z"
}
```
*(Returns `409 Conflict` if learners have already started this practice.)*

### 11.4 Distinct Conducted Practice Sessions Count
Used by the Attendance Service dashboard to get the number of distinct practices started by learners in a COE/semester/lab-type scope.
- **Endpoint:** `GET /api/v1/internal/mentor-practice/practice-sessions-count`
- **Query Parameters:** `coe_id` (`number`), `semester` (`number >= 1`), `lab_type` (`string`)
- **Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": { "practiceSessionsCount": 3 },
  "timestamp": "2026-12-02T09:15:00.000Z"
}
```
