# EJET ReviewAI API Documentation

> **Service:** `EJET-ReviewAI-Wrapper-Services`  
> **Global API Prefix:** `/api/v1`  
> **Swagger UI (non-production):** `GET /api/docs`  
> **Postman Collection:** [EJET-ReviewAi-Services.postman_collection.json](../postman/EJET-ReviewAi-Services.postman_collection.json)

---

## Table of Contents

1. [Global Conventions](#1-global-conventions)
   - [Base URLs](#base-urls)
   - [Authentication & Authorization](#authentication--authorization)
   - [Single-Tab / Active Session Concurrency](#single-tab--active-session-concurrency)
   - [Rate Limiting](#rate-limiting)
   - [Standard Success Response Envelope](#standard-success-response-envelope)
   - [Standard Error Response Envelope](#standard-error-response-envelope)
   - [Review Status Lifecycle](#review-status-lifecycle)
2. [Health & Metadata](#2-health--metadata)
3. [Authentication & Learner Profile](#3-authentication--learner-profile)
4. [Exam Configuration](#4-exam-configuration)
5. [Review Progress, Session & Submission](#5-review-progress-session--submission)
6. [Quiz Section](#6-quiz-section)
7. [Coding Section](#7-coding-section)
8. [Technical Section (Audio & Text)](#8-technical-section-audio--text)
9. [Evaluations & Admin Retries](#9-evaluations--admin-retries)
10. [TLC Scores (Upload & Public)](#10-tlc-scores-upload--public)
11. [Mentor & Admin Dashboard, Verification, Emails & Reports](#11-mentor--admin-dashboard-verification-emails--reports)
12. [Review Progress Admin Operations](#12-review-progress-admin-operations)
13. [Internal Content-AI Sync & Activity APIs](#13-internal-content-ai-sync--activity-apis)
14. [Utility & Dev-Only Endpoints](#14-utility--dev-only-endpoints)

> **Note:** Practice AI endpoints hosted in this same service are documented separately in [PRACTICE_AI_API_DOCUMENTATION.md](./PRACTICE_AI_API_DOCUMENTATION.md).

---

## 1. Global Conventions

### Base URLs

| Environment | Base URL |
|---|---|
| Local Development | `http://localhost:4000/api/v1` |
| DEV | `https://ejet-reviewai-wrapper-services-dev-187791816934.asia-south1.run.app/api/v1` |
| QA | `https://ejet-reviewai-wrapper-services-qa-187791816934.asia-south1.run.app/api/v1` |
| STG | `https://ejet-reviewai-wrapper-services-stg-187791816934.asia-south1.run.app/api/v1` |

*(Default port is `4000`, configurable via `PORT`; global prefix defaults to `api/v1`, configurable via `API_PREFIX`.)*

### Authentication & Authorization

Every endpoint uses one of the following security modes:

| Mode | Header Required | Description |
|---|---|---|
| **Public** (`@Public()`) | None *(except `/user/me` which takes Google credential Bearer token)* | Accessible without a ReviewAI JWT. |
| **JWT Bearer** (`JwtAuthGuard`) | `Authorization: Bearer <jwt_token>` | Default for all endpoints unless marked `@Public()`. JWT payload must include `id` / `userId` / `sub`, `email`, and `role`. |
| **Role-Based** (`RolesGuard` / `MentorAuthGuard`) | `Authorization: Bearer <jwt_token>` | Requires specific role(s) such as `mentor`, `super_admin`, `coe_admin`, `coe_report_admin`, `coe_report_viewer`. |
| **Internal API Key** (`ApiKeyGuard`) | `x-api-key: <INTERNAL_API_KEY>` | Used for service-to-service calls from Content AI or internal tooling. |

### Single-Tab / Active Session Concurrency

For authenticated **learners** (`role === 'learner'`), `ActiveSessionGuard` enforces single-tab / single-device session exclusivity on `/reviews/:reviewId/*` routes (excluding `/progress/init` and `/progress/logout`):

- When `POST /reviews/:reviewId/progress/init` (or `GET /user/me`) runs, a `sessionToken` (UUID) is issued and a **30-second heartbeat lease** is started.
- Clients should send `x-session-token: <sessionToken>` (or `x-exam-session-token`) on review requests and call `POST /reviews/:reviewId/progress/heartbeat` periodically.
- If a learner opens the review in another tab/device while the heartbeat is fresh (< 30s) without matching `x-session-token`, `progress/init` returns `409 Conflict` (`ACTIVE_SESSION`).
- If a stale tab calls any `/reviews/:reviewId/*` endpoint with an outdated `x-session-token` or after session release/expiry, `ActiveSessionGuard` rejects the request with `403 Forbidden` (`SESSION_TERMINATED`).
- Non-learner roles (`mentor`, `super_admin`, etc.) bypass `ActiveSessionGuard`.

### Rate Limiting

Enforced globally via `UserThrottlerGuard`:
- **Authenticated users:** `100` requests per `60` seconds (tracked per `user-<userId>`).
- **Public / unauthenticated routes:** `5000` requests per `60` seconds (tracked per client IP).
- Exceeding the limit returns `429 Too Many Requests`.

### Standard Success Response Envelope

All normal controller responses are wrapped by `TransformInterceptor`:

```json
{
  "success": true,
  "data": {},
  "timestamp": "2026-12-02T10:00:00.000Z"
}
```

> **Exceptions:** `204 No Content` endpoints (`DELETE` recording / text answer) return no response body.

### Standard Error Response Envelope

All errors are formatted by `HttpExceptionFilter`:

```json
{
  "statusCode": 400,
  "code": "validation_failed",
  "message": "Validation failed",
  "error": {
    "code": "validation_failed",
    "message": "Validation failed",
    "details": [
      {
        "field": "questionId",
        "message": "questionId must be a string"
      }
    ]
  }
}
```

Common error `code` values: `validation_failed` (400), `unauthorized` (401), `forbidden` (403), `SESSION_TERMINATED` (403), `not_found` (404), `conflict` (409), `ACTIVE_SESSION` (409), `internal_error` (500).

### Review Status Lifecycle

`ReviewProgress.status` values (`ReviewStatus` enum):

1. `REVIEW_PENDING` — Learner has started/resumed the review, not yet submitted.
2. `EVALUATION_PENDING` — Full review submitted; AI / local evaluations are queued or running.
3. `EVALUATION_FAILED` — One or more sections failed grading.
4. `LC_PENDING` — All section evaluations finished; waiting for mentor to upload Learnability & Communicability (LC) CSV scores.
5. `VERIFICATION_PENDING` — LC scores uploaded; waiting for mentor verification.
6. `COMPLETED` — Verified by mentor (`POST /mentor/reviews/verify`).
7. `EMAIL_QUEUED` — Queued via RabbitMQ for feedback email dispatch (`POST /mentor/reviews/bulk-email` or `publish-tlc`).
8. `EMAIL_SENDING` — Email worker is actively sending the email.
9. `EMAIL_FAILED` — Email delivery failed; eligible for `POST /mentor/reviews/retry-email`.
10. `TLC_PUBLISHED` — Email delivered and TLC scores published to learner dashboard.

---

## 2. Health & Metadata

### 2.1 Health Check

- **Endpoint:** `GET /api/v1`
- **Auth:** Public

**Sample Request:**
```http
GET /api/v1 HTTP/1.1
```

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": "Hello World!",
  "timestamp": "2026-12-02T10:00:00.000Z"
}
```

---

### 2.2 Get Application Version

- **Endpoint:** `GET /api/v1/app-version`
- **Auth:** Public

**Sample Request:**
```http
GET /api/v1/app-version HTTP/1.1
```

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "version": "2.0.9"
  },
  "timestamp": "2026-12-02T10:00:00.000Z"
}
```

---

## 3. Authentication & Learner Profile

### 3.1 Learner Login via Google

Accepts a raw Google Sign-In credential JWT in `Authorization: Bearer <google_credential>`, decodes it to extract `email`, proxies login to the Attendance/Learner Service, upserts the learner profile locally, initializes or resumes the active review session, and returns the application JWT, review timing metadata, and `sessionToken`.

- **Endpoint:** `GET /api/v1/user/me`
- **Auth:** Public (requires Google Sign-In credential in `Authorization` header)

**Headers:**
| Header | Required | Description |
|---|---|---|
| `Authorization` | Yes | `Bearer <google_credential_jwt>` |
| `x-device-id` | No | Client device identifier |
| `user-agent` | No | Client user-agent string |
| `x-session-token` | No | Existing session token when refreshing the same tab |

**Query Parameters:**
| Parameter | Type | Required | Description |
|---|---|---|---|
| `reviewId` | `string` | No | Review ID to initialize/resume. If omitted, looks up the learner's latest progress. |

**Sample Request:**
```http
GET /api/v1/user/me?reviewId=66f1234567890abcdef12345 HTTP/1.1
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
    "reviewId": "66f1234567890abcdef12345",
    "startDateTime": "2026-12-02T09:00:00.000Z",
    "endDateTime": "2026-12-02T12:00:00.000Z",
    "totalTimeLimitMs": 3600000,
    "serverTime": "2026-12-02T10:00:00.000Z",
    "answerType": "text",
    "markAttendance": 0,
    "isFinalReviewSubmitted": false,
    "sessionToken": "8c8b6f3a-5d2c-4f2b-9d9b-111122223333"
  },
  "timestamp": "2026-12-02T10:00:00.000Z"
}
```

**Errors:** `401 Unauthorized` (missing/invalid token or no active review), `403 Forbidden` (attendance required when `markAttendance=1`), `404 Not Found` (review not found), `409 Conflict` (`ACTIVE_SESSION` on another tab/device).

---

### 3.2 Get Student Profile by Learner ID

Fetches a learner's public profile from the Attendance Service (used by feedback/report pages without requiring login).

- **Endpoint:** `GET /api/v1/user/profile`
- **Auth:** Public

**Query Parameters:**
| Parameter | Type | Required | Description |
|---|---|---|---|
| `learnerId` | `number` | Yes | Numeric learner ID |

**Sample Request:**
```http
GET /api/v1/user/profile?learnerId=6087 HTTP/1.1
```

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "success": true,
    "learner": {
      "learnerId": 6087,
      "name": "Akshay",
      "email": "akshay.jangra@bridgelabz.com",
      "image": "https://lh3.googleusercontent.com/a/...",
      "roll_num": "ROLL001",
      "stream": "Computer Science",
      "enrolment_year": 2023,
      "current_semester": 7,
      "institution_email": "akshay.jangra@bridgelabz.com"
    }
  },
  "timestamp": "2026-12-02T10:00:00.000Z"
}
```

**Errors:** `400 Bad Request` (`learnerId` missing or not numeric), `404 Not Found` (learner not found), `500 Internal Server Error` (Attendance Service unavailable).

---

## 4. Exam Configuration

### 4.1 Get Exam Section Config

Returns question counts per enabled section (`null` if that section is not part of the review), timing mode (`WINDOW` vs `TIME_LIMIT`), remaining time in milliseconds, server time, and maximum window-focus violation attempts.

- **Endpoint:** `GET /api/v1/reviews/:reviewId/config`
- **Auth:** JWT Bearer

**Path Parameters:**
| Parameter | Type | Description |
|---|---|---|
| `reviewId` | `string` | Review ID |

**Sample Request:**
```http
GET /api/v1/reviews/66f1234567890abcdef12345/config HTTP/1.1
Authorization: Bearer <jwt_token>
```

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "quizQueCount": 20,
    "technicalQueCount": 10,
    "codingQueCount": 3,
    "mode": "TIME_LIMIT",
    "totalTimeLimit": 60,
    "timeRemainingMs": 2400000,
    "serverTime": "2026-12-02T10:00:00.000Z",
    "maxViolationAttempts": 5
  },
  "timestamp": "2026-12-02T10:00:00.000Z"
}
```

---

## 5. Review Progress, Session & Submission

### 5.1 Get Overall Progress & Resume State

Returns the learner's `ReviewProgress` record for a review. Automatically marks an active session `EXPIRED` if the last heartbeat is older than 30 seconds.

- **Endpoint:** `GET /api/v1/reviews/:reviewId/progress/state`
- **Auth:** JWT Bearer + `ActiveSessionGuard`

**Sample Request:**
```http
GET /api/v1/reviews/66f1234567890abcdef12345/progress/state HTTP/1.1
Authorization: Bearer <jwt_token>
x-session-token: 8c8b6f3a-5d2c-4f2b-9d9b-111122223333
```

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "id": "66f1234567890abcdef99999",
    "userId": 6087,
    "reviewId": "66f1234567890abcdef12345",
    "startedAt": "2026-12-02T09:30:00.000Z",
    "submittedAt": null,
    "quizSubmittedAt": null,
    "technicalSubmittedAt": null,
    "codingSubmittedAt": null,
    "status": "REVIEW_PENDING",
    "timeRemainingMs": 2400000,
    "autoSavedAt": "2026-12-02T09:55:00.000Z",
    "attemptedViolations": 0,
    "activeDeviceId": "web-device-01",
    "activeSessionToken": "8c8b6f3a-5d2c-4f2b-9d9b-111122223333",
    "sessionStatus": "ACTIVE",
    "loginAttemptCount": 1,
    "lastHeartbeatAt": "2026-12-02T09:59:50.000Z",
    "createdAt": "2026-12-02T09:30:00.000Z",
    "updatedAt": "2026-12-02T09:59:50.000Z"
  },
  "timestamp": "2026-12-02T10:00:00.000Z"
}
```

**Errors:** `404 Not Found` (no progress found), `403 Forbidden` (`SESSION_TERMINATED`).

---

### 5.2 Initialize or Resume Review Progress

Creates or resumes the learner's `ReviewProgress`, enforces attendance if `review.markAttendance === 1`, acquires/refreshes the single-tab session lock, and generates per-learner question/option shuffle orders if not yet created.

- **Endpoint:** `POST /api/v1/reviews/:reviewId/progress/init`
- **Auth:** JWT Bearer (excluded from `ActiveSessionGuard` token mismatch check)

**Headers:**
| Header | Required | Description |
|---|---|---|
| `x-device-id` | No | Device identifier |
| `user-agent` | No | Browser user-agent |
| `x-session-token` | No | Current tab's session token (allows seamless refresh when session is active) |

**Sample Request:**
```http
POST /api/v1/reviews/66f1234567890abcdef12345/progress/init HTTP/1.1
Authorization: Bearer <jwt_token>
x-device-id: web-device-01
```

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "id": "66f1234567890abcdef99999",
    "userId": 6087,
    "reviewId": "66f1234567890abcdef12345",
    "startedAt": "2026-12-02T10:00:00.000Z",
    "status": "REVIEW_PENDING",
    "activeDeviceId": "web-device-01",
    "activeSessionToken": "8c8b6f3a-5d2c-4f2b-9d9b-111122223333",
    "sessionToken": "8c8b6f3a-5d2c-4f2b-9d9b-111122223333",
    "sessionStatus": "ACTIVE",
    "loginAttemptCount": 1,
    "lastHeartbeatAt": "2026-12-02T10:00:00.000Z",
    "createdAt": "2026-12-02T10:00:00.000Z",
    "updatedAt": "2026-12-02T10:00:00.000Z"
  },
  "timestamp": "2026-12-02T10:00:00.000Z"
}
```

**Errors:** `403 Forbidden` (`REVIEW_ATTENDANCE_REQUIRED`), `404 Not Found` (review not found), `409 Conflict` (`ACTIVE_SESSION` on another tab/device).

---

### 5.3 Session Heartbeat

Renews the 30-second active session lease.

- **Endpoint:** `POST /api/v1/reviews/:reviewId/progress/heartbeat`
- **Auth:** JWT Bearer

**Headers:**
| Header | Required | Description |
|---|---|---|
| `x-session-token` | Recommended | Active session token issued by `/progress/init` |

**Sample Request:**
```http
POST /api/v1/reviews/66f1234567890abcdef12345/progress/heartbeat HTTP/1.1
Authorization: Bearer <jwt_token>
x-session-token: 8c8b6f3a-5d2c-4f2b-9d9b-111122223333
```

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "success": true,
    "lastHeartbeatAt": "2026-12-02T10:00:15.000Z"
  },
  "timestamp": "2026-12-02T10:00:15.000Z"
}
```

**Errors:** `403 Forbidden` (`SESSION_TERMINATED`), `404 Not Found` (progress not found).

---

### 5.4 Release Active Session Lock (Logout)

Explicitly releases the active review session lock (e.g., on tab close or logout) so the learner can immediately resume elsewhere.

- **Endpoint:** `POST /api/v1/reviews/:reviewId/progress/logout`
- **Auth:** JWT Bearer (excluded from `ActiveSessionGuard`)

**Headers:**
| Header | Required | Description |
|---|---|---|
| `x-session-token` | No | Active session token |

**Sample Request:**
```http
POST /api/v1/reviews/66f1234567890abcdef12345/progress/logout HTTP/1.1
Authorization: Bearer <jwt_token>
x-session-token: 8c8b6f3a-5d2c-4f2b-9d9b-111122223333
```

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "success": true
  },
  "timestamp": "2026-12-02T10:05:00.000Z"
}
```

---

### 5.5 Update Remaining Timer

Persists `timeRemainingMs` (and optionally `attemptedViolations`) on the learner's progress record.

- **Endpoint:** `PATCH /api/v1/reviews/:reviewId/progress/timer`
- **Auth:** JWT Bearer + `ActiveSessionGuard`

**Request Body:**
| Field | Type | Required | Description |
|---|---|---|---|
| `timeRemainingMs` | `number` | No | Remaining review time in milliseconds |
| `attemptedViolations` | `number` | No | Window-focus violation count |

**Sample Request:**
```json
{
  "timeRemainingMs": 1800000,
  "attemptedViolations": 1
}
```

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "id": "66f1234567890abcdef99999",
    "userId": 6087,
    "reviewId": "66f1234567890abcdef12345",
    "timeRemainingMs": 1800000,
    "attemptedViolations": 1,
    "autoSavedAt": "2026-12-02T10:10:00.000Z",
    "status": "REVIEW_PENDING"
  },
  "timestamp": "2026-12-02T10:10:00.000Z"
}
```

---

### 5.6 Update Review Progress State (Violations)

Updates `attemptedViolations` for window-focus proctoring tracking.

- **Endpoint:** `PATCH /api/v1/reviews/:reviewId/progress/state`
- **Auth:** JWT Bearer + `ActiveSessionGuard`

**Request Body:**
| Field | Type | Required | Description |
|---|---|---|---|
| `attemptedViolations` | `number` | No | Current violation count |
| `timeRemainingMs` | `number` | No | Accepted by DTO (ignored by handler; only `attemptedViolations` is saved) |

**Sample Request:**
```json
{
  "attemptedViolations": 2
}
```

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "id": "66f1234567890abcdef99999",
    "userId": 6087,
    "reviewId": "66f1234567890abcdef12345",
    "attemptedViolations": 2,
    "autoSavedAt": "2026-12-02T10:12:00.000Z",
    "status": "REVIEW_PENDING"
  },
  "timestamp": "2026-12-02T10:12:00.000Z"
}
```

---

### 5.7 Clear Review Progress

Deletes all learner progress, answers, recordings, transcripts, coding runs, shuffle orders, and grading stubs for this review.

- **Endpoint:** `DELETE /api/v1/reviews/:reviewId/delete-progress`
- **Auth:** JWT Bearer + `ActiveSessionGuard`

**Sample Request:**
```http
DELETE /api/v1/reviews/66f1234567890abcdef12345/delete-progress HTTP/1.1
Authorization: Bearer <jwt_token>
```

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "success": true,
    "message": "Review progress cleared successfully"
  },
  "timestamp": "2026-12-02T10:15:00.000Z"
}
```

**Errors:** `404 Not Found` (progress not found).

---

### 5.8 Submit Full Review

Finalizes the entire review (`status = EVALUATION_PENDING`), auto-submits any active sections that were not individually submitted yet, creates grading stubs, and triggers evaluations (via RabbitMQ if enabled, otherwise in-process). Idempotent: calling again returns `alreadySubmitted: true` and current grading statuses without re-triggering.

- **Endpoint:** `POST /api/v1/reviews/:reviewId/submit`
- **Auth:** JWT Bearer + `ActiveSessionGuard`

**Sample Request:**
```http
POST /api/v1/reviews/66f1234567890abcdef12345/submit HTTP/1.1
Authorization: Bearer <jwt_token>
```

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "alreadySubmitted": false,
    "reviewId": "66f1234567890abcdef12345",
    "submittedAt": "2026-12-02T10:30:00.000Z",
    "grading": {
      "quiz": { "status": "ready", "completedAt": "2026-12-02T10:20:00.000Z" },
      "technical": { "status": "queued" },
      "coding": { "status": "queued" }
    }
  },
  "timestamp": "2026-12-02T10:30:00.000Z"
}
```

---

### 5.9 Get Submission & AI Grading Status (Public)

Polls whether the review has been submitted and the grading status (`pending`, `queued`, `processing`, `ready`, `failed`) for each active section.

- **Endpoint:** `GET /api/v1/reviews/:reviewId/submission-status`
- **Auth:** Public

**Query Parameters:**
| Parameter | Type | Required | Description |
|---|---|---|---|
| `learnerId` | `number` | Yes | Numeric learner ID |

**Sample Request:**
```http
GET /api/v1/reviews/66f1234567890abcdef12345/submission-status?learnerId=6087 HTTP/1.1
```

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "alreadySubmitted": true,
    "reviewId": "66f1234567890abcdef12345",
    "reviewName": "Java-02DEC26-100000-01",
    "submittedAt": "2026-12-02T10:30:00.000Z",
    "grading": {
      "quiz": {
        "status": "ready",
        "completedAt": "2026-12-02T10:20:00.000Z"
      },
      "technical": {
        "status": "ready",
        "completedAt": "2026-12-02T10:31:10.000Z"
      },
      "coding": {
        "status": "queued"
      }
    }
  },
  "timestamp": "2026-12-02T10:31:15.000Z"
}
```

**Errors:** `400 Bad Request` (`learnerId` missing), `404 Not Found` (progress not found).

---

### 5.10 Get All Reviews for Authenticated User

Returns a summary list of all review progress records for the logged-in learner.

- **Endpoint:** `GET /api/v1/user-reviews`
- **Auth:** JWT Bearer

**Sample Request:**
```http
GET /api/v1/user-reviews HTTP/1.1
Authorization: Bearer <jwt_token>
```

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": [
    {
      "id": "66f1234567890abcdef99999",
      "reviewId": "66f1234567890abcdef12345",
      "startedAt": "2026-12-02T09:30:00.000Z",
      "submittedAt": "2026-12-02T10:30:00.000Z",
      "quizSubmittedAt": "2026-12-02T09:45:00.000Z",
      "technicalSubmittedAt": "2026-12-02T10:05:00.000Z",
      "codingSubmittedAt": "2026-12-02T10:30:00.000Z",
      "status": "TLC_PUBLISHED"
    }
  ],
  "timestamp": "2026-12-02T10:35:00.000Z"
}
```

---

### 5.11 Get Learner Review Performance Matrix & Stats

Returns the learner's overall performance matrix (overall score, latest score, lab max/avg score, standing/rank, percentile) and a paginated list of published (`TLC_PUBLISHED`) reviews grouped by Master Review with per-review TLC breakdowns.

- **Endpoint:** `GET /api/v1/learner/reviews/stats`
- **Auth:** JWT Bearer

**Query Parameters:**
| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `page` | `number` | No | `1` | Page number (min 1) |
| `limit` | `number` | No | `10` | Items per page (min 1) |
| `sort` | `string` | No | `latest` | Sort order: `latest` or `oldest` |
| `sortBy` | `string` | No | — | Alias for `sort` (`latest` or `oldest`) |

**Sample Request:**
```http
GET /api/v1/learner/reviews/stats?page=1&limit=10&sort=latest HTTP/1.1
Authorization: Bearer <jwt_token>
```

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "performanceMatrix": {
      "overallScore": "4.25",
      "latestScore": "4.40",
      "maxScore": "4.85",
      "avgScore": "3.90",
      "totalReviews": 5,
      "completedReviews": 4,
      "standing": 3,
      "totalLearners": 42,
      "percentile": "Top 8%"
    },
    "reviews": [
      {
        "serialNo": 1,
        "learnerId": 6087,
        "learnerName": "Akshay",
        "email": "akshay@example.com",
        "institutionEmail": "akshay@college.edu",
        "rollNo": "ROLL001",
        "coeName": "COE Mumbai",
        "labName": "Lab A",
        "lab_type": "Fellowship",
        "semester": 7,
        "masterReviewId": "66e000000000000000000001",
        "reviewId": "66f1234567890abcdef12345",
        "reviewTitle": "Java Core & OOP",
        "reviewName": "Java-02DEC26-100000-01",
        "masterReviewName": "Java Fundamentals Master Review",
        "masterReviewDescription": "Core Java concepts and coding evaluation",
        "reviewDate": "2026-12-02T09:00:00.000Z",
        "submissionDate": "2026-12-02T10:30:00.000Z",
        "status": "Completed",
        "tlcScore": "4.40",
        "totalScore": "4.40",
        "learnability": "1.80",
        "communicability": "0.85",
        "techExcellence": "1.75"
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 10,
      "total": 4,
      "totalPages": 1
    },
    "totalCompleted": 4
  },
  "timestamp": "2026-12-02T10:35:00.000Z"
}
```

---

## 6. Quiz Section

### 6.1 Fetch Quiz Questions

Returns the quiz section and shuffled questions/options for the learner. Correct answers (`validOptions`) are **never** exposed.

- **Endpoint:** `GET /api/v1/reviews/:reviewId/quiz`
- **Auth:** JWT Bearer + `ActiveSessionGuard`

**Sample Request:**
```http
GET /api/v1/reviews/66f1234567890abcdef12345/quiz HTTP/1.1
Authorization: Bearer <jwt_token>
```

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "title": "Quiz",
    "totalQuestions": 2,
    "timeLimitMs": 1800000,
    "questions": [
      {
        "id": "66f1234567890abcdef20001",
        "position": 0,
        "type": "MCQ",
        "question": "Which keyword prevents method overriding in Java?",
        "options": [
          { "id": "A", "text": "static" },
          { "id": "B", "text": "final" },
          { "id": "C", "text": "private" },
          { "id": "D", "text": "abstract" }
        ],
        "difficulty": "basic"
      }
    ]
  },
  "timestamp": "2026-12-02T10:00:00.000Z"
}
```

**Errors:** `404 Not Found` (quiz section not found).

---

### 6.2 Fetch Quiz State

Returns the learner's saved quiz answers, flagged questions (`reviewList`), submission status, and remaining timer.

- **Endpoint:** `GET /api/v1/reviews/:reviewId/quiz/state`
- **Auth:** JWT Bearer + `ActiveSessionGuard`

**Sample Request:**
```http
GET /api/v1/reviews/66f1234567890abcdef12345/quiz/state HTTP/1.1
Authorization: Bearer <jwt_token>
```

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "progressId": "66f1234567890abcdef99999",
    "timeRemainingMs": 1750000,
    "submittedAt": null,
    "autosavedAt": "2026-12-02T10:02:00.000Z",
    "answers": {
      "66f1234567890abcdef20001": ["B"]
    },
    "reviewList": ["66f1234567890abcdef20002"]
  },
  "timestamp": "2026-12-02T10:02:05.000Z"
}
```

---

### 6.3 Autosave Quiz Answer

Saves or clears (`null`) a learner's selected option letter(s) for a quiz question. Rejects if the quiz is already submitted.

- **Endpoint:** `PATCH /api/v1/reviews/:reviewId/quiz/answers`
- **Auth:** JWT Bearer + `ActiveSessionGuard`

**Request Body (`SaveReviewQuizAnswerDto`):**
| Field | Type | Required | Description |
|---|---|---|---|
| `questionId` | `string` | Yes | Quiz question ID |
| `answer` | `string[] \| null` | No | Selected option keys (e.g., `["B"]` or `["A", "C"]` for MSQ). Single strings are automatically wrapped as `[value]`. |

**Sample Request:**
```json
{
  "questionId": "66f1234567890abcdef20001",
  "answer": ["B"]
}
```

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "questionId": "66f1234567890abcdef20001",
    "answer": ["B"],
    "autosavedAt": "2026-12-02T10:03:00.000Z"
  },
  "timestamp": "2026-12-02T10:03:00.000Z"
}
```

**Errors:** `404 Not Found` (progress not found), `409 Conflict` (`Quiz already submitted`).

---

### 6.4 Toggle Quiz Question Review Flag

Marks or unmarks a quiz question for later review.

- **Endpoint:** `PATCH /api/v1/reviews/:reviewId/quiz/review`
- **Auth:** JWT Bearer + `ActiveSessionGuard`

**Request Body (`ToggleReviewQuizReviewDto`):**
| Field | Type | Required | Description |
|---|---|---|---|
| `questionId` | `string` | Yes | Quiz question ID |
| `review` | `boolean` | Yes | `true` to flag, `false` to unflag |

**Sample Request:**
```json
{
  "questionId": "66f1234567890abcdef20001",
  "review": true
}
```

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "questionId": "66f1234567890abcdef20001",
    "review": true
  },
  "timestamp": "2026-12-02T10:03:30.000Z"
}
```

---

### 6.5 Submit Quiz Section

Locks quiz answers, sets `quizSubmittedAt`, queues grading, and triggers local quiz evaluation.

- **Endpoint:** `POST /api/v1/reviews/:reviewId/quiz/submit`
- **Auth:** JWT Bearer + `ActiveSessionGuard`

**Sample Request:**
```http
POST /api/v1/reviews/66f1234567890abcdef12345/quiz/submit HTTP/1.1
Authorization: Bearer <jwt_token>
```

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "submittedAt": "2026-12-02T10:10:00.000Z"
  },
  "timestamp": "2026-12-02T10:10:00.000Z"
}
```

**Errors:** `404 Not Found` (progress not found), `409 Conflict` (`Quiz already submitted`).

---

## 7. Coding Section

### 7.1 Fetch Coding Section & Questions

Returns the coding section title and ordered coding problems for the learner.

- **Endpoint:** `GET /api/v1/reviews/:reviewId/coding`
- **Auth:** JWT Bearer + `ActiveSessionGuard`

**Sample Request:**
```http
GET /api/v1/reviews/66f1234567890abcdef12345/coding HTTP/1.1
Authorization: Bearer <jwt_token>
```

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "title": "Coding Challenges",
    "questions": [
      {
        "id": "66f1234567890abcdef30001",
        "position": 0,
        "difficulty": "intermediate",
        "title": "Two Sum",
        "codingProblem": "Given an array of integers nums and an integer target, return indices of the two numbers such that they add up to target.",
        "codingInstructions": "Read n, then n integers, then target from stdin.",
        "starterCode": "import java.util.*;\npublic class Main {\n  public static void main(String[] args) {\n  }\n}",
        "topics": ["Arrays", "HashMap"]
      }
    ]
  },
  "timestamp": "2026-12-02T10:10:00.000Z"
}
```

---

### 7.2 Fetch Coding State

Returns the learner's saved code and latest Judge0 execution result per question.

- **Endpoint:** `GET /api/v1/reviews/:reviewId/coding/state`
- **Auth:** JWT Bearer + `ActiveSessionGuard`

**Sample Request:**
```http
GET /api/v1/reviews/66f1234567890abcdef12345/coding/state HTTP/1.1
Authorization: Bearer <jwt_token>
```

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "progressId": "66f1234567890abcdef99999",
    "currentQuestionId": null,
    "submittedAt": null,
    "answers": {
      "66f1234567890abcdef30001": {
        "code": "print('Hello')",
        "savedAt": "2026-12-02T10:15:00.000Z",
        "lastRunResult": {
          "stdout": "Hello\n",
          "stderr": "",
          "compileError": "",
          "exitCode": "0",
          "durationMs": 42,
          "ranAt": "2026-12-02T10:15:00.000Z"
        }
      }
    }
  },
  "timestamp": "2026-12-02T10:15:10.000Z"
}
```

---

### 7.3 Save Code Answer

Autosaves source code for a specific coding question.

- **Endpoint:** `PUT /api/v1/reviews/:reviewId/coding/questions/:questionId/answer`
- **Auth:** JWT Bearer + `ActiveSessionGuard`

**Request Body:**
| Field | Type | Required | Description |
|---|---|---|---|
| `code` | `string` | Yes | Source code string |

**Sample Request:**
```json
{
  "code": "import java.util.*;\npublic class Main {\n  public static void main(String[] args) {\n    System.out.println(\"0 1\");\n  }\n}"
}
```

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "questionId": "66f1234567890abcdef30001",
    "savedAt": "2026-12-02T10:16:00.000Z"
  },
  "timestamp": "2026-12-02T10:16:00.000Z"
}
```

**Errors:** `404 Not Found` (progress not found), `409 Conflict` (`Coding section already submitted`).

---

### 7.4 Compile and Run Code

Saves the latest code, submits it to Judge0 CE (`https://ce.judge0.com`), records the run history, and returns execution output.

