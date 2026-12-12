# QA Guide: Automated Learnability (L) Score Calculation & End-to-End Flow

## 1. Overview

Previously, both **Learnability (L)** and **Communicability (C)** scores were only populated when a mentor manually uploaded the LC CSV.

With this feature:
- A COE-level boolean flag **`is_lc_automated`** (in the **Attendance Service** `ejet_coe_centers` table) controls whether LC is manual or automated.
- **When `is_lc_automated = false` (default):** Existing manual CSV upload flow and manual L calculation remain unchanged.
- **When `is_lc_automated = true`:** **Learnability (L)** is calculated automatically by ReviewAI after a learner's review evaluation finishes, using live Attendance + Lab Practice + Self Practice data.
- **Interim Note (Before C Automation):** Communicability (C) automation is planned for a later phase. Until C is automated, `ReviewProgress.status` stays in **`LC_PENDING`** after evaluation so mentors can still upload C via CSV **without overwriting** the automated L score.

---

## 2. Automated Learnability (L) Calculation

### 2.1 Formula & Weightage

$$\text{L\%} = (0.40 \times \text{Attendance\%}) + (0.30 \times \text{Lab Practice\%}) + (0.30 \times \text{Self Practice\%})$$

In ReviewAI's TLC scoring model (`5.00` grand total = `Tech Excellence 2.00` + `Learnability 2.00` + `Communicability 1.00`), Automated L is scaled to a maximum of **`2.00`**:

| Component | Weight | Max Score (out of 2.00) | Source | Percentage Formula | Scaled Score Formula |
| :--- | :---: | :---: | :--- | :--- | :--- |
| **Attendance (`A`)** | **40%** | **`0.80`** | Attendance Service (`GET /api/v1/internal/learners/:learnerId/attendance-summary`) | $\dfrac{\text{Classes Attended by Learner}}{\text{Total Distinct Class Days in Lab}} \times 100$ | $\left(\dfrac{\text{A\%}}{100}\right) \times 0.80$ |
| **Lab Practice (`LP`)** | **30%** | **`0.60`** | ReviewAI `practice_progress` + `practices` (`practice_type = 'lab'`) | $\dfrac{\text{Completed}}{\text{Completed} + \text{In-Progress (> 1 day)}} \times 100$ | $\left(\dfrac{\text{LP\%}}{100}\right) \times 0.60$ |
| **Self Practice (`SP`)** | **30%** | **`0.60`** | ReviewAI `practice_progress` + `practices` (`practice_type = 'self'`) | $\dfrac{\text{Completed}}{\text{Completed} + \text{In-Progress (> 1 day)}} \times 100$ | $\left(\dfrac{\text{SP\%}}{100}\right) \times 0.60$ |
| **Total Automated L** | **100%** | **`2.00`** | Stored in `tlc_scores` | $0.40(A\%) + 0.30(LP\%) + 0.30(SP\%)$ | `attendance + lab_practice + self_practice` |

> [!NOTE]
> - All percentages are clamped to `[0, 100]` and rounded to 2 decimal places.
> - If a denominator is `0` (e.g., `0` classes held in lab, or `0` completed and `0` stale in-progress practices), that component's percentage is `0%`.
> - `resilience` and `plagiarism` are **not** used in Automated L (they remain part of manual CSV upload only).

---

### 2.2 Practice Completion Rules (`LP%` and `SP%`)

Practices are separated by `practices.practice_type` (`'lab'` vs `'self'`, defaulting to `'self'`). For each bucket independently:

| `practice_progress.status` | Elapsed Time (`now - (started_at ?? created_at)`) | Counted in Numerator? | Counted in Denominator? | Behavior |
| :--- | :--- | :---: | :---: | :--- |
| `COMPLETED` | Any | Yes | Yes | Full credit for completed practice. |
| `IN_PROGRESS` | `<= 24 hours` (1 day or less) | No | **No** | Grace period — newly started practices do not penalize the learner. |
| `IN_PROGRESS` | `> 24 hours` (more than 1 day) | No | **Yes** | Stale unfinished practice lowers the completion percentage. |
| `NOT_STARTED` / `EVALUATION_PENDING` / `EVALUATION_FAILED` | Any | No | No | Excluded from both numerator and denominator. |

