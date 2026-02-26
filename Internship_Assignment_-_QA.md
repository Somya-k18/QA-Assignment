# **QA / Testing Engineer Assignment (No Code, Test Strategy Focus)**

## **Evaluation Criteria**

* Test plan quality (coverage, priorities, risk-based thinking)
* Edge cases and negative testing depth
* Test data strategy (PII-safe, reproducible datasets)
* Automation approach (what/where to automate, tooling choice)
* API + UI testing strategy (contracts, mocks, stubs)
* Performance + reliability testing for async jobs
* Security testing basics (auth, access control, safe downloads)
* Debuggability (logs, repro steps, bug reports quality)

---

## **Problem 1: Video-to-Notes Platform (QA Plan)**

**Goal:** Upload video → async job → outputs: transcript, **Summary.md**, highlights with timestamps, clip/screenshot references. [READ MORE ABOUT THE PROJECT](./Video-summary-platform.md)

**Your solution must include**

* **Test plan (high level):** smoke, functional, regression, exploratory
* **Critical test cases:** upload, job lifecycle, retry, partial outputs, download artifacts
* **Edge cases:** large file, unsupported format, network drop mid-upload, duplicate submit, stuck job, timeout from AI service
* **Validation:** highlights timestamps format, markdown rendering, ordering, missing sections
* **Automation scope:** what to automate (API job flows, UI status, downloads), what stays manual
* **Observability needs:** what logs/ids QA needs to debug failures

**Your Solution for problem 1:**
# Video-to-Notes Platform -QA Test Strategy
**Author:** Somya Khandelwal
---

# 1. System Overview

The platform allows users to upload large video files (200MB+, 3–4 hours).
After processing, it produces:

* `Summary.md` (structured markdown summary)
* Highlight video clips
* Screenshots linked to highlights
* Organized output folder per video

Processing happens asynchronously and supports batch execution.

---

# 2. Workflow Understanding

## End-to-End Flow

1. Upload video
2. System creates asynchronous job (returns Job ID)
3. Background worker processes video:
   * Transcript generation (AI service)
   * Summary creation
   * Highlight detection
   * Clip and screenshot generation
4. Output files stored in structured folder
5. User downloads summary package

Focus of testing: job lifecycle and output correctness.

---

# 3. Risk Analysis & Prioritization

| Risk                              | Impact   | Likelihood | Priority | Reason                      |
| --------------------------------- | -------- | ---------- | -------- | --------------------------- |
| Job stuck or incorrect state      | High     | High       | P0       | Core workflow failure       |
| Incomplete output marked complete | High     | Medium     | P0       | Users may get wrong results |
| Unauthorized access               | Critical | Low        | P0       | Security breach risk        |
| Large file upload failure         | High     | Medium     | P1       | Core system feature         |
| Timestamp mismatch                | High     | Medium     | P1       | Highlight accuracy affected |
| Markdown formatting issue         | Low      | Medium     | P3       | Cosmetic                    |

Focus: job lifecycle reliability, output accuracy, and basic security.

---

# 4. Test Plan Overview

## 4.1 Smoke Testing (Every Build)

| Scenario         | Expected Result                                   |
| ---------------- | ------------------------------------------------- |
| Upload valid MP4 | Job ID generated                                  |
| Check job status | Status transitions queued → processing → complete |
| Job completes    | Summary.md, clips/, screenshots/ created          |
| Download package | Correct folder structure                          |

Failure in smoke blocks release.

---

## 4.2 Functional Testing

| Test ID | Description            | Steps                                 | Expected Result                                  | Priority |
| ------- | ---------------------- | ------------------------------------- | ------------------------------------------------ | -------- |
| TC-001  | Upload & Job Creation  | Upload 200MB MP4 → Check status       | JobId returned; status moves queued → processing | Critical |
| TC-002  | Job Completion         | Wait until complete → Download        | Summary.md, clips/, screenshots/ exist           | Critical |
| TC-003  | Batch Processing       | Upload 5 videos                       | 5 separate output folders created                | High     |
| TC-004  | Retry Handling         | Simulate AI timeout                   | Retry triggered; job resumes                     | High     |
| TC-005  | Timestamp Validation   | Compare Summary timestamps with clips | Timestamps valid and within video duration       | High     |
| TC-006  | Folder Structure Check | Inspect output folder                 | Required files and folders present               | High     |

---

# 5. Edge Case & Negative Testing

| Scenario                   | Expected Outcome                       |
| -------------------------- | -------------------------------------- |
| Network drop during upload | Upload fails safely; no incomplete job |
| Worker crash               | Job retried or clearly marked failed   |
| AI timeout                 | Retry triggered (limited attempts)     |
| Duplicate submission       | No overwrite or data corruption        |
| Empty input folder         | Clear system message                   |
| Invalid timestamp          | Job validation fails                   |

Goal: system handles unexpected scenarios gracefully.

---

# 6. Output Validation

**Folder Structure:**

```
output/
  <video_name>/
    Summary.md
    clips/
    screenshots/
```

**Checks:**

* Required folders exist
* No missing files
* No mixing between jobs

**Timestamps:**

* Format: HH:MM:SS
* Within video duration
* Sequential
* Clip aligned within ±5 seconds

**Markdown:**

* Metadata (filename, duration, processed date)
* Summary, highlights, action items
* Asset links
* Fail test if sections missing or broken

---

# 7. Test Data Strategy

**Principles:**

* PII-safe (no real user data)
* Reproducible and consistent
* Deterministic validation

**Data Types:**

| Type              | Purpose              |
| ----------------- | -------------------- |
| 200MB valid video | Happy path           |
| 4GB large file    | Stress testing       |
| Corrupted video   | Error handling       |
| 0-second video    | Edge case            |
| Batch folder      | Multi-job validation |

Manifest tracks filename, size, duration, expected result for regression consistency.

---

# 8. Automation & Manual Testing

**Automation (Focus):**

* API: upload → status → download (Postman/Newman)
* Folder & file verification
* Timestamp alignment check

**UI Automation (Limited):**