Supported language aliases (case-insensitive): `python`/`python3`/`py`, `javascript`/`js`/`nodejs`/`node`, `typescript`/`ts`, `java` *(default)*, `c`, `c++`/`cpp`, `c#`/`csharp`/`cs`, `go`/`golang`, `rust`/`rs`, `ruby`/`rb`, `php`, `swift`, `kotlin`/`kt`, `bash`/`shell`/`sh`, `sql`, `r`.

- **Endpoint:** `POST /api/v1/reviews/:reviewId/coding/questions/:questionId/run`
- **Auth:** JWT Bearer + `ActiveSessionGuard`

**Request Body:**
| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `code` | `string` | Yes | — | Source code to execute |
| `language` | `string` | No | `"java"` | Language name |
| `stdin` | `string` | No | — | Standard input passed to program |

**Sample Request:**
```json
{
  "code": "name = input()\nprint(f'Hello, {name}')",
  "language": "python",
  "stdin": "ReviewAI"
}
```

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "stdout": "Hello, ReviewAI\n",
    "stderr": "",
    "compileError": "",
    "exitCode": "0",
    "durationMs": 38,
    "ranAt": "2026-12-02T10:17:00.000Z"
  },
  "timestamp": "2026-12-02T10:17:01.000Z"
}
```

**Errors:** `404 Not Found` (progress not found), `503 Service Unavailable` (Judge0 CE timeout / rate-limited / unavailable).

---

### 7.5 Submit Coding Section

Locks the coding section and triggers asynchronous AI code evaluation.

- **Endpoint:** `POST /api/v1/reviews/:reviewId/coding/submit`
- **Auth:** JWT Bearer + `ActiveSessionGuard`

**Sample Request:**
```http
POST /api/v1/reviews/66f1234567890abcdef12345/coding/submit HTTP/1.1
Authorization: Bearer <jwt_token>
```

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "submittedAt": "2026-12-02T10:25:00.000Z"
  },
  "timestamp": "2026-12-02T10:25:00.000Z"
}
```