---

### 2.3 Worked Example

Suppose a learner has:
- **Attendance:** Attended `15` out of `20` class days in their lab → `75%`
- **Lab Practices (`practice_type = 'lab'`):**
  - `1` `COMPLETED`
  - `1` `IN_PROGRESS` started `3 days ago` (`> 24h`)
  - `1` `IN_PROGRESS` started `2 hours ago` (`<= 24h`, excluded)
- **Self Practices (`practice_type = 'self'`):**
  - `2` `COMPLETED`
  - `0` `IN_PROGRESS` `> 24h`

| Component | Percentage Calculation | Score Calculation | Result |
| :--- | :--- | :--- | :---: |
| **Attendance (`A`)** | $(15 / 20) \times 100 = 75\%$ | $(75 / 100) \times 0.80$ | **`0.60`** |
| **Lab Practice (`LP`)** | $1 / (1 + 1) \times 100 = 50\%$ | $(50 / 100) \times 0.60$ | **`0.30`** |
| **Self Practice (`SP`)** | $2 / (2 + 0) \times 100 = 100\%$ | $(100 / 100) \times 0.60$ | **`0.60`** |
| **Total Automated L** | — | $0.60 + 0.30 + 0.60$ | **`1.50 / 2.00`** |

---

## 3. End-to-End Flow (From Attendance Service Toggle to ReviewAI)

```mermaid
flowchart TD
    A["1. Super Admin toggles is_lc_automated on COE in Attendance Service"] --> B["2. Learner completes a Review in ReviewAI"]
    B --> C["3. All sections finish grading -> EvaluationsService.markGradingReady()"]
    C --> D["4. Tech Excellence (T) computed & saved to tlc_scores"]
    D --> E["5. ReviewAI calls Attendance Service POST /api/v1/internal/learners/batch-info"]
    E --> F{"skip_lc_learners enabled?"}
    F -- Yes --> G["Upsert 0 LC, move to EMAIL_QUEUED (existing skip behavior)"]
    F -- No --> H{"is_lc_automated === true?"}
    H -- "false" --> I["Status -> LC_PENDING. Mentor uploads CSV (manual L + C)"]
    H -- "true" --> J["ReviewAI fetches Attendance % + computes LP% & SP%"]
    J --> K["Save Automated L to tlc_scores (is_l_automated: true), Status -> LC_PENDING"]
    K --> L["Mentor uploads LC CSV for C scores"]
    L --> M["ReviewAI preserves Automated L, saves CSV C scores, recomputes overall_score, Status -> VERIFICATION_PENDING"]
```

### Step-by-Step Walkthrough

1. **Toggle `is_lc_automated` in Attendance Service**
   - Super Admin enables/disables automation on a COE via:
     - `PATCH /api/v1/coes/:id/toggle-lc-automated` (toggles `is_lc_automated` between `true` and `false` on `ejet_coe_centers`), or
     - `PUT /api/v1/coes/:id` with `{ "is_lc_automated": true }`.
2. **Learner Submits a Review in ReviewAI**
   - ReviewAI grades Quiz, Technical, and Coding sections.
   - Once all sections reach `ready`, `EvaluationsService.markGradingReady()` runs:
     - Computes and stores **Tech Excellence (T)** in `tlc_scores`.
     - Calls Attendance Service `POST /api/v1/internal/learners/batch-info` which returns `isLcAutomated` / `is_lc_automated` from the learner's COE.
3. **Automated L Execution (when `is_lc_automated = true` and learner is not in `skip_lc_learners`)**
   - ReviewAI calls Attendance Service `GET /api/v1/internal/learners/:learnerId/attendance-summary` to get cumulative `attendancePercentage`.
   - ReviewAI queries the learner's `practice_progress` + `practices` to compute `labPracticePct` and `selfPracticePct`.
   - ReviewAI saves the scores into `tlc_scores`:
     - `attendance` (`0`–`0.80`)
     - `lab_practice` (`0`–`0.60`)
     - `self_practice` (`0`–`0.60`)
     - `practice_submission` (`lab_practice + self_practice`, `0`–`1.20`)
     - `is_l_automated: true`
     - `attendance_pct`, `lab_practice_pct`, `self_practice_pct` (raw % audit fields)
   - `ReviewProgress.status` transitions to **`LC_PENDING`**.