* Upload
* Status visibility
* Download button

**Manual Testing:**

* AI summary quality
* Screenshot correctness
* UX & exploratory testing

---

# 9. Performance & Stability

**Load Testing:**

* Scenario: 10 concurrent uploads
* Metrics: processing time, queue delay, memory & disk usage

**Stability Testing:**

* Repeated batch runs
* Observe crashes, retries, and failures

Goal: ensure platform remains stable under repeated use.

---

# 10. Security

* Unauthorized requests → 401
* Expired tokens rejected
* Users cannot access others’ jobs
* Direct file URLs require authentication
* File paths sanitized

---

# 11. Logging & Traceability

Essential fields for QA:

* jobId
* Current stage
* Retry count
* Error message

Helps track job issues across services.

---

# 12. Regression Strategy

Covers:

* Happy path upload
* Retry logic
* Large files & batch processing
* Timestamp and authorization checks

Executed before release or after changes.

---

# 13. CI Pipeline

* Smoke tests (fast) → Functional tests → Performance tests (scheduled)
* Smoke test failures block deployment

---

# 14. Sample Test Cases

| Test ID | Scenario               | Steps                                  | Expected Result                                                   | Priority |
| ------- | ---------------------- | -------------------------------------- | ----------------------------------------------------------------- | -------- |
| TC-001  | Upload valid video     | Upload 200MB MP4                       | Job ID returned; status queued → processing                       | Critical |
| TC-002  | Job completion         | Wait until job completes → Download    | Summary.md, clips/, screenshots/ exist                            | Critical |
| TC-003  | Batch upload           | Upload 5 videos                        | 5 separate output folders created                                 | High     |
| TC-004  | Retry handling         | Simulate AI timeout → Trigger retry    | Job resumes; retry count increments                               | High     |
| TC-005  | Timestamp alignment    | Compare Summary.md timestamps vs clips | Timestamps valid ±5s                                              | High     |
| TC-006  | Folder structure       | Inspect output folder                  | Summary.md, clips/, screenshots/ present                          | High     |
| TC-007  | Network interruption   | Disconnect during upload               | Upload fails safely; no orphan job                                | Medium   |
| TC-008  | Duplicate submission   | Upload same file twice                 | Separate job IDs; no overwrite                                    | Medium   |
| TC-009  | Empty input folder     | Upload empty folder                    | Clear message “No videos found”                                   | Low      |
| TC-010  | Markdown content check | Open Summary.md                        | Contains metadata, summary, highlights, action items, asset links | High     |

---

# 15. Conclusion

This QA plan ensures:

1. Correct job lifecycle
2. Accurate outputs (summary, highlights, assets)
3. Graceful failure handling
4. Secure access control

Goal: reliable, repeatable, and secure video summary generation with a stable platform.

---
## **Problem 2: LinkedIn Automation Platform (QA Plan)**

**Goal:** Connect LinkedIn → persona → drafts → approve → schedule → auto post + audit logs. [READ MORE ABOUT THE PROJECT](./linkedin-automation.md)

**Your solution must include**

* **OAuth tests:** connect, denied consent, expired token, refresh token failure, revoked access
* **Scheduling tests:** timezone correctness, daylight savings edge, duplicate schedules, missed runs, retry behavior
* **Posting tests:** rate limits, API errors, content validation, double post prevention
* **Auditability:** PostLog correctness (attempts, status, error messages)
* **Automation:** API-level scheduling tests + mocked LinkedIn API, UI tests for approval flow

**Your Solution for problem 2:**
# LinkedIn Automation Platform – QA Test Plan
**Author:** Somya Khandelwal

---

# 1. Introduction

This document defines the test strategy, validation scope, and quality assurance approach for the LinkedIn Automation Platform.

The platform enables users to:

1. Configure a persona (tone, voice, content guidelines).
2. Generate three draft variations for a LinkedIn post.
3. Approve one draft for publishing.
4. Publish immediately or schedule for future release.
5. Authenticate securely via LinkedIn OAuth.
6. Maintain an audit log of all actions.

The objective of this QA plan is to validate functional correctness, integration reliability, scheduling accuracy, security compliance, and prevention of duplicate or unintended publishing.

---

# 2. Scope

## 2.1 In Scope

* LinkedIn OAuth authentication flow
* Persona configuration and validation
* Draft generation logic
* Draft approval enforcement
* Post scheduling and timezone handling
* Automatic publishing workflow
* Retry behavior for transient API failures
* Idempotency protection
* Audit logging
* End-to-end workflow validation

## 2.2 Out of Scope

* LinkedIn internal ranking algorithms
* Payment/subscription modules
* Native mobile applications
* Third-party analytics dashboards

---

# 3. Test Objectives

| Objective              | Description                                                  |
| ---------------------- | ------------------------------------------------------------ |
| OAuth Validation       | Ensure secure and reliable LinkedIn authentication           |
| Draft Validation       | Confirm exactly three meaningful variations are generated    |
| Approval Enforcement   | Prevent publishing without explicit approval                 |
| Scheduling Accuracy    | Validate timezone conversion, DST handling, and UTC storage  |
| Publishing Reliability | Ensure posts publish once and handle API failures gracefully |
| Audit Integrity        | Ensure all actions are logged and immutable                  |

---

# 4. Entry & Exit Criteria

## 4.1 Entry Criteria

* Functional requirements approved
* API contracts finalized
* Test environment stable
* OAuth sandbox credentials available
* Test data prepared

## 4.2 Exit Criteria

* All High severity defects resolved
* No open Critical defects
* Regression suite passed
* OAuth and publish workflows validated end-to-end
* Test summary report approved

---

# 5. Test Environment

| Component            | Details                                   |
| -------------------- | ----------------------------------------- |
| Frontend             | React-based Web Application               |
| Backend              | REST API with business logic layer        |
| Database             | PostgreSQL                                |
| External Integration | LinkedIn API (mock + sandbox)             |
| CI/CD                | Automated test execution on pull requests |

Environments:

* Local development
* Staging
* LinkedIn sandbox

---

# 6. Test Strategy

Testing will be executed across multiple levels:

## 6.1 Unit Testing

* Business logic validation
* Token expiration handling
* Time conversion calculations
* Idempotency logic

## 6.2 API Testing

* OAuth endpoints
* Draft generation API
* Scheduling endpoints
* Publish endpoint
* Audit log retrieval

## 6.3 UI Testing

* Persona configuration flow
* Draft selection and approval
* Validation messages
* Scheduling interface
* Status indicators

## 6.4 End-to-End Testing

Full workflow validation:

Persona → Generate Draft → Approve → Schedule/Publish → Verify Audit Log

---

# 7. Functional Test Areas

## 7.1 OAuth Testing

Scenarios:

* Successful connection
* User denies consent
* Expired access token
* Revoked refresh token
* Invalid PKCE verifier

Validation:

* Secure token storage
* Clear error handling
* Forced reconnection when required
* No publishing without valid authentication

---

## 7.2 Draft Generation Testing

Scenarios:

* Exactly three drafts generated
* Content variations are meaningful
* Persona rules enforced
* Unsupported language fallback

Validation:

* Draft count consistency
* No restricted keywords
* Proper fallback messaging

---

## 7.3 Approval Flow Testing

Scenarios:

* Approval mandatory before publishing
* Single draft selection enforced
* Double-click protection
* Button state validation

Validation:

* Only approved draft is published
* Single API call per publish action

---

## 7.4 Scheduling Testing

Scenarios:

* Future scheduling
* Past date rejection
* Timezone conversion
* DST transition handling
* Duplicate scheduling prevention
* Job persistence after system restart

Validation:

* UTC storage internally
* Correct local time execution
* Reliable retry mechanism

---

## 7.5 Publishing Testing

Scenarios:

* Successful publish (201)
* Rate limiting (429) with retry
* Policy violation (400)
* Network timeout
* Idempotency validation

Validation:

* Single post creation
* Retry for transient failures
* Permanent failure marked correctly
* Audit updated accurately

---

## 7.6 Audit Log Testing

Scenarios:

* Log entry on scheduling
* Log update on publishing
* Retry attempt tracking
* Failure reason storage
* Pagination validation
* Log immutability

Validation:

* Accurate status transitions
* Correct attempt counts
* No modification of historical logs

---

# 8. Non-Functional Testing

## 8.1 Performance

* Support at least 50 scheduled posts
* Validate rate limit compliance
* Ensure no duplicate posts under concurrent requests

## 8.2 Security

* CSRF protection validation
* OAuth redirect URI validation
* Tokens not exposed in logs
* Sensitive data encrypted at rest

## 8.3 Reliability

* Retry mechanism validated
* Scheduled jobs resume after restart
* Graceful handling of API downtime

---

# 9. Test Data

## 9.1 Persona Variants

| Persona        | Tone           | Language   |
| -------------- | -------------- | ---------- |
| Founder        | Conversational | US English |
| HR             | Formal         | UK English |
| Thought Leader | Analytical     | AU English |

## 9.2 Timezones

* UTC
* US (DST region)
* Europe (DST region)
* Asia
* Australia

---

# 10. Defect Management Process

* Defects logged in tracking tool (e.g., Jira)
* Severity classified as Critical, High, Medium, Low
* Daily defect review during testing cycle
* Critical defects prioritized before release
* Regression testing after bug fixes

Severity Definitions:

* **Critical:** Publish failure, duplicate posting, data corruption
* **High:** OAuth failure, incorrect scheduling
* **Medium:** UI validation issues
* **Low:** Cosmetic issues

---

# 11. Risks & Mitigation

| Risk                    | Impact             | Mitigation                         |
| ----------------------- | ------------------ | ---------------------------------- |
| LinkedIn rate limit     | Delayed publish    | Use mock API for majority of tests |
| Timezone miscalculation | Wrong publish time | Dedicated timezone validation      |
| Duplicate publish       | Spam risk          | Idempotency enforcement            |
| Token revocation        | Publish failure    | Clear reconnect flow               |
| API downtime            | Delayed publish    | Retry with backoff                 |

---

# 12. Acceptance Criteria

Release readiness requires:

1. All Critical and High defects resolved
2. OAuth flow validated end-to-end
3. Publish operation verified as idempotent
4. Scheduling verified across timezones
5. Audit log reflects accurate lifecycle events
6. No data integrity issues observed

---

# 13. Detailed Test Cases
This section includes representative functional test cases covering core workflows of the LinkedIn Automation Platform.

The cases focus on high-risk and high-impact scenarios including authentication, draft generation, approval enforcement, scheduling logic, publishing reliability, and audit tracking.

---

## 13.1 OAuth Test Cases

Integration with LinkedIn.

| TC ID               | TC-OAUTH-01                                                                                  |
| ------------------- | -------------------------------------------------------------------------------------------- |
| **Title**           | Successful LinkedIn Connection                                                               |
| **Precondition**    | User is not connected to LinkedIn                                                            |
| **Steps**           | 1. Click “Connect LinkedIn” <br> 2. Enter valid LinkedIn credentials <br> 3. Approve consent |
| **Expected Result** | Access and refresh tokens stored securely. UI shows “Connected” state.                       |
| **Priority**        | High                                                                                         |

---

| TC ID               | TC-OAUTH-02                                                             |
| ------------------- | ----------------------------------------------------------------------- |
| **Title**           | User Denies Consent                                                     |
| **Precondition**    | User not connected                                                      |
| **Steps**           | 1. Click “Connect LinkedIn” <br> 2. Click “Deny” on consent screen      |
| **Expected Result** | Error message displayed. No tokens stored. System remains disconnected. |
| **Priority**        | High                                                                    |

---

| TC ID               | TC-OAUTH-03                                                                             |
| ------------------- | --------------------------------------------------------------------------------------- |
| **Title**           | Expired Access Token Refresh                                                            |
| **Precondition**    | Access token expired, valid refresh token stored                                        |
| **Steps**           | Trigger publish or profile API call                                                     |
| **Expected Result** | System automatically refreshes access token. Action succeeds without user interruption. |
| **Priority**        | High                                                                                    |