**Errors:** `404 Not Found` (progress not found), `409 Conflict` (`Coding already submitted`).

---

## 8. Technical Section (Audio & Text)

### 8.1 Fetch Technical Section & Questions

Returns the technical section title, configured `answerType` (`"audio"` or `"text"`), and ordered conceptual questions.

- **Endpoint:** `GET /api/v1/reviews/:reviewId/technical`
- **Auth:** JWT Bearer + `ActiveSessionGuard`

**Sample Request:**
```http
GET /api/v1/reviews/66f1234567890abcdef12345/technical HTTP/1.1
Authorization: Bearer <jwt_token>
```

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "title": "Technical Concepts",
    "answerType": "text",
    "questions": [
      {
        "id": "66f1234567890abcdef40001",
        "position": 0,
        "difficulty": "intermediate",
        "conceptQuestion": "Explain Dependency Injection and its benefits in NestJS."
      }
    ]
  },
  "timestamp": "2026-12-02T10:05:00.000Z"
}
```

---

### 8.2 Fetch Technical State

Returns the full state of the technical section including `answerType`, `submittedAt`, `timeRemainingMs`, saved text `answers`, and uploaded audio `recordings`.

- **Endpoint:** `GET /api/v1/reviews/:reviewId/technical/state`
- **Auth:** JWT Bearer + `ActiveSessionGuard`

**Sample Request:**
```http
GET /api/v1/reviews/66f1234567890abcdef12345/technical/state HTTP/1.1
Authorization: Bearer <jwt_token>
```

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "progressId": "66f1234567890abcdef99999",
    "answerType": "text",
    "currentQuestionId": null,
    "submittedAt": null,
    "timeRemainingMs": 1200000,
    "answers": {
      "66f1234567890abcdef40001": {
        "id": "66f1234567890abcdef41001",
        "answer": "Dependency Injection supplies dependencies externally rather than instantiating them inside a class.",
        "savedAt": "2026-12-02T10:06:00.000Z"
      }
    },
    "recordings": {}
  },
  "timestamp": "2026-12-02T10:06:05.000Z"
}
```