4. **Interim CSV Upload for Communicability (C)**
   - When the mentor uploads the LC CSV via `POST /api/v1/mentor/lc-scores/upload`:
     - If the learner's COE has `is_lc_automated = true`:
       - Automated L fields (`attendance`, `practice_submission`, `lab_practice`, `self_practice`, `is_l_automated`) are **preserved** (CSV's L columns are ignored).
       - If automated L wasn't computed yet for that record, it is computed first.
       - CSV's C columns (`comprehension`, `verbal_communication`, `written_communication`, `remarks`) are saved.
       - `overall_score` is recomputed as `Tech Excellence + Automated L + Uploaded C`.
       - `ReviewProgress.status` moves from `LC_PENDING` to **`VERIFICATION_PENDING`**.
     - If the learner's COE has `is_lc_automated = false`:
       - Existing manual L + C CSV behavior is used.
5. **TLC Score Retrieval (`GET /api/v1/tlc` and `GET /api/v1/tlc/details`)**
   - `GET /api/v1/tlc/details?learnerId=<id>&reviewId=<id>` returns:
     - When `isLAutomated = true`: `learnability.isAutomated: true` with `attendance` (`max: 0.8`, `percentage`), `labPractice` (`max: 0.6`, `percentage`), `selfPractice` (`max: 0.6`, `percentage`), `total: 2`, `obtained`.
     - When `isLAutomated = false`: `learnability.isAutomated: false` with `attendance` (`max: 1.0`), `practiceSubmission` (`max: 1.0`), `resilience` (`max: 0`), `plagiarism` (`max: 0`).

---

## 4. QA Test Checklist

| Test Case ID | Scenario | Expected Result |
| :--- | :--- | :--- |
| **TC-01** | Toggle `is_lc_automated = true` on COE, call `POST /api/v1/internal/learners/batch-info` | Response includes `"isLcAutomated": true` and `"is_lc_automated": true` for learners in that COE. |
| **TC-02** | Call `GET /api/v1/internal/learners/:learnerId/attendance-summary` | Returns HTTP `200` with `classesAttended`, `totalClasses`, and `attendancePercentage` matching the learner's lab attendance. |
| **TC-03** | Complete a review for a learner with `is_lc_automated = true` (0 practices, 0% attendance) | `tlc_scores` has `is_l_automated: true`, `attendance: 0`, `lab_practice: 0`, `self_practice: 0`, `practice_submission: 0`; `ReviewProgress.status` = `LC_PENDING`. |
| **TC-04** | Complete a review with known Attendance %, `COMPLETED` practices, and `IN_PROGRESS` practices (`<= 24h` vs `> 24h`) | `<= 24h` in-progress practices are excluded from denominator; `> 24h` in-progress practices are included; `attendance`, `lab_practice`, `self_practice` match `0.8`, `0.6`, `0.6` scaling. |
| **TC-05** | Upload LC CSV for a learner in an `is_lc_automated = true` COE | Automated L fields in `tlc_scores` are **not** overwritten by CSV L columns; C scores are saved; `overall_score = T + Auto L + CSV C`; status moves to `VERIFICATION_PENDING`. |
| **TC-06** | Toggle `is_lc_automated = false` on COE, complete review, and upload LC CSV | `tlc_scores.is_l_automated` is `false`; automated L is **not** calculated; CSV L + C values are saved as before. |
| **TC-07** | Learner is in `skip_lc_learners` while `is_lc_automated = true` | `skip_lc_learners` takes precedence: LC is set to `0` and status moves to `EMAIL_QUEUED`. |
| **TC-08** | Call `GET /api/v1/tlc/details` for automated vs manual learner | Automated returns `isAutomated: true` with `attendance (0.8)`, `labPractice (0.6)`, `selfPractice (0.6)`; Manual returns `isAutomated: false` with `attendance (1.0)`, `practiceSubmission (1.0)`. |