---

## 13.2 Draft Generation Test Cases

| TC ID               | TC-GEN-01                                      |
| ------------------- | ---------------------------------------------- |
| **Title**           | Generate Exactly Three Drafts                  |
| **Precondition**    | Persona configured successfully                |
| **Steps**           | 1. Enter topic <br> 2. Click “Generate”        |
| **Expected Result** | System returns exactly three draft variations. |
| **Priority**        | High                                           |

---

| TC ID               | TC-GEN-02                                               |
| ------------------- | ------------------------------------------------------- |
| **Title**           | Persona Rule Enforcement                                |
| **Precondition**    | Persona includes restricted keywords                    |
| **Steps**           | Generate draft with topic related to restricted keyword |
| **Expected Result** | Generated drafts do not contain restricted content.     |
| **Priority**        | Medium                                                  |

---

| TC ID               | TC-GEN-03                                                               |
| ------------------- | ----------------------------------------------------------------------- |
| **Title**           | Unsupported Language Fallback                                           |
| **Precondition**    | Persona language set to unsupported value                               |
| **Steps**           | Generate draft                                                          |
| **Expected Result** | System defaults to English and displays fallback message if applicable. |
| **Priority**        | Low                                                                     |

---

## 13.3 Approval Flow Test Cases

| TC ID               | TC-APP-01                                             |
| ------------------- | ----------------------------------------------------- |
| **Title**           | Publish Disabled Without Approval                     |
| **Precondition**    | Drafts generated                                      |
| **Steps**           | Attempt to click “Publish” without selecting a draft  |
| **Expected Result** | Publish action blocked. Validation message displayed. |
| **Priority**        | High                                                  |

---

| TC ID               | TC-APP-02                          |
| ------------------- | ---------------------------------- |
| **Title**           | Single Draft Selection Enforcement |
| **Precondition**    | Three drafts displayed             |
| **Steps**           | Select Draft A → Select Draft B    |
| **Expected Result** | Only Draft B remains selected.     |
| **Priority**        | High                               |

---

| TC ID               | TC-APP-03                                 |
| ------------------- | ----------------------------------------- |
| **Title**           | Double Click Protection on Publish        |
| **Precondition**    | Draft approved                            |
| **Steps**           | Double-click “Publish Now” quickly        |
| **Expected Result** | Only one publish request sent to backend. |
| **Priority**        | High                                      |

---

## 13.4 Scheduling Test Cases

| TC ID               | TC-SCH-01                                        |
| ------------------- | ------------------------------------------------ |
| **Title**           | Schedule Future Post Successfully                |
| **Precondition**    | Draft approved                                   |
| **Steps**           | Select valid future date/time → Click “Schedule” |
| **Expected Result** | Post scheduled. Stored internally in UTC format. |
| **Priority**        | High                                             |

---

| TC ID               | TC-SCH-02                                |
| ------------------- | ---------------------------------------- |
| **Title**           | Prevent Scheduling in the Past           |
| **Precondition**    | Draft approved                           |
| **Steps**           | Select past date/time → Click “Schedule” |
| **Expected Result** | Error message shown. Scheduling blocked. |
| **Priority**        | High                                     |

---

| TC ID               | TC-SCH-03                                                                   |
| ------------------- | --------------------------------------------------------------------------- |
| **Title**           | Validate Timezone Conversion                                                |
| **Precondition**    | User timezone set (e.g., EST)                                               |
| **Steps**           | Schedule post at 9:00 AM local time                                         |
| **Expected Result** | System stores correct UTC equivalent. Post publishes at correct local time. |
| **Priority**        | High                                                                        |

---

| TC ID               | TC-SCH-04                                    |
| ------------------- | -------------------------------------------- |
| **Title**           | Prevent Duplicate Scheduling                 |
| **Precondition**    | Post already scheduled                       |
| **Steps**           | Attempt scheduling same post again           |
| **Expected Result** | System rejects duplicate scheduling request. |
| **Priority**        | Medium                                       |

---

## 13.5 Publishing Test Cases

Integration with LinkedIn API.

| TC ID               | TC-PUB-01                                                          |
| ------------------- | ------------------------------------------------------------------ |
| **Title**           | Successful Publish                                                 |
| **Precondition**    | Valid token, scheduled time reached                                |
| **Steps**           | System triggers publish                                            |
| **Expected Result** | LinkedIn API returns success (201). Status updated to “Published”. |
| **Priority**        | High                                                               |

---

| TC ID               | TC-PUB-02                                                  |
| ------------------- | ---------------------------------------------------------- |
| **Title**           | Handle Rate Limit (429)                                    |
| **Precondition**    | LinkedIn API mock returns 429                              |
| **Steps**           | Trigger publish                                            |
| **Expected Result** | System retries with backoff. Publish succeeds after retry. |
| **Priority**        | High                                                       |

---

| TC ID               | TC-PUB-03                                           |
| ------------------- | --------------------------------------------------- |
| **Title**           | Handle Policy Violation (400)                       |
| **Precondition**    | Draft contains restricted hashtag                   |
| **Steps**           | Trigger publish                                     |
| **Expected Result** | Post marked as “Failed”. Error logged in audit log. |
| **Priority**        | High                                                |

---

| TC ID               | TC-PUB-04                                               |
| ------------------- | ------------------------------------------------------- |
| **Title**           | Idempotency Validation                                  |
| **Precondition**    | Publish triggered twice (system retry or double action) |
| **Steps**           | Trigger publish twice                                   |
| **Expected Result** | Only one post created on LinkedIn. No duplicates.       |
| **Priority**        | High                                                    |

---

## 13.6 Audit Log Test Cases

| TC ID               | TC-AUD-01                              |
| ------------------- | -------------------------------------- |
| **Title**           | Audit Entry Created on Schedule        |
| **Precondition**    | Post scheduled                         |
| **Steps**           | Retrieve audit log                     |
| **Expected Result** | Entry created with status “Scheduled”. |
| **Priority**        | High                                   |