---

### 8.3 Fetch Recording Manifest

Lists all uploaded audio recordings for this review.

- **Endpoint:** `GET /api/v1/reviews/:reviewId/recordings`
- **Auth:** JWT Bearer + `ActiveSessionGuard`

**Sample Request:**
```http
GET /api/v1/reviews/66f1234567890abcdef12345/recordings HTTP/1.1
Authorization: Bearer <jwt_token>
```

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "currentQuestionId": null,
    "submittedAt": null,
    "recordings": [
      {
        "id": "66f1234567890abcdef50001",
        "questionId": "66f1234567890abcdef40001",
        "mimeType": "audio/webm",
        "durationMs": 15000,
        "sizeBytes": 245760,
        "uploadedAt": "2026-12-02T10:07:00.000Z",
        "url": "https://bucket.s3.ap-south-1.amazonaws.com/reviews/66f1234567890abcdef12345/users/6087/66f1234567890abcdef40001-1764669420000-answer.webm"
      }
    ]
  },
  "timestamp": "2026-12-02T10:07:05.000Z"
}
```

---

### 8.4 Upload or Replace Voice Recording

Uploads an audio recording (`multipart/form-data`) to AWS S3 (`reviews/{reviewId}/users/{userId}/{questionId}-{timestamp}-{filename}`) and upserts metadata in MongoDB. Only valid when `review.answerType === 'audio'`.

- **Endpoint:** `POST /api/v1/reviews/:reviewId/recordings`
- **Auth:** JWT Bearer + `ActiveSessionGuard`
- **Content-Type:** `multipart/form-data`

**Form Fields:**
| Field | Type | Required | Description |
|---|---|---|---|
| `file` | `binary` | Yes | Audio file (`.webm`, `.mp3`, `.wav`, `.ogg`, `.m4a`) |
| `questionId` | `string` | Yes | Technical question ID |
| `durationMs` | `number` | No | Recording duration in milliseconds (defaults to `0`) |

**Sample Request (cURL):**
```bash
curl -X POST http://localhost:4000/api/v1/reviews/66f1234567890abcdef12345/recordings \
  -H "Authorization: Bearer <jwt_token>" \
  -F "questionId=66f1234567890abcdef40001" \
  -F "durationMs=15000" \
  -F "file=@./answer.webm"
```

**Sample Response (`201 Created`):**
```json
{
  "success": true,
  "data": {
    "id": "66f1234567890abcdef50001",
    "questionId": "66f1234567890abcdef40001",
    "mimeType": "audio/webm",
    "durationMs": 15000,
    "sizeBytes": 245760,
    "uploadedAt": "2026-12-02T10:07:00.000Z",
    "url": "https://bucket.s3.ap-south-1.amazonaws.com/reviews/66f1234567890abcdef12345/users/6087/66f1234567890abcdef40001-1764669420000-answer.webm"
  },
  "timestamp": "2026-12-02T10:07:00.000Z"
}
```

**Errors:** `400 Bad Request` (missing file or review expects `text` answer), `404 Not Found` (progress/review not found), `409 Conflict` (technical section already submitted), `500 Internal Server Error` (S3 upload failure).

---

### 8.5 Delete Voice Recording

Deletes the recording entry from MongoDB (S3 object cleanup is handled by lifecycle rules).

- **Endpoint:** `DELETE /api/v1/reviews/:reviewId/recordings/:recordingId`
- **Auth:** JWT Bearer + `ActiveSessionGuard`

**Sample Request:**
```http
DELETE /api/v1/reviews/66f1234567890abcdef12345/recordings/66f1234567890abcdef50001 HTTP/1.1
Authorization: Bearer <jwt_token>
```

**Sample Response:** `204 No Content` (empty body)

**Errors:** `404 Not Found` (progress or recording not found).

---

### 8.6 Save Written Technical Answer

Saves or updates a written text answer for a technical question. Only valid when `review.answerType === 'text'`.

- **Endpoint:** `PUT /api/v1/reviews/:reviewId/technical/questions/:questionId/answer`
- **Auth:** JWT Bearer + `ActiveSessionGuard`

**Request Body:**
| Field | Type | Required | Description |
|---|---|---|---|
| `answer` | `string` | Yes | Written conceptual answer |

**Sample Request:**
```json
{
  "answer": "Dependency Injection is a design pattern where dependencies are provided to a class instead of being created inside the class."
}
```

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "questionId": "66f1234567890abcdef40001",
    "savedAt": "2026-12-02T10:08:00.000Z"
  },
  "timestamp": "2026-12-02T10:08:00.000Z"
}
```

**Errors:** `400 Bad Request` (review expects `audio`), `404 Not Found` (progress/review/question not found), `409 Conflict` (technical section already submitted).

---

### 8.7 Fetch Written Technical Answers

Returns all saved written text answers for the learner's technical section.

- **Endpoint:** `GET /api/v1/reviews/:reviewId/technical/answers`
- **Auth:** JWT Bearer + `ActiveSessionGuard`

**Sample Request:**
```http
GET /api/v1/reviews/66f1234567890abcdef12345/technical/answers HTTP/1.1
Authorization: Bearer <jwt_token>
```

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "currentQuestionId": null,
    "submittedAt": null,
    "answers": [
      {
        "id": "66f1234567890abcdef41001",
        "questionId": "66f1234567890abcdef40001",
        "answer": "Dependency Injection is a design pattern where dependencies are provided to a class instead of being created inside the class.",
        "savedAt": "2026-12-02T10:08:00.000Z"
      }
    ]
  },
  "timestamp": "2026-12-02T10:08:10.000Z"
}
```

---

### 8.8 Delete Written Technical Answer

Permanently deletes a saved written answer for a technical question.

- **Endpoint:** `DELETE /api/v1/reviews/:reviewId/technical/questions/:questionId/answer`
- **Auth:** JWT Bearer + `ActiveSessionGuard`

**Sample Request:**
```http
DELETE /api/v1/reviews/66f1234567890abcdef12345/technical/questions/66f1234567890abcdef40001/answer HTTP/1.1
Authorization: Bearer <jwt_token>
```

**Sample Response:** `204 No Content` (empty body)

**Errors:** `400 Bad Request` (review expects `audio`), `404 Not Found` (progress/review/answer not found), `409 Conflict` (technical section already submitted).

---

### 8.9 Submit Technical Section

Locks the technical section and queues AI grading (audio transcription + evaluation, or text evaluation).

- **Endpoint:** `POST /api/v1/reviews/:reviewId/technical/submit`
- **Auth:** JWT Bearer + `ActiveSessionGuard`

**Sample Request:**
```http
POST /api/v1/reviews/66f1234567890abcdef12345/technical/submit HTTP/1.1
Authorization: Bearer <jwt_token>
```

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "submittedAt": "2026-12-02T10:15:00.000Z"
  },
  "timestamp": "2026-12-02T10:15:00.000Z"
}
```

**Errors:** `404 Not Found` (progress/review not found), `409 Conflict` (`Technical already submitted`).

---

## 9. Evaluations & Admin Retries

### 9.1 Get All Evaluations Grouped by Section (Authenticated)

Returns quiz, coding, and technical evaluations for the logged-in learner.

- **Endpoint:** `GET /api/v1/reviews/:reviewId/evaluations`
- **Auth:** JWT Bearer + `ActiveSessionGuard`

**Sample Request:**
```http
GET /api/v1/reviews/66f1234567890abcdef12345/evaluations HTTP/1.1
Authorization: Bearer <jwt_token>
```

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "quiz": [
      {
        "id": "66f1234567890abcdef60001",
        "evaluationId": "eval-quiz-1",
        "clientId": "review-ai",
        "reviewProgressId": "66f1234567890abcdef99999",
        "evaluationType": "quiz",
        "submittedAt": "2026-12-02T10:10:00.000Z",
        "completedAt": "2026-12-02T10:10:02.000Z",
        "mentorEvaluation": null,
        "quizDetails": [
          {
            "questionText": "Which keyword prevents method overriding in Java?",
            "quizType": "MCQ",
            "possibleAnswers": ["static", "final", "private", "abstract"],
            "selectedAnswer": ["final"],
            "correctAnswer": ["final"],
            "isCorrect": true
          }
        ],
        "quizEvaluation": {
          "totalQuestions": 20,
          "correctAnswers": 17,
          "successPercentage": 85,
          "successGrade": "A",
          "overallFeedback": "Strong grasp of core Java concepts.",
          "strongConcepts": ["OOP", "Modifiers"],
          "improvementAreas": []
        },
        "quizSummary": {
          "totalQuestions": 20,
          "correctAnswersCount": 17,
          "successPercentage": 85,
          "successGrade": "A"
        }
      }
    ],
    "coding": {
      "codingPerfSummary": {
        "summaryScores": {
          "completeness": 8.5,
          "completenessGrade": "A",
          "approachTaken": 8.0,
          "approachTakenGrade": "A",
          "codeQuality": 7.5,
          "codeQualityGrade": "B+",
          "overall": 8.0,
          "overallGrade": "A"
        },
        "summaryText": {
          "feedback": "Clean solution with optimal time complexity.",
          "doneWell": ["Used HashMap for O(n) lookup"],
          "improvementAreas": ["Add input bounds check"]
        }
      },
      "evaluations": [
        {
          "id": "66f1234567890abcdef60002",
          "evaluationId": "eval-code-1",
          "evaluationType": "code",
          "questionText": "Given an array of integers nums and an integer target...",
          "language": "Java",
          "code": "public class Main { ... }",
          "codeEvaluation": {
            "correctnessFeedback": "Handles all standard cases.",
            "codeQualityFeedback": "Good naming and structure.",
            "improvementSuggestions": ["Handle duplicate values cleanly"],
            "scores": {
              "completenessScore": 8.5,
              "completenessGrade": "A",
              "approachTakenScore": 8.0,
              "approachTakenGrade": "A",
              "codeQualityScore": 7.5,
              "codeQualityGrade": "B+",
              "overallScore": 8.0,
              "overallGrade": "A"
            },
            "correctedCode": "// optional corrected snippet"
          },
          "mentorEvaluation": null
        }
      ]
    },
    "technical": {
      "conceptPerfSummary": {
        "summaryScores": 8.2,
        "summaryGrade": "A",
        "summaryText": {
          "feedback": "Clear explanation of core concepts.",
          "doneWell": ["Accurate definition of DI"],
          "improvementAreas": ["Mention IoC container lifecycle"]
        }
      },
      "evaluations": [
        {
          "id": "66f1234567890abcdef60003",
          "evaluationId": "eval-tech-1",
          "evaluationType": "concept_text",
          "questionText": "Explain Dependency Injection and its benefits in NestJS.",
          "textAnswer": "Dependency Injection supplies dependencies externally...",
          "textEvaluation": {
            "answerText": "Dependency Injection supplies dependencies externally...",
            "feedbackText": "Accurate and concise.",
            "improvementSuggestions": ["Include unit testing benefits"],
            "correctnessScore": 8.2,
            "correctnessGrade": "A"
          },
          "mentorEvaluation": null
        }
      ]
    }
  },
  "timestamp": "2026-12-02T10:40:00.000Z"
}
```

---

### 9.2 Get Evaluations by Section (Authenticated)

Returns evaluations for a single section (`quiz`, `coding`, or `technical`) for the logged-in learner.

- **Endpoint:** `GET /api/v1/reviews/:reviewId/evaluations/:section`
- **Auth:** JWT Bearer + `ActiveSessionGuard`

**Path Parameters:**
| Parameter | Type | Enum | Description |
|---|---|---|---|
| `reviewId` | `string` | — | Review ID |
| `section` | `string` | `quiz`, `coding`, `technical` | Section name |

**Sample Request:**
```http
GET /api/v1/reviews/66f1234567890abcdef12345/evaluations/coding HTTP/1.1
Authorization: Bearer <jwt_token>
```

**Sample Response (`200 OK`):** Same structure as the `coding` property in [9.1](#91-get-all-evaluations-grouped-by-section-authenticated).

**Errors:** `400 Bad Request` (invalid section), `404 Not Found` (progress not found).

---

### 9.3 Get Quiz Evaluations (Public)

Public endpoint used by learner feedback report pages to fetch quiz evaluations.

- **Endpoint:** `GET /api/v1/reviews/:reviewId/evaluations/quiz`
- **Auth:** Public

**Query Parameters:**
| Parameter | Type | Required | Description |
|---|---|---|---|
| `learnerId` | `number` | Yes | Numeric learner ID |

**Sample Request:**
```http
GET /api/v1/reviews/66f1234567890abcdef12345/evaluations/quiz?learnerId=6087 HTTP/1.1
```

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": [
    {
      "id": "66f1234567890abcdef60001",
      "evaluationId": "eval-quiz-1",
      "evaluationType": "quiz",
      "quizDetails": [],
      "quizEvaluation": {
        "totalQuestions": 20,
        "correctAnswers": 17,
        "successPercentage": 85,
        "successGrade": "A"
      },
      "quizSummary": {
        "totalQuestions": 20,
        "correctAnswersCount": 17,
        "successPercentage": 85,
        "successGrade": "A"
      }
    }
  ],
  "timestamp": "2026-12-02T10:40:00.000Z"
}
```

---

### 9.4 Get Technical Evaluations (Public)

Public endpoint to fetch technical (audio or text) evaluations for a learner.

- **Endpoint:** `GET /api/v1/reviews/:reviewId/evaluations/technical`
- **Auth:** Public

**Query Parameters:**
| Parameter | Type | Required | Description |
|---|---|---|---|
| `learnerId` | `number` | Yes | Numeric learner ID |

**Sample Request:**
```http
GET /api/v1/reviews/66f1234567890abcdef12345/evaluations/technical?learnerId=6087 HTTP/1.1
```

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "conceptPerfSummary": {
      "summaryScores": 8.2,
      "summaryGrade": "A",
      "summaryText": {
        "feedback": "Clear explanation of core concepts.",
        "doneWell": ["Accurate definition of DI"],
        "improvementAreas": ["Mention IoC container lifecycle"]
      }
    },
    "evaluations": [
      {
        "id": "66f1234567890abcdef60003",
        "evaluationId": "eval-tech-1",
        "evaluationType": "concept_audio",
        "questionText": "Explain Dependency Injection.",
        "audioFileUrl": "https://bucket.s3.ap-south-1.amazonaws.com/...",
        "audioEvaluation": {
          "transcription": "Dependency injection is...",
          "feedbackText": "Good conceptual clarity.",
          "improvementSuggestions": ["Mention constructor vs setter injection"],
          "correctnessScore": 8.2,
          "correctnessGrade": "A"
        },
        "mentorEvaluation": null
      }
    ]
  },
  "timestamp": "2026-12-02T10:40:00.000Z"
}
```

---

### 9.5 Get Coding Evaluations (Public)

Public endpoint to fetch coding evaluations for a learner.

- **Endpoint:** `GET /api/v1/reviews/:reviewId/evaluations/coding`
- **Auth:** Public

**Query Parameters:**
| Parameter | Type | Required | Description |
|---|---|---|---|
| `learnerId` | `number` | Yes | Numeric learner ID |

**Sample Request:**
```http
GET /api/v1/reviews/66f1234567890abcdef12345/evaluations/coding?learnerId=6087 HTTP/1.1
```

**Sample Response (`200 OK`):** Same structure as the `coding` property in [9.1](#91-get-all-evaluations-grouped-by-section-authenticated).

---

### 9.6 Retry All Evaluations (Admin)

Deletes existing evaluations, resets all grading records to `queued`, sets `status = EVALUATION_PENDING`, and re-triggers evaluation for `quiz`, `technical`, and `coding`.

- **Endpoint:** `POST /api/v1/reviews/:reviewId/evaluations/retry`
- **Auth:** JWT Bearer (`super_admin`, `coe_admin`)

**Request Body:**
| Field | Type | Required | Description |
|---|---|---|---|
| `progressId` | `string` | Yes | `ReviewProgress` ID |

**Sample Request:**
```json
{
  "progressId": "66f1234567890abcdef99999"
}
```

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "success": true,
    "message": "Retry triggered for evaluations"
  },
  "timestamp": "2026-12-02T10:45:00.000Z"
}
```

**Errors:** `400 Bad Request` (review ID mismatch), `403 Forbidden` (non-admin role), `404 Not Found` (progress not found).

---

### 9.7 Retry Section Evaluation (Admin)

Deletes existing evaluations and re-triggers evaluation for a single section (`quiz`, `technical`, or `coding`). Rejects if the section is currently `queued` or `processing`.

- **Endpoint:** `POST /api/v1/reviews/:reviewId/evaluations/retry-section`
- **Auth:** JWT Bearer (`super_admin`, `coe_admin`)

**Request Body:**
| Field | Type | Required | Description |
|---|---|---|---|
| `progressId` | `string` | Yes | `ReviewProgress` ID |
| `section` | `string` | Yes | `quiz`, `technical`, or `coding` |

**Sample Request:**
```json
{
  "progressId": "66f1234567890abcdef99999",
  "section": "coding"
}
```

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "success": true,
    "message": "Retry triggered for coding section"
  },
  "timestamp": "2026-12-02T10:46:00.000Z"
}
```

---

## 10. TLC Scores (Upload & Public)

**TLC Score Scale (Grand Total: `5.0`):**
- **Learnability (`2.0`):** `attendance` (max `1.0`) + `practice_submission` (max `1.0`) + `resilience` (max `0`) + `plagiarism` (max `0`)
- **Communicability (`1.0`):** `comprehension` (max `0.4`) + `verbal_communication` (max `0.3`) + `written_communication` (max `0.3`)
- **Tech Excellence (`2.0`):** `tech_concepts_subjective` (max `0.5`) + `tech_concepts_objective` (max `0.2`) + `solution_completeness` (max `0.4`) + `problem_solving` (max `0.7`) + `code_quality` (max `0.2`)

---

### 10.1 Upload LC Scores via CSV (Mentor)

Uploads a `.csv` file (max 5 MB) with Learnability & Communicability scores for a single `review_name`. Validates each row against the Attendance Service, upserts scores, and transitions matching `LC_PENDING` progress records to `VERIFICATION_PENDING`.

- **Endpoint:** `POST /api/v1/mentor/lc-scores/upload`
- **Auth:** JWT Bearer (`MentorAuthGuard`: role must be `mentor`)
- **Content-Type:** `multipart/form-data`

**Form Fields & CSV Columns:**
- `file` (`.csv` binary, required).
- Required CSV columns: `roll_no`, `email`, `review_name`, `attendance`, `practice_submission`, `resilience`, `plagiarism`, `comprehension`, `verbal_communication`, `written_communication`, `overall_score`
- Optional CSV columns: `learner_name`, `lab_name`, `remarks`

**Sample Request (cURL):**
```bash
curl -X POST http://localhost:4000/api/v1/mentor/lc-scores/upload \
  -H "Authorization: Bearer <mentor_jwt_token>" \
  -F "file=@./lc-scores.csv"
```

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "success": true,
    "inserted_count": 25,
    "skipped_count": 1,
    "inserted": [
      {
        "row": 2,
        "roll_no": "BL2024001",
        "email": "learner@example.com",
        "learner_name": "Akshay",
        "message": "LC scores saved successfully"
      }
    ],
    "skipped": [
      {
        "row": 5,
        "roll_no": "BL2024004",
        "errors": [
          "LC scores can only be uploaded when review status is LC Pending or Verification Pending."
        ]
      }
    ],
    "message": "CSV processed successfully",
    "batchId": "b29a4f38-9b7a-4b15-b55a-c7c489d3e111",
    "reviewName": "Java-02DEC26-100000-01",
    "reviewId": "66f1234567890abcdef12345"
  },
  "timestamp": "2026-12-02T11:00:00.000Z"
}
```

**Errors:** `400 Bad Request` (non-CSV, parse error, multiple `review_name`s), `403 Forbidden` (not a mentor or not assigned to any lab), `404 Not Found` (`review_name` not found).

---

### 10.2 Get Aggregated TLC Scores (Public)

Returns aggregated Tech Excellence, Learnability, and Communicability scores for a learner and review.

- **Endpoint:** `GET /api/v1/tlc`
- **Auth:** Public

**Query Parameters:**
| Parameter | Type | Required | Description |
|---|---|---|---|
| `learnerId` | `number` | Yes | Numeric learner ID |
| `reviewId` | `string` | Yes | Review ID |