---

| TC ID               | TC-AUD-02                                 |
| ------------------- | ----------------------------------------- |
| **Title**           | Retry Attempts Logged                     |
| **Precondition**    | Publish fails twice due to 429            |
| **Steps**           | Allow retry attempts to execute           |
| **Expected Result** | Audit log reflects correct attempt count. |
| **Priority**        | High                                      |

---

| TC ID               | TC-AUD-03                        |
| ------------------- | -------------------------------- |
| **Title**           | Failure Reason Stored            |
| **Precondition**    | Publish fails with 400 error     |
| **Steps**           | Retrieve audit log entry         |
| **Expected Result** | Error message stored accurately. |
| **Priority**        | High                             |

---

# Test Case Summary

* Total Test Cases: 18
* High Priority: Core publish workflow and authentication
* Medium/Low Priority: Validation and fallback scenarios
* Coverage Areas: OAuth, Draft Generation, Approval, Scheduling, Publishing, Audit

---

# 14. Conclusion

This QA plan defines a structured validation approach for ensuring reliability, security, and correctness of the LinkedIn Automation Platform.

It emphasizes prevention of duplicate publishing, accurate scheduling, robust OAuth handling, and complete audit traceability — ensuring production-grade reliability while maintaining user trust.

---
## **Problem 3: DOCX Template → Bulk Generator (QA Plan)**

**Goal:** Upload template → detect fields → single fill → bulk fill via CSV → ZIP + per-row report. [READ MORE ABOUT THE PROJECT](./docs-template-output-generation.md)

**Your solution must include**

* **Template ingestion tests:** corrupted docx, password protected, huge templates, weird formatting
* **Field detection tests:** false positives/negatives, duplicate field names, invalid field types
* **Single generate tests:** required fields missing, type mismatch, output file integrity
* **Bulk tests:** CSV with missing columns, extra columns, wrong encodings, commas/quotes, 10k rows (design test), partial success
* **Report correctness:** row-level status + error reasons
* **Download tests:** ZIP integrity, file naming, safe access control

**Your Solution for problem 3:**

**Project:** DOCX Template → Bulk Document Generator
**Author:** Somya Khandelwal
---

# 1. Introduction

## 1.1 Purpose

This document explains the QA strategy for the Bulk Document Generator system.

The system allows users to:

* Upload a `.docx` template
* Automatically detect placeholders (fields)
* Generate a single document using form input
* Generate multiple documents using CSV/Excel/Google Sheets
* Download generated files as DOCX/PDF
* Receive a ZIP file with all documents
* View a row-level generation report

The objective of this QA plan is to ensure the system works correctly, handles errors safely, and performs reliably during both single and bulk operations.

---

# 2. System Architecture Overview

## 2.1 High-Level Flow

User
↓
Web UI
↓
Backend API
↓
Template Processor
↓
Field Detection Engine
↓
Bulk Job Processor (Async)
↓
Document Generator
↓
Storage
↓
ZIP + Report Generator
↓
Download Service

---

## 2.2 Core Components & Risk Level

| Component               | Responsibility                       | Risk Level |
| ----------------------- | ------------------------------------ | ---------- |
| Template Upload Service | Accept & validate DOCX file          | High       |
| Field Detection Engine  | Extract placeholders from template   | High       |
| Document Generator      | Merge data & create DOCX/PDF         | Critical   |
| Bulk Job Processor      | Process multiple rows asynchronously | Critical   |
| Report Generator        | Track row-level results              | High       |
| Storage Layer           | Store templates & outputs            | High       |
| Download Service        | Provide ZIP via secure URL           | High       |
| Authentication Layer    | Ensure user data isolation           | Critical   |

Critical components directly impact data correctness or user security.

---

# 3. Test Objectives

1. Verify template upload validation.
2. Ensure accurate field detection.
3. Validate correct document generation (DOCX & PDF).
4. Verify bulk job stability and row-level isolation.
5. Validate ZIP and report accuracy.
6. Ensure secure file access.
7. Validate performance for large batches (10,000 rows).

---

# 4. Scope

## 4.1 In Scope

* Template upload
* Field detection
* Single document generation
* Bulk generation (CSV / Excel / Google Sheets)
* ZIP creation
* Row-level report validation
* API state transitions
* Authentication & signed URLs
* Performance testing (10k rows)

## 4.2 Out of Scope

* E-signature integration
* UI localization
* Advanced custom field plugins

---

# 5. Risk-Based Prioritization

| Priority | Area                   | Reason                   |
| -------- | ---------------------- | ------------------------ |
| P0       | Data merge correctness | Core functionality       |
| P0       | Bulk job stability     | High operational risk    |
| P0       | Row-level isolation    | Prevent full job failure |
| P1       | Template validation    | Entry point reliability  |
| P1       | ZIP & report integrity | User trust               |
| P1       | Access control         | Security                 |
| P2       | UI edge cases          | Lower business impact    |

---

# 6. Component-Level Test Strategy

---

## 6.1 Template Upload Testing

### Scenarios

* Valid DOCX upload
* Corrupted DOCX
* Password-protected file
* Non-DOCX file
* Large file (70MB+)
* Template with tables, headers, footers
* Template with images or textboxes

### Expected Behavior

* Invalid files rejected with clear message
* No backend crash
* Error logged properly

---

## 6.2 Field Detection Testing

### Scenarios

* Duplicate placeholders
* Case sensitivity (`Name` vs `name`)
* Fields in header/footer
* Fields inside tables
* Leading/trailing spaces
* Unsupported syntax
* Optional blocks

### Validation

* Correct JSON response
* Deterministic output
* Accurate field count

---

## 6.3 Single Document Generation

### Input Validation

* Missing required field
* Incorrect data type
* Empty vs null values
* Very long strings
* Unicode characters
* Special XML characters (`& < >`)

### Output Validation

* DOCX opens without repair
* PDF layout preserved
* Correct file naming
* No path traversal