**Sample Request:**
```http
GET /api/v1/tlc?learnerId=6087&reviewId=66f1234567890abcdef12345 HTTP/1.1
```

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "techExcellence": {
      "maxScore": 2,
      "obtainedScore": "1.75"
    },
    "learnability": {
      "maxScore": 2,
      "obtainedScore": "1.80"
    },
    "communicability": {
      "maxScore": 1,
      "obtainedScore": "0.85"
    }
  },
  "timestamp": "2026-12-02T11:05:00.000Z"
}
```

---

### 10.3 Get Detailed TLC Scores Breakdown (Public)

Returns sub-component TLC scores along with maximum limits and grand total.

- **Endpoint:** `GET /api/v1/tlc/details`
- **Auth:** Public

**Query Parameters:**
| Parameter | Type | Required | Description |
|---|---|---|---|
| `learnerId` | `number` | Yes | Numeric learner ID |
| `reviewId` | `string` | Yes | Review ID |

**Sample Request:**
```http
GET /api/v1/tlc/details?learnerId=6087&reviewId=66f1234567890abcdef12345 HTTP/1.1
```

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "learnability": {
      "attendance": { "max": 1, "score": "0.90" },
      "practiceSubmission": { "max": 1, "score": "0.90" },
      "resilience": { "max": 0, "score": "0.00" },
      "plagiarism": { "max": 0, "score": "0.00" },
      "total": 2,
      "obtained": "1.80"
    },
    "communicability": {
      "comprehension": { "max": 0.4, "score": "0.35" },
      "verbalCommunication": { "max": 0.3, "score": "0.25" },
      "writtenCommunication": { "max": 0.3, "score": "0.25" },
      "total": 1,
      "obtained": "0.85"
    },
    "techExcellence": {
      "techConceptsSubjective": { "max": 0.5, "score": "0.45" },
      "techConceptsObjective": { "max": 0.2, "score": "0.18" },
      "solutionCompleteness": { "max": 0.4, "score": "0.36" },
      "problemSolving": { "max": 0.7, "score": "0.58" },
      "codeQuality": { "max": 0.2, "score": "0.18" },
      "total": 2,
      "obtained": "1.75"
    },
    "grandTotal": 5,
    "grandObtained": "4.40"
  },
  "timestamp": "2026-12-02T11:05:00.000Z"
}
```

---

## 11. Mentor & Admin Dashboard, Verification, Emails & Reports

> All routes in this section are prefixed with `/api/v1/mentor` and require `JwtAuthGuard` + `RolesGuard`.

### 11.1 Learner Reviews Dashboard

Returns overall summary counts, email alerts, and a paginated list of learner review attempts scoped to the caller's labs/COE.

- **Endpoint:** `GET /api/v1/mentor/learner-reviews`
- **Roles:** `mentor`, `super_admin`, `coe_admin`, `coe_report_admin`, `coe_report_viewer`

**Query Parameters (`MentorDashboardQueryDto`):**
| Parameter | Type | Default | Description |
|---|---|---|---|
| `coe_id` | `number` | — | Filter by COE center ID |
| `lab_id` | `number` | — | Filter by Lab ID |
| `learnerId` | `number` | — | Filter by Learner ID |
| `learner_name` | `string` | — | Partial match on learner name |
| `reviewName` | `string` | — | Partial match on review name |
| `master_review_id` / `masterReviewId` | `string` | — | Filter by Master Review ID |
| `status` | `ReviewStatus` | — | Filter by status enum |
| `sort` | `string` | `latest` | `latest`, `oldest`, `highest_score`, `lowest_score` |
| `page` | `number` | `1` | Page number |
| `limit` | `number` | `10` | Page size |
| `from_date` | `ISO8601 string` | — | Submissions from date |
| `to_date` | `ISO8601 string` | — | Submissions until date |
| `lab_type` | `string` | — | e.g., `Fellowship`, `CodinClub`, `UpSkilling` |
| `semester` | `number` | — | Semester (`1`–`8`) |

**Sample Request:**
```http
GET /api/v1/mentor/learner-reviews?coe_id=1&status=VERIFICATION_PENDING&page=1&limit=10 HTTP/1.1
Authorization: Bearer <jwt_token>
```

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "summary": {
      "totalLearners": 45,
      "totalReviews": 90,
      "totalCompletedReviews": 30,
      "totalVerificationPending": 12,
      "totalReviewPending": 5,
      "totalEvaluationPending": 3,
      "totalEvaluationFailed": 0,
      "totalLcPending": 40,
      "totalEmailQueued": 0,
      "totalEmailSending": 0,
      "totalEmailFailed": 0,
      "alerts": []
    },
    "reviews": [
      {
        "reviewProgressId": "66f1234567890abcdef99999",
        "learnerId": 6087,
        "learnerName": "Akshay",
        "email": "akshay@example.com",
        "institutionEmail": "akshay@college.edu",
        "learnerCode": "BL-6087",
        "rollNo": "ROLL001",
        "coeName": "COE Mumbai",
        "labName": "Lab A",
        "lab_type": "Fellowship",
        "semester": 7,
        "reviewId": "66f1234567890abcdef12345",
        "reviewTitle": "Java Core & OOP",
        "reviewName": "Java-02DEC26-100000-01",
        "masterReviewId": "66e000000000000000000001",
        "reviewLevel": "Intermediate",
        "submissionDate": "2026-12-02T10:30:00.000Z",
        "status": "VERIFICATION_PENDING",
        "totalScore": "4.40",
        "learnability": "1.80",
        "communicability": "0.85",
        "techExcellence": "1.75"
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 10,
      "totalItems": 12,
      "totalPages": 2
    }
  },
  "timestamp": "2026-12-02T11:10:00.000Z"
}
```

---

### 11.2 Get Unique Review Names

Returns all unique `reviewName` strings across reviews for the caller's accessible learners.

- **Endpoint:** `GET /api/v1/mentor/review-names`
- **Roles:** `mentor`, `super_admin`, `coe_admin`, `coe_report_admin`, `coe_report_viewer`

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "reviewNames": [
      "Java-02DEC26-100000-01",
      "Python-25NOV26-093000-01"
    ]
  },
  "timestamp": "2026-12-02T11:10:00.000Z"
}
```

---

### 11.3 Get Conducted Review Names

Returns unique `reviewName`s (with `reviewId`) that at least one accessible learner has submitted.

- **Endpoint:** `GET /api/v1/mentor/conducted-review-names`
- **Roles:** `mentor`, `super_admin`, `coe_admin`, `coe_report_admin`, `coe_report_viewer`

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "reviewNames": [
      {
        "reviewId": "66f1234567890abcdef12345",
        "reviewName": "Java-02DEC26-100000-01"
      }
    ]
  },
  "timestamp": "2026-12-02T11:10:00.000Z"
}
```

---

### 11.4 Get Conducted Review Titles

Returns unique `reviewTitle`s along with grouped `reviewIds` and `reviewNames` for reviews attempted by at least one learner (excluding `REVIEW_PENDING`).

- **Endpoint:** `GET /api/v1/mentor/conducted-review-titles`
- **Roles:** `mentor`, `super_admin`, `coe_admin`, `coe_report_admin`, `coe_report_viewer`

**Query Parameters:** `coe_id` (or `coeId`), `semester`, `enrolment_year` (or `enrollment_year` / `enrolmentYear`), `passout_year` (or `passoutYear`) — all optional.

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "reviewTitles": [
      {
        "reviewTitle": "Java Core & OOP",
        "reviewIds": ["66f1234567890abcdef12345"],
        "reviewNames": ["Java-02DEC26-100000-01"],
        "totalReviews": 1
      }
    ],
    "total": 1
  },
  "timestamp": "2026-12-02T11:10:00.000Z"
}
```

---

### 11.5 Get All Reviews for a Specific Learner

Returns learner profile, overall stats, and paginated review history for `:learnerId`.

- **Endpoint:** `GET /api/v1/mentor/learners/:learnerId/reviews`
- **Roles:** `mentor`, `super_admin`, `coe_admin`, `coe_report_admin`, `coe_report_viewer`
- **Query Parameters:** Accepts `MentorDashboardQueryDto` (`status`, `from_date`, `to_date`, `sort`, `page`, `limit`).

**Sample Response (`200 OK`):**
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
      "labName": "Lab A",
      "avgScore": 4.3
    },
    "stats": {
      "totalReviews": 3,
      "completedReviews": 2,
      "pendingVerification": 1,
      "reviewPending": 0,
      "evaluationPending": 0,
      "evaluationFailed": 0,
      "lcPending": 0,
      "averageScore": 4.3
    },
    "reviews": [
      {
        "reviewProgressId": "66f1234567890abcdef99999",
        "reviewId": "66f1234567890abcdef12345",
        "reviewTitle": "Java Core & OOP",
        "reviewName": "Java-02DEC26-100000-01",
        "reviewLevel": "Intermediate",
        "submissionDate": "2026-12-02T10:30:00.000Z",
        "status": "COMPLETED",
        "totalScore": "4.40",
        "learnability": "1.80",
        "communicability": "0.85",
        "techExcellence": "1.75"
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 10,
      "totalItems": 3,
      "totalPages": 1
    }
  },
  "timestamp": "2026-12-02T11:12:00.000Z"
}
```

---

### 11.6 Get Detailed Review Evaluation (Mentor/Admin)

Returns full learner profile, review metadata, progress + TLC breakdown, and section-by-section AI evaluations and mentor feedbacks.

- **Endpoint:** `GET /api/v1/mentor/learners/:learnerId/reviews/:reviewProgressId`
- **Roles:** `mentor`, `super_admin`, `coe_admin`, `coe_report_admin`, `coe_report_viewer`

**Sample Response (`200 OK`):**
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
      "image": "https://lh3.googleusercontent.com/a/...",
      "coeName": "COE Mumbai",
      "labName": "Lab A"
    },
    "review": {
      "reviewId": "66f1234567890abcdef12345",
      "title": "Java Core & OOP",
      "reviewName": "Java-02DEC26-100000-01",
      "level": "Intermediate",
      "description": "Core Java review",
      "categories": ["QUIZ", "TECHNICAL_CONCEPT", "CODING"]
    },
    "progress": {
      "reviewProgressId": "66f1234567890abcdef99999",
      "startedAt": "2026-12-02T09:30:00.000Z",
      "submittedAt": "2026-12-02T10:30:00.000Z",
      "status": "VERIFICATION_PENDING",
      "totalScore": "4.40",
      "verifiedAt": null,
      "verifiedByMentorId": null,
      "learnability": "1.80",
      "communicability": "0.85",
      "techExcellence": "1.75"
    },
    "evaluations": {
      "quiz": {
        "isEnabled": true,
        "evaluationId": "66f1234567890abcdef60001",
        "status": "completed",
        "failureReason": null,
        "quizEvaluation": { "totalQuestions": 20, "correctAnswers": 17, "successPercentage": 85 },
        "quizDetails": [],
        "mentorEvaluation": null
      },
      "technical": {
        "isEnabled": true,
        "conceptPerfSummary": { "summaryScores": 8.2, "summaryGrade": "A" },
        "evaluations": [
          {
            "evaluationId": "66f1234567890abcdef60003",
            "status": "completed",
            "failureReason": null,
            "conceptNumber": 1,
            "type": "concept_text",
            "questionText": "Explain Dependency Injection.",
            "audioFileUrl": null,
            "transcription": null,
            "textAnswer": "Dependency Injection supplies dependencies externally...",
            "feedbackText": "Accurate and concise.",
            "aiCorrectnessScore": 8.2,
            "aiCorrectnessGrade": "A",
            "improvementSuggestions": [],
            "mentorEvaluation": null
          }
        ]
      },
      "coding": {
        "isEnabled": true,
        "codingPerfSummary": { "summaryScores": { "overall": 8.0, "overallGrade": "A" } },
        "evaluations": [
          {
            "evaluationId": "66f1234567890abcdef60002",
            "status": "completed",
            "failureReason": null,
            "question": {
              "codingProblem": "Two Sum...",
              "codingInstructions": "Read n..."
            },
            "userAnswer": {
              "code": "public class Main { ... }",
              "language": "Java"
            },
            "codeEvaluation": { "scores": { "overallScore": 8.0 } },
            "mentorEvaluation": null
          }
        ]
      }
    }
  },
  "timestamp": "2026-12-02T11:15:00.000Z"
}
```

---

### 11.7 Save Mentor Per-Question Feedback (Mentor Only)

Saves mentor `feedback` and `justification` per evaluation document without changing the review's status. Locked once the review is `COMPLETED` or in email states.

- **Endpoint:** `PATCH /api/v1/mentor/learners/:learnerId/reviews/:reviewProgressId/score`
- **Roles:** `mentor`

**Request Body (`SaveMentorScoreDto`):**
| Field | Type | Required | Description |
|---|---|---|---|
| `questionFeedbacks` | `QuestionFeedbackDto[]` | No | List of `{ evaluationId, feedback?, justification? }` (`justification` max 2000 chars) |

**Sample Request:**
```json
{
  "questionFeedbacks": [
    {
      "evaluationId": "66f1234567890abcdef60003",
      "feedback": "Good explanation, add lifecycle scope details.",
      "justification": "Covered constructor injection well."
    }
  ]
}
```

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "message": "Mentor evaluation saved successfully",
    "reviewProgressId": "66f1234567890abcdef99999",
    "questionsFeedbackCount": 1,
    "savedAt": "2026-12-02T11:20:00.000Z"
  },
  "timestamp": "2026-12-02T11:20:00.000Z"
}
```

---

### 11.8 Verify Reviews (Mentor Only)

Marks one or more `VERIFICATION_PENDING` reviews as `COMPLETED` (recording `verifiedAt` and `verifiedByMentorId`). Does **not** trigger emails directly (bulk email/publishing is triggered by admins).

- **Endpoint:** `POST /api/v1/mentor/reviews/verify`
- **Roles:** `mentor`

**Request Body (`VerifyReviewDto`):**
```json
{
  "reviews": [
    {
      "learnerId": 6087,
      "reviewProgressId": "66f1234567890abcdef99999"
    }
  ]
}
```

**Sample Response (`201 Created`):**
```json
{
  "success": true,
  "data": {
    "message": "Reviews verified successfully",
    "data": [
      {
        "reviewProgressId": "66f1234567890abcdef99999",
        "status": "COMPLETED",
        "verifiedAt": "2026-12-02T11:25:00.000Z",
        "verifiedByMentorId": 101,
        "alreadyVerified": false
      }
    ]
  },
  "timestamp": "2026-12-02T11:25:00.000Z"
}
```

---

### 11.9 Bulk Publish TLC & Queue Emails (Admin)

Publishes `COMPLETED` or `EMAIL_FAILED` reviews by setting `status = EMAIL_QUEUED`, `emailStatus = QUEUED`, and publishing jobs to RabbitMQ.

- **Endpoints (aliases):**
  - `POST /api/v1/mentor/reviews/bulk-email`
  - `POST /api/v1/mentor/reviews/publish-tlc`
- **Roles:** `super_admin`, `coe_admin`, `coe_report_admin`

**Request Body (`BulkEmailDto`):**
```json
{
  "reviews": [
    {
      "learnerId": 6087,
      "reviewProgressId": "66f1234567890abcdef99999"
    }
  ]
}
```

**Sample Response (`201 Created`):**
```json
{
  "success": true,
  "data": {
    "message": "Emails queued successfully",
    "data": [
      {
        "reviewProgressId": "66f1234567890abcdef99999",
        "status": "EMAIL_QUEUED"
      }
    ]
  },
  "timestamp": "2026-12-02T11:30:00.000Z"
}
```

---

### 11.10 Get Email Delivery Status

Lists email queue/delivery statuses and aggregate counts for verified reviews.

- **Endpoint:** `GET /api/v1/mentor/reviews/email-status`
- **Roles:** `mentor`, `super_admin`, `coe_admin`, `coe_report_admin`

**Query Parameters:**
| Parameter | Type | Required | Description |
|---|---|---|---|
| `reviewId` | `string` | No | Filter by review ID |
| `emailStatus` | `string` | No | `QUEUED`, `SENDING`, `SENT`, `FAILED` |

**Sample Request:**
```http
GET /api/v1/mentor/reviews/email-status?emailStatus=FAILED HTTP/1.1
Authorization: Bearer <jwt_token>
```

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "counts": {
      "QUEUED": 2,
      "SENDING": 0,
      "SENT": 40,
      "FAILED": 1
    },
    "items": [
      {
        "reviewProgressId": "66f1234567890abcdef99999",
        "learnerId": 6087,
        "learnerName": "Akshay",
        "email": "akshay@example.com",
        "reviewId": "66f1234567890abcdef12345",
        "status": "EMAIL_FAILED",
        "emailStatus": "FAILED",
        "emailAttempts": 3,
        "emailFailedReason": "SMTP connection timeout",
        "emailSentAt": null
      }
    ]
  },
  "timestamp": "2026-12-02T11:32:00.000Z"
}
```

---

### 11.11 Retry Failed Email (Mentor Only)

Re-queues a review whose `status === 'EMAIL_FAILED'`.

- **Endpoint:** `POST /api/v1/mentor/reviews/retry-email`
- **Roles:** `mentor`

**Request Body (`RetryEmailDto`):**
```json
{
  "reviewProgressId": "66f1234567890abcdef99999"
}
```

**Sample Response (`201 Created`):**
```json
{
  "success": true,
  "data": {
    "message": "Email retry queued",
    "data": {
      "reviewProgressId": "66f1234567890abcdef99999",
      "status": "EMAIL_QUEUED"
    }
  },
  "timestamp": "2026-12-02T11:35:00.000Z"
}
```

---

### 11.12 Admin Report: Conducted Reviews

Returns COE-level summary metrics and per-review submission/score stats for all conducted reviews (at least one submission).

- **Endpoint:** `GET /api/v1/mentor/report/conducted-reviews`
- **Roles:** `super_admin`, `coe_admin`, `coe_report_admin`, `coe_report_viewer`

**Query Parameters:**
| Parameter | Type | Required | Description |
|---|---|---|---|
| `coe_id` | `number` | **Yes** | COE Center ID |
| `semester` | `string` | No | Filter by semester |
| `enrolment_year` (`enrollment_year`, `enrolmentYear`) | `number` | No | Filter by enrolment year |
| `passout_year` (`passoutYear`) | `number` | No | Filter by passout year |
| `review_name` (`reviewName`) | `string` | No | Partial match on review name |
| `review_title` (`reviewTitle`) | `string` | No | Partial match on review title |
| `page` | `number` | No | Page number |
| `limit` | `number` | No | Items per page |
| `sort` | `string` | No | `latest` or `oldest` |

**Sample Request:**
```http
GET /api/v1/mentor/report/conducted-reviews?coe_id=1&page=1&limit=10&sort=latest HTTP/1.1
Authorization: Bearer <admin_jwt_token>
```

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "summary": {
      "totalLearners": 120,
      "totalLearnersGivenReview": 98,
      "totalConductedReviews": 4,
      "totalReviews": 250,
      "averageReviews": 62.5,
      "averageScore": 3.85,
      "maxScore": 4.9,
      "maxReviews": 98
    },
    "conductedReviews": [
      {
        "reviewId": "66f1234567890abcdef12345",
        "reviewName": "Java-02DEC26-100000-01",
        "reviewTitle": "Java Core & OOP",
        "reviewDate": "2026-12-02T08:00:00.000Z",
        "totalLearners": 120,
        "totalLearnersGivenReview": 98,
        "totalReviewsTaken": 98,
        "avgScore": 3.92,
        "maxScore": 4.9,
        "completed": 90,
        "inProgress": 8
      }
    ],
    "total": 4,
    "page": 1,
    "limit": 10
  },
  "timestamp": "2026-12-02T11:40:00.000Z"
}
```

---

### 11.13 Admin Report: Lab-Wise Stats for a Review

Returns per-lab breakdown (`avgScore`, `maxScore`, `completed`, `inProgress`) for a single conducted review inside a COE.

- **Endpoint:** `GET /api/v1/mentor/report/conducted-reviews/:reviewId/lab-stats`
- **Roles:** `super_admin`, `coe_admin`, `coe_report_admin`, `coe_report_viewer`

**Query Parameters:** `coe_id` (**Required**), `semester`, `enrolment_year` (`enrollment_year`, `enrolmentYear`), `passout_year` (`passoutYear`).

**Sample Request:**
```http
GET /api/v1/mentor/report/conducted-reviews/66f1234567890abcdef12345/lab-stats?coe_id=1 HTTP/1.1
Authorization: Bearer <admin_jwt_token>
```

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "reviewId": "66f1234567890abcdef12345",
    "reviewName": "Java-02DEC26-100000-01",
    "reviewTitle": "Java Core & OOP",
    "labs": [
      {
        "labId": 12,
        "labName": "Lab A",
        "totalLearners": 40,
        "totalReviews": 39,
        "avgScore": 4.05,
        "maxScore": 4.9,
        "completed": 37,
        "inProgress": 2
      }
    ]
  },
  "timestamp": "2026-12-02T11:42:00.000Z"
}
```

---

### 11.14 Get Master Reviews Dropdown

Returns master reviews for dropdown filters, optionally scoped to master reviews with submissions in a COE/semester/cohort.

- **Endpoint:** `GET /api/v1/mentor/master-reviews`
- **Roles:** `super_admin`, `coe_admin`, `coe_report_admin`, `coe_report_viewer`, `mentor`

**Query Parameters:** `coe_id`, `semester`, `enrolment_year` / `enrollment_year` / `enrolmentYear`, `passout_year` / `passoutYear` (all optional).

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "masterReviews": [
      {
        "_id": "66e000000000000000000001",
        "master_review_name": "Java Fundamentals Master Review",
        "master_review_description": "Core Java concepts and coding evaluation",
        "master_review_created_at": "2026-11-01T00:00:00.000Z",
        "master_review_updated_at": "2026-11-01T00:00:00.000Z"
      }
    ]
  },
  "timestamp": "2026-12-02T11:45:00.000Z"
}
```

---

### 11.15 Conducted Reviews Grouped by Master Review

Returns conducted reviews aggregated and grouped under their parent Master Reviews.

- **Endpoint:** `GET /api/v1/mentor/master-reviews/conducted-reviews`
- **Roles:** `super_admin`, `coe_admin`, `coe_report_admin`, `coe_report_viewer`, `mentor`

**Query Parameters:** `coe_id` (**Required**), `master_review_id` (`masterReviewId`), `semester`, `enrolment_year` (`enrollment_year`, `enrolmentYear`), `passout_year` (`passoutYear`), `review_name` (`reviewName`), `review_title` (`reviewTitle`), `page`, `limit`, `sort` (`latest` | `oldest`).

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "summary": {
      "totalLearners": 120,
      "totalLearnersGivenReview": 98,
      "totalConductedReviews": 2,
      "totalReviews": 196,
      "averageReviews": 98,
      "averageScore": 3.9,
      "maxScore": 4.9,
      "maxReviews": 98
    },
    "masterReviews": [
      {
        "masterReviewId": "66e000000000000000000001",
        "masterReviewName": "Java Fundamentals Master Review",
        "masterReviewDescription": "Core Java concepts and coding evaluation",
        "totalLearners": 120,
        "totalLearnersGivenReview": 98,
        "totalReviewsTaken": 98,
        "avgScore": 3.95,
        "maxScore": 4.9,
        "completed": 92,
        "inProgress": 6,
        "reviews": [
          {
            "reviewId": "66f1234567890abcdef12345",
            "reviewName": "Java-02DEC26-100000-01",
            "reviewTitle": "Java Core & OOP",
            "reviewDate": "2026-12-02T08:00:00.000Z",
            "totalLearners": 120,
            "totalLearnersGivenReview": 98,
            "totalReviewsTaken": 98,
            "avgScore": 3.95,
            "maxScore": 4.9,
            "completed": 92,
            "inProgress": 6
          }
        ]
      }
    ],
    "total": 2
  },
  "timestamp": "2026-12-02T11:46:00.000Z"
}
```