---

## 6.4 Bulk Generation Testing

---

### 6.4.1 File Validation

* Missing required column
* Extra columns
* Duplicate headers
* Case mismatch in headers
* UTF-16 encoding
* CSV with quotes & commas
* Blank rows

---

### 6.4.2 Partial Success Scenario (Important)

If some rows are invalid:

Expected:

* Valid rows generate documents
* Invalid rows marked failed
* Job status = CompletedWithErrors
* Successful rows are not rolled back

---

### 6.4.3 Large Batch Testing (10,000 Rows)

Validate:

* Completion within acceptable time (≤ 5 minutes)
* No crash
* Stable memory usage
* Supports multiple concurrent jobs

---

### 6.4.4 Retry & Stability

Simulate worker failure:

Expected:

* No duplicate document generation
* Job resumes or fails safely
* No data corruption

---

## 6.5 Report Validation

Verify:

* Row numbers match input
* Correct error messages
* Success count matches ZIP file count
* No missing rows
* CSV injection protection

---

## 6.6 ZIP & Download Testing

Validate:

* ZIP integrity
* Correct file count
* Proper file naming
* Signed URL expiry (15 min)
* Cross-user access blocked
* Token tampering rejected

---

# 7. API Contract Testing

## Critical APIs

* Upload Template
* Detect Fields
* Generate Single
* Start Bulk Job
* Get Job Status
* Download ZIP

### Validation

* Correct JSON structure
* Proper error codes
* Valid state transitions:
  * Created → Processing → Completed
  * Created → Processing → CompletedWithErrors
  * Created → Failed
* Invalid transitions rejected

---

# 8. Security Testing

* Authentication required for all endpoints
* User data isolation
* Signed URL expiration
* CSV formula injection prevention
* XML injection prevention
* No sensitive data in logs

---

# 9. Observability

Each bulk job should log:

* Job ID
* Row number
* Error reason
* Execution duration

QA validation:

* Logs generated correctly
* Failures traceable
* No PII leakage

---

# 10. Test Data Strategy

| Dataset            | Purpose          |
| ------------------ | ---------------- |
| Simple template    | Basic validation |
| Complex template   | Layout stress    |
| Corrupted template | Error handling   |
| 100-row CSV        | Normal bulk      |
| 10k-row CSV        | Performance      |
| UTF-16 CSV         | Encoding test    |

All test data:

* PII-safe
* Reproducible
* Version-controlled

---

# 11. Representative Test Cases

## 11.1 Template Upload

| TC ID    | Scenario                | Expected Result |
| -------- | ----------------------- | --------------- |
| TC-TI-01 | Valid upload            | Fields detected |
| TC-TI-02 | Corrupted DOCX          | Rejected        |
| TC-TI-03 | Password-protected file | Rejected        |
| TC-TI-04 | Large file              | No crash        |

---

## 11.2 Field Detection

| TC ID    | Scenario             | Expected Result        |
| -------- | -------------------- | ---------------------- |
| TC-FD-01 | Duplicate fields     | Single logical field   |
| TC-FD-02 | Case mismatch        | Deterministic handling |
| TC-FD-03 | Header/footer fields | Detected properly      |

---

## 11.3 Single Generation

| TC ID    | Scenario      | Expected Result      |
| -------- | ------------- | -------------------- |
| TC-SG-01 | Valid input   | DOCX & PDF generated |
| TC-SG-02 | Missing field | Validation error     |
| TC-SG-03 | Unicode input | Proper rendering     |

---

## 11.4 Bulk Generation

| TC ID    | Scenario        | Expected Result         |
| -------- | --------------- | ----------------------- |
| TC-BG-01 | 100 valid rows  | All documents generated |
| TC-BG-02 | Missing column  | Job rejected            |
| TC-BG-03 | Partial failure | Mixed report            |
| TC-BG-04 | 10k rows        | Completed within limit  |
| TC-BG-05 | CSV with quotes | Parsed correctly        |

---

# 12. Acceptance Criteria

* All P0 scenarios pass
* 10k bulk job completes within expected time
* Partial success handled correctly
* Report accuracy is 100%
* No cross-user data access
* Signed URLs expire properly

---

# 13. Risks & Mitigations

| Risk               | Mitigation                |
| ------------------ | ------------------------- |
| Corrupt DOCX crash | Validate before parsing   |
| Memory overload    | Stream processing         |
| CSV injection      | Escape formula characters |
| Worker crash       | Idempotent retry logic    |

---

# 14. Conclusion

This QA plan validates the Bulk Document Generator as a system that includes multiple backend components and asynchronous processing.

The focus is on:

* Correct data merging
* Reliable bulk processing
* Accurate reporting
* Secure file access
* Stable performance under load

By covering both normal and edge cases, this plan aims to ensure the system behaves correctly, safely, and predictably in real-world usage.

---
## **Problem 4: Character-Based Video Series Generator (QA Plan)**

**Goal:** Define characters once → generate episode package (script/scenes/assets plan/render plan) with character consistency. [READ MORE ABOUT THE PROJECT](./char-based-video-generation.md)

**Your solution must include**

* **Consistency tests:** character traits stable across episodes, relationship references correct
* **Episode pipeline tests:** invalid story input, missing characters, conflicting instructions, partial outputs
* **Asset tests:** image upload validation, duplicates, versioning, missing asset references
* **Long-running jobs:** resume job, retry, cancel, progress reporting accuracy

**Your Solution for problem 4:**
#  Character-Based Video Series Generator (QA Plan)
**Author:** Somya Khandelwal
---
# 1. Introduction

| Item             | Description                                                                                                                                                                                                                     |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **System Name**  | Character-Based Short Video Series Generator (5-minute episodes)                                                                                                                                                                |
| **Stakeholders** | Product Owner, UX/UI Designer, ML/Graphics Engineers, Content Creators, QA Team, DevOps                                                                                                                                         |
| **Goal**         | Propose an approach to verify that a user can define a “Series Bible” once and generate multiple 5-minute episodes while preserving character consistency, relationships, and production-ready outputs (script, assets, video). |
| **Scope**        | Functional, UI, API, integration, performance, reliability, and security testing of the episode-generation flow (Series Bible → Episode Prompt → Rendered Package).                                                             |
| **Out of Scope** | External video-editing tools, third-party CDN delivery, marketing analytics.                                                                                                                                                    |

---

## 2. Test Objectives

This testing plan aims to validate:

* **Character Consistency** – Face, clothing, voice, personality, and relationships remain consistent across episodes.
* **Pipeline Robustness** – End-to-end flow works for valid inputs and handles invalid data gracefully.
* **Asset Management** – Image/voice uploads are validated and referenced correctly.
* **Timing & Pacing** – Rendered episode length is approximately 5 minutes (±5%).
* **Async Reliability** – Rendering jobs support retry, cancel, resume, and accurate progress tracking.
* **Security Awareness** – Authentication is enforced and file handling is safe.
* **Debuggability** – Logs and request IDs help reproduce issues.

---

## 3. Risk-Based Test Prioritisation

| Risk Area                            | Impact | Likelihood | Priority |
| ------------------------------------ | ------ | ---------- | -------- |
| Character look drift across episodes | High   | Medium     | 1        |
| Incorrect relationship handling      | High   | Medium     | 1        |
| Unauthorized asset access            | High   | Low        | 1        |
| Render job hangs / loses progress    | High   | Low        | 2        |
| Asset version mismatch               | Medium | High       | 2        |
| API contract break                   | Medium | Medium     | 2        |
| Performance degradation under load   | Medium | Low        | 3        |
| Localization bugs                    | Low    | Medium     | 3        |

Testing efforts would primarily focus on high-impact and high-priority areas first.

---

## 4. Test Coverage Matrix

| Feature / Layer         | Functional                | Edge / Negative                  | Performance         | Security           | Automation        |
| ----------------------- | ------------------------- | -------------------------------- | ------------------- | ------------------ | ----------------- |
| Series Bible UI         | Create/Edit characters    | Missing fields, duplicate images | —                   | Auth-only          | Playwright        |
| Character Asset Service | Upload/version/retrieve   | Corrupt/oversized file           | —                   | Content validation | API tests         |
| Episode Prompt UI       | Story input & constraints | Empty/conflicting input          | —                   | Role-based UI      | UI tests          |
| Episode Generation API  | Job ID + output           | Invalid JSON                     | Latency baseline    | JWT auth           | Contract tests    |
| Async Render Worker     | Script + assets + video   | Crash/timeout                    | Concurrent requests | —                  | Integration tests |
| Package Download        | Signed URL                | Expired/tampered URL             | —                   | Access control     | API tests         |
| Logging                 | Correlation ID            | Missing ID                       | —                   | No PII             | —                 |
| Security                | —                         | Injection/XSS attempts           | —                   | OWASP awareness    | —                 |

---

## 5. Test Data Strategy

| Requirement        | Approach                        | PII Safety    | Reproducibility    |
| ------------------ | ------------------------------- | ------------- | ------------------ |
| Character Images   | Synthetic avatars               | No real faces | Stored seed        |
| Personality Traits | Controlled JSON vocabulary      | No PII        | Version controlled |
| Relationships      | JSON/CSV edge lists             | No PII        | Version controlled |
| Episode Prompts    | Prewritten prompts + edge cases | No PII        | Stored fixtures    |
| Languages          | English + non-Latin samples     | No PII        | Fixed files        |
| Audio              | Mock TTS WAV files              | No PII        | Reusable           |

All test data would be stored under:

```
/test_data/
```

and maintained version-controlled and PII-free.

---

## 6. Automation Strategy

| Area               | Layer            | Proposed Tooling           | Rationale                  |
| ------------------ | ---------------- | -------------------------- | -------------------------- |
| API Contract Tests | API              | Postman / OpenAPI          | Detect breaking changes    |
| UI E2E             | Web UI           | Playwright                 | Validate core user flows   |
| Integration Tests  | Backend services | pytest (basic integration) | Validate orchestration     |
| Performance Tests  | API              | k6                         | Basic SLA validation       |
| Security Scans     | Endpoints        | OWASP ZAP (basic)          | Regression security checks |
| CI Integration     | Pipeline         | GitHub Actions             | Automated execution        |

### Automation Pyramid (Proposed)

```
Unit (majority handled by dev team)
Integration
API
UI (minimal)
```

UI tests would remain limited due to heavy rendering cost.

---

## 7. Detailed Test Cases

### Test Case Template

| ID | Title | Type | Preconditions | Steps | Expected Result | Priority |

---

### Sample Test Cases

| ID       | Title                                 | Type        | Expected Result                  | Priority |
| -------- | ------------------------------------- | ----------- | -------------------------------- | -------- |
| TC-F-001 | Create Character with Full Attributes | Functional  | Character saved successfully     | P1       |
| TC-N-003 | Reject Oversized Image                | Negative    | Proper validation error shown    | P1       |
| TC-E-012 | Face Consistency Across Episodes      | Edge        | Same character appearance reused | P1       |
| TC-P-005 | Render Job SLA                        | Performance | Within acceptable baseline       | P2       |
| TC-S-009 | Unauthorized Asset Download           | Security    | 403 Forbidden                    | P1       |
| TC-R-004 | Cancel Long Job                       | Reliability | Status updates correctly         | P1       |

Final submission would include approximately 80+ test cases covering positive and negative scenarios.

---

### Critical Scenario Examples

| Category              | Scenario                            | Reason                 |
| --------------------- | ----------------------------------- | ---------------------- |
| Character Consistency | Voice stable across episodes        | Core quality           |
| Relationship Rules    | Rival dialogue reflects tension     | Narrative integrity    |
| Partial Cast          | Only selected characters referenced | Functional correctness |
| Invalid Prompt        | Empty prompt returns error          | Input validation       |
| Asset Versioning      | Old episodes retain previous image  | Reproducibility        |
| Resume Job            | Interrupted job resumes             | Reliability            |
| Load Test             | Multiple concurrent requests        | Scalability            |
| File Upload Security  | Malicious file rejected             | Security               |
| Logging               | Request ID present                  | Debug support          |