---

### 11.16 Get Conducted Reviews by Master Review Path Param

Backwards-compatible alias of [11.15](#1115-conducted-reviews-grouped-by-master-review) taking `masterReviewId` as a path parameter.

- **Endpoint:** `GET /api/v1/mentor/master-reviews/:masterReviewId/conducted-reviews`
- **Roles:** `super_admin`, `coe_admin`, `coe_report_admin`, `coe_report_viewer`, `mentor`
- **Query Parameters:** Same as [11.15](#1115-conducted-reviews-grouped-by-master-review) (excluding `master_review_id`).

---

### 11.17 Get Semesters for Master Reviews Filter

Returns distinct semesters within a COE where learners have submitted at least one review linked to a Master Review.

- **Endpoint:** `GET /api/v1/mentor/master-reviews/semesters`
- **Roles:** `super_admin`, `coe_admin`, `coe_report_admin`, `coe_report_viewer`, `mentor`

**Query Parameters:** `coe_id` (`coeId`, **Required**), `master_review_id` (`masterReviewId`), `enrolment_year` (`enrollment_year`, `enrolmentYear`), `passout_year` (`passoutYear`).

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "semesters": [
      { "semester": 6, "label": "Semester 6" },
      { "semester": 7, "label": "Semester 7" }
    ],
    "rawSemesters": [6, 7]
  },
  "timestamp": "2026-12-02T11:47:00.000Z"
}
```

---

### 11.18 Master Review Lab-Wise Stats

Returns per-lab breakdown aggregated across all child reviews belonging to `:masterReviewId`.

- **Endpoint:** `GET /api/v1/mentor/master-reviews/:masterReviewId/lab-stats`
- **Roles:** `super_admin`, `coe_admin`, `coe_report_admin`, `coe_report_viewer`

**Query Parameters:** `coe_id` (**Required**), `semester`, `enrolment_year` (`enrollment_year`, `enrolmentYear`), `passout_year` (`passoutYear`).

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "masterReviewId": "66e000000000000000000001",
    "masterReviewName": "Java Fundamentals Master Review",
    "masterReviewDescription": "Core Java concepts and coding evaluation",
    "labs": [
      {
        "labId": 12,
        "labName": "Lab A",
        "totalLearners": 40,
        "totalReviews": 39,
        "avgScore": 4.05,
        "maxScore": 4.9,
        "completed": 37,
        "inProgress": 2
      }
    ]
  },
  "timestamp": "2026-12-02T11:48:00.000Z"
}
```

---

## 12. Review Progress Admin Operations

### 12.1 Unsubmit a Student's Review (Admin)

Reopens a submitted review by student email: clears `submittedAt` and section submission timestamps, sets `status = REVIEW_PENDING`, deletes generated evaluations/grading records, and **preserves** all saved quiz/coding/technical answers. Cannot unsubmit reviews already verified (`VERIFICATION_PENDING`, `COMPLETED`, or email states).

- **Endpoint:** `POST /api/v1/review-progress/unsubmit`
- **Auth:** JWT Bearer (`super_admin`, `coe_admin`)

**Request Body:**
| Field | Type | Required | Description |
|---|---|---|---|
| `email` | `string (email)` | Yes | Student's email address |
| `reviewId` | `string (MongoId)` | No | Specific review ID; if omitted, uses the student's latest submitted review |

**Sample Request:**
```json
{
  "email": "learner@example.com",
  "reviewId": "66f1234567890abcdef12345"
}
```

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "success": true,
    "message": "Review unsubmitted successfully",
    "data": {
      "reviewProgressId": "66f1234567890abcdef99999",
      "learnerId": 6087,
      "email": "learner@example.com",
      "reviewId": "66f1234567890abcdef12345",
      "previousStatus": "LC_PENDING",
      "status": "REVIEW_PENDING"
    }
  },
  "timestamp": "2026-12-02T11:50:00.000Z"
}
```

---

### 12.2 Trigger Auto-Submit for Previous-Day Time-Limit Reviews (Admin)

Manually triggers the overdue time-limit auto-submission job for pending reviews from previous days (before 00:00 AM today in `Asia/Kolkata`).

- **Endpoint:** `POST /api/v1/review-progress/admin/auto-submit-time-limit`
- **Auth:** JWT Bearer (`super_admin`, `coe_admin`)

**Sample Request:**
```http
POST /api/v1/review-progress/admin/auto-submit-time-limit HTTP/1.1
Authorization: Bearer <admin_jwt_token>
```

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "success": true,
    "message": "Time-limit auto-submit executed successfully",
    "data": {
      "total": 4,
      "success": 4,
      "failed": 0
    }
  },
  "timestamp": "2026-12-02T11:55:00.000Z"
}
```

---

## 13. Internal Content-AI Sync & Activity APIs

> All endpoints in this section require `x-api-key: <INTERNAL_API_KEY>` (`ApiKeyGuard`) and are `@Public()` to JWT.

### 13.1 Sync Review from Content AI

Idempotently upserts a review snapshot and its quiz, coding, and technical questions into ReviewAI DB.

- **Endpoint:** `POST /api/v1/internal/reviews/sync`
- **Auth:** `x-api-key`

**Sample Request:**
```json
{
  "id": "66f1234567890abcdef12345",
  "title": "Java Core & OOP",
  "reviewName": "Java-02DEC26-100000-01",
  "level": "Intermediate",
  "answerType": "text",
  "description": "Assess OOP and Java collections.",
  "languages": "Java",
  "startDateTime": "2026-12-02T09:00:00.000Z",
  "endDateTime": "2026-12-02T12:00:00.000Z",
  "totalTimeLimitMs": 3600000,
  "shuffleQuestionsPerUser": true,
  "allowRetake": false,
  "markAttendance": 0,
  "masterReviewId": "66e000000000000000000001",
  "quizQuestions": [
    {
      "contentAiQuizQuestionId": "q-1",
      "type": "MCQ",
      "question": "Which keyword prevents method overriding in Java?",
      "options": ["static", "final", "private", "abstract"],
      "validOptions": ["final"],
      "explanation": "A final method cannot be overridden by subclasses.",
      "difficulty": "basic"
    }
  ],
  "codingQuestions": [
    {
      "contentAiCodingQuestionId": "c-1",
      "difficulty": "intermediate",
      "title": "Two Sum",
      "codingProblem": "Given an array of integers nums and an integer target...",
      "codingInstructions": "Read from stdin.",
      "starterCode": "public class Main {}",
      "topics": ["Arrays", "HashMap"]
    }
  ],
  "technicalQuestions": [
    {
      "contentAiTechnicalQuestionId": "t-1",
      "difficulty": "intermediate",
      "conceptQuestion": "Explain Dependency Injection and its benefits in NestJS."
    }
  ]
}
```

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "success": true,
    "reviewId": "66f1234567890abcdef12345"
  },
  "timestamp": "2026-12-02T08:00:00.000Z"
}
```

---

### 13.2 Check Learner Activity Before Deletion

Checks `review_progress` and `practice_progress` to verify if any learner has started any of the given reviews or practices.

- **Endpoint:** `POST /api/v1/internal/reviews/activity/check-started`
- **Auth:** `x-api-key`

**Sample Request:**
```json
{
  "reviewIds": ["66f1234567890abcdef12345"],
  "practiceIds": ["66f1234567890abcdef12346"]
}
```

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "hasStarted": true,
    "startedReviewIds": ["66f1234567890abcdef12345"],
    "startedPracticeIds": []
  },
  "timestamp": "2026-12-02T08:05:00.000Z"
}
```

---

### 13.3 Update Review Metadata

Updates fields on an existing review snapshot. Note: if `masterReviewId` is already assigned, attempting to change it returns `409 Conflict`.

- **Endpoint:** `PATCH /api/v1/internal/reviews/:reviewId`
- **Auth:** `x-api-key`

**Sample Request:**
```json
{
  "title": "Java Core & OOP (Updated)",
  "markAttendance": 1,
  "endDateTime": "2026-12-02T14:00:00.000Z"
}
```

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "success": true,
    "message": "Review updated successfully",
    "data": {
      "id": "66f1234567890abcdef12345",
      "title": "Java Core & OOP (Updated)",
      "markAttendance": 1,
      "endDateTime": "2026-12-02T14:00:00.000Z"
    }
  },
  "timestamp": "2026-12-02T08:10:00.000Z"
}
```

---

### 13.4 Cascading Delete Review

Deletes a review and all of its quiz, coding, and technical sections/questions. Rejects with `409 Conflict` if any learner has started the review.

- **Endpoint:** `DELETE /api/v1/internal/reviews/:reviewId`
- **Auth:** `x-api-key`

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "success": true,
    "reviewId": "66f1234567890abcdef12345"
  },
  "timestamp": "2026-12-02T08:12:00.000Z"
}
```

---

### 13.5 Sync Master Review from Content AI

Idempotently upserts a Master Review snapshot from Content AI.

- **Endpoint:** `POST /api/v1/internal/master-reviews/sync`
- **Auth:** `x-api-key`

**Sample Request:**
```json
{
  "id": "66e000000000000000000001",
  "title": "Java Fundamentals Master Review",
  "description": "Core Java concepts and coding evaluation",
  "stageId": "stage-01",
  "createdBy": 101,
  "updatedBy": 101
}
```

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "success": true,
    "masterReviewId": "66e000000000000000000001"
  },
  "timestamp": "2026-12-02T08:00:00.000Z"
}
```

---

### 13.6 Delete Master Review

Deletes a master review if no child reviews are linked to it (returns `409 Conflict` otherwise).

- **Endpoint:** `DELETE /api/v1/internal/master-reviews/:masterReviewId`
- **Auth:** `x-api-key`

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "success": true,
    "masterReviewId": "66e000000000000000000001"
  },
  "timestamp": "2026-12-02T08:15:00.000Z"
}
```

---

## 14. Utility & Dev-Only Endpoints

### 14.1 Send Test Email

Sends a sample feedback email using hardcoded test scores (for SMTP verification).

- **Endpoint:** `POST /api/v1/email/test`
- **Auth:** Public

**Sample Request:**
```json
{
  "email": "xyz@example.com",
  "learnerName": "Akshay"
}
```

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "data": {
    "success": true,
    "messageId": "<abc123@smtp.example.com>"
  },
  "timestamp": "2026-12-02T12:00:00.000Z"
}
```

---

### 14.2 Trigger E2E Load Test Simulation (Non-Production Only)

Triggers a background E2E load test simulating learners (`initProgress → quiz → technical → coding → submitReview`). `LoadTestModule` is not registered when `NODE_ENV=production`.

- **Endpoint:** `POST /api/v1/internal/load-test/run`
- **Auth:** `x-api-key`

**Request Body (`TriggerLoadTestDto`):**
| Field | Type | Required | Range | Description |
|---|---|---|---|---|
| `testCount` | `number` | No | `1`–`500` | Number of simulated learners (defaults to `E2E_LOAD_TEST_COUNT` or `10`) |

**Sample Request:**
```json
{
  "testCount": 10
}
```

**Sample Response (`202 Accepted`):**
```json
{
  "success": true,
  "data": {
    "started": true,
    "testCount": 10,
    "message": "Simulation running in background. Check server logs for progress."
  },
  "timestamp": "2026-12-02T12:05:00.000Z"
}
```