---

## 8. Test Environments

| Environment | Description                | Data             |
| ----------- | -------------------------- | ---------------- |
| DEV         | Local / mocked services    | Synthetic        |
| STAGE       | Pre-production environment | Reset test data  |
| PROD        | Production                 | Smoke tests only |

Nightly runs in STAGE could generate sample episodes for manual validation.

---

## 9. Reporting & Metrics (Proposed)

| Metric                  | Proposed Target    |
| ----------------------- | ------------------ |
| Pass Percentage         | ≥95%               |
| Critical Defect Leakage | Aim for 0          |
| Job Success Rate        | ≥99%               |
| Security Findings       | No critical issues |

These targets are suggested as quality goals and may be refined by the team.

---

## 10. Debuggability Approach

* Use of **Correlation ID (UUID)** across services.
* Structured logging with timestamp, level, request_id, and service name.
* Bug reports should include:
  * Steps to reproduce
  * Expected vs actual behavior
  * Request ID
  * Screenshot (if UI)
  
This would help in faster issue reproduction and debugging.

---

## 11. Closing Remarks

This QA plan proposes a structured and risk-aware approach to testing the Character-Based Video Series Generator.

The focus is on:

* Maintaining character consistency
* Ensuring reliable episode generation
* Validating asset integrity
* Supporting stable async processing
* Applying basic performance and security checks

The intention is to provide a practical and systematic testing approach suitable for a scalable AI-driven content generation system, while remaining realistic for a junior QA contribution.

---

# 16. Proposed Approach for AI Output Validation

Since AI-generated outputs are probabilistic, validation would focus on structural and rule-based checks rather than exact matching.

---

## Structural Validation

Proposed checks:

* Scene count within expected range.
* All selected characters appear in the script.
* Dialogue-to-narration balance roughly aligns with constraints.
* Duration estimate within ±5%.
* Relationships referenced where applicable.

---

## Consistency Validation

* Personality traits reflected in dialogue tone.
* No direct contradictions to defined character rules.
* Prohibited behaviors absent (e.g., character marked “never lies” should not contradict this trait).

Manual review would complement automated structural checks.

---

## Visual Consistency (Basic Approach)

Instead of complex ML validation, the proposed approach includes:

* Verifying that the same character image ID is reused across episodes.
* Ensuring no unintended asset replacement.
* Manual comparison during sample regression checks.

---
## **Cross-Cutting (Mandatory, Max 1 page)**
---

## **1. Test Types & Priority**

**Q. What is smoke vs regression vs exploratory here?*

**Smoke Testing** – Quick checks after deployment:

* Login / OAuth works
* File upload / job creation works
* Basic outputs generated (transcript, document, post, episode)
* Download links are accessible

**Functional Testing** – End-to-end validation:

* Async jobs complete successfully
* Bulk file / CSV generation
* OAuth token refresh
* Output formats (Markdown, ZIP, reports)

**Regression Testing** – Ensure existing flows are stable:

* Retry logic works
* Job queue handling
* Scheduler triggers correctly
* Audit logs record status and errors

**Exploratory Testing** – Edge cases & failures:

* Network drops, interrupted uploads
* Large / corrupted files
* Partial outputs or stuck jobs
* Duplicate submissions

> Priority: Smoke → Functional → Regression → Exploratory

---

## **2. Automation Plan**

*Q. What to automate first and why (API vs UI vs integration)*
*Q. Tooling preference (examples: Playwright/Cypress, Postman/Newman, REST-assured, k6/JMeter)*
*Q. Mocking strategy for AI/LinkedIn/external services*


**Phase 1 – API Automation (High ROI)**

* Test async job lifecycle, retries, idempotency
* OAuth flows (connect, refresh, denied consent)
* Bulk CSV processing
* Scheduler triggers

**Phase 2 – Integration with Mocks**

* Mock AI services (transcripts, video/character generation)
* Mock LinkedIn API (simulate success, failure, timeout)
* Helps test error handling without real API calls

**Phase 3 – UI Automation (Stable Flows)**

* Job status updates, download buttons, approval flows
* Keep visual / content quality checks manual

**Tools (Learning / Usage Level)**

* Postman + Newman for API
* Playwright for UI flows
* Simple mock servers (Postman mock / WireMock)

---
## **3. Edge Case Checklist**

*Q. Async jobs (retries, idempotency, race conditions)*
*Q. File handling (uploads/downloads, corruption, permissions)*
*Q. Multi-user access control (isolation testing)*

**Async Jobs**

* Retry failed jobs
* Cancel mid-process
* Duplicate submissions
* Partial outputs / timeouts

**File Handling**

* Corrupted / unsupported formats
* Huge files / special characters in filenames
* Download integrity & permissions

**Multi-User Access**

* Ensure users cannot access others’ files
* Token/session isolation
* Role-based access where applicable

---

## **4. Performance & Reliability**

*Q. Measure upload performance for large files*
*Q. Test job queue under multiple concurrent jobs*
*Q. Scheduler / posting: run repeated jobs to check for missed or duplicate executions*
*Q. Keep soak/load tests basic (simulate 5–10 concurrent users first)*

* Measure upload performance for large files
* Test job queue under multiple concurrent jobs
* Scheduler / posting: run repeated jobs to check for missed or duplicate executions
* Keep soak/load tests basic (simulate 5–10 concurrent users first)

---

## **5. Bug Reporting Template**

*Q, What must every bug include (steps, expected/actual, logs, correlation id, sample input)*

Each bug should include:

* Title (clear & concise)
* Environment / build version
* Steps to reproduce
* Expected vs Actual result
* Screenshots / screen recording
* API responses / logs (if available)
* Job ID / Correlation ID
* Sample input file (if relevant)
* Frequency / occurrence
* Severity & priority suggestion

> For async jobs, include timestamps, retry counts, partial output info.

---



