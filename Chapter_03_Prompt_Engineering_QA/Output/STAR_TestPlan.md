# Functional Test Plan: Partner Portal Login

| Field | Value |
|---|---|
| Test Plan ID | TP-PP-LOGIN-001 |
| Title | Functional Test Plan for Partner Portal Login Page |
| Application | DataFlow Partner Portal (Business) |
| Page under test | https://business.preprod.dataflowgroup.com/en/onboarding/log-in |
| Environment | Pre-production (preprod) |
| Prepared by | Senior QA Engineer |
| Version | 1.0 (Draft) |
| Template | `Chapter_03_Prompt_Engineering_QA\TestPlanTemplate.md` |
| Prompt framework | STAR (Situation, Task, Action, Result) |

### Source Requirements

| Req ID | Requirement |
|---|---|
| REQ-01 | Only a registered user can log in successfully, when the email and password are entered correctly. |
| REQ-02 | Incorrect email with correct password shows the toast message "Invalid Credentials" on Login. |
| REQ-03 | Correct email with incorrect password shows the toast message "Invalid Credentials" on Login. |
| REQ-04 | Blank email with correct password shows the error "Email ID is invalid" on clicking Login. |
| REQ-05 | Valid email with blank password shows the error "Enter the password" on clicking Login. |

---

## Test Plan – Table of Contents

1. Test Plan (Objective, Scope, Inclusions, Test Environments, Defect Reporting Procedure)
2. Test Strategy (Test Approach, Test Scenarios)
3. Test Schedule
4. Test Deliverables
5. Entry and Exit Criteria
6. Test Execution
7. Test Closure
8. Tools
9. Risks and Mitigations (including Open Questions)
10. Approvals

---

## 1. Test Plan

### Objective

1. Verify that a registered user with correct credentials can log in and reach the dashboard (REQ-01).
2. Verify that incorrect credentials are rejected with the toast "Invalid Credentials" (REQ-02, REQ-03).
3. Verify that a blank Email or blank Password shows the specified error (REQ-04, REQ-05).
4. Verify that an unregistered user cannot log in (REQ-01).
5. Record behavior the requirements do not define, so it can be clarified before sign-off.

### Scope

**In Scope**

- Login with valid credentials of a registered user.
- Login with an incorrect email and a correct password.
- Login with a correct email and an incorrect password.
- Login with an unregistered email.
- Blank Email field validation.
- Blank Password field validation.
- Access to the dashboard after successful login, and no dashboard access after failed login.
- Exact text of the three specified messages: "Invalid Credentials", "Email ID is invalid", "Enter the password".

**Out of Scope**

- Registration / onboarding sign-up flow.
- Forgot password / reset password flow.
- Logout, session timeout and session expiry.
- Multi-factor authentication, OTP, CAPTCHA and SSO (if present on the page).
- Account lockout and rate limiting after repeated failed attempts.
- Password complexity and length rules.
- Performance, load, security and penetration testing.
- Accessibility (WCAG) and localization beyond the `/en/` route.
- Dashboard features beyond confirming the user has landed on it.

Out of Scope items can move into scope once the related open questions in Section 9 are answered.

### Inclusions

| Area | Covered By | Scenario Types |
|---|---|---|
| Valid login | REQ-01 | Positive |
| Invalid credentials | REQ-01, REQ-02, REQ-03 | Negative, Boundary |
| Empty fields | REQ-04, REQ-05 | Negative, Boundary |
| Dashboard access after login | REQ-01 | Positive, Negative |
| Undefined behavior (logged for clarification) | None | Marked "Requires clarification" |

### Test Environments

| Item | Requirement |
|---|---|
| Application URL | https://business.preprod.dataflowgroup.com/en/onboarding/log-in |
| Environment | Pre-production, stable build deployed and reachable |
| Browsers / devices | Supported matrix: Requires clarification. Proposed baseline: latest Google Chrome on Windows desktop. |
| Network access | VPN or IP allow-listing, if needed: Requires clarification. |
| Dashboard URL | Requires clarification. |

**Test Data**

| Data ID | Description | Used In | Source |
|---|---|---|---|
| TD-01 | Registered, active partner user: email + correct password | TS-LOGIN-001, 002, 005, 007, 008, 010–014, 019–024 | Provided by the dev/product team |
| TD-02 | Incorrect email (one character different from TD-01's email) | TS-LOGIN-003, 006 | Derived from TD-01 |
| TD-03 | Unregistered email in valid email format | TS-LOGIN-004, 009 | Created by QA; confirm it is not registered |
| TD-04 | Incorrect password (differs from TD-01's password) | TS-LOGIN-005, 009 | Created by QA |
| TD-05 | Malformed email strings (e.g. no "@", no domain) | TS-LOGIN-018 | Created by QA |
| TD-06 | Whitespace-only strings | TS-LOGIN-016, 017 | Created by QA |

Data handling rules:

- Passwords are shared through a secure channel. They never appear in test cases, defect reports or screenshots.
- Keep at least two registered test accounts, in case failed-attempt testing blocks one (lockout policy: Requires clarification).
- Account states other than "registered and active" (inactive, unverified, suspended) are not covered. Their behavior: Requires clarification.

### Defect Reporting Procedure

1. Log each defect in Jira against the Partner Portal project.
2. Each defect includes: title, steps to reproduce, expected vs actual result, scenario ID, Req ID, test data reference (never a plain-text password), browser and environment, build/version, and evidence (screenshot or screen recording).
3. Severity:

   | Severity | Meaning for this feature |
   |---|---|
   | Critical | A registered user cannot log in with correct credentials, or an unauthenticated user can reach the dashboard. |
   | High | Wrong credentials are accepted, or a specified message is missing. |
   | Medium | A specified message shows the wrong text or wrong type (toast vs error). |
   | Low | Cosmetic issues on the login page. |

4. QA Lead and Dev Lead triage new defects. Fixed defects are retested by QA and closed, or reopened with new evidence.
5. A scenario blocked by an open question is marked "Blocked – Requires clarification", not logged as a defect.

---

## 2. Test Strategy

### Test Approach

| Aspect | Approach |
|---|---|
| Test level | System / functional testing through the UI. |
| Test type | Manual black-box testing. Stable P1 scenarios can be automated later for regression. |
| Design techniques | Equivalence partitioning (registered vs unregistered, correct vs incorrect, filled vs blank), boundary value analysis (blank input, single-character difference), decision table for email/password combinations. |
| Verification points | Message text matches the requirement exactly; message type (toast for REQ-02/03, error for REQ-04/05); user stays on the login page after a failed attempt; user reaches the dashboard after a successful attempt. |
| Traceability | Every scenario maps to a Req ID. Scenarios without a defined result are marked "Requires clarification". |
| Evidence | Screenshot for each executed scenario. Screen recording for toast messages, because toasts disappear. |

**Credential Decision Table**

| Email | Password | Expected Result | Req |
|---|---|---|---|
| Registered, correct | Correct | Login succeeds, dashboard is shown | REQ-01 |
| Incorrect | Correct | Toast "Invalid Credentials" | REQ-02 |
| Correct | Incorrect | Toast "Invalid Credentials" | REQ-03 |
| Blank | Correct | Error "Email ID is invalid" | REQ-04 |
| Valid | Blank | Error "Enter the password" | REQ-05 |
| Incorrect | Incorrect | Requires clarification | – |
| Blank | Blank | Requires clarification | – |
| Blank | Incorrect | Requires clarification | – |
| Incorrect | Blank | Requires clarification | – |

### Test Scenarios

Type: P = Positive, N = Negative, B = Boundary. Priority: P1 = must pass for sign-off, P2 = should pass.

**Valid Login**

| Scenario ID | Scenario | Type | Req | Priority | Expected Result |
|---|---|---|---|---|---|
| TS-LOGIN-001 | Log in with a registered user's correct email and correct password. | P | REQ-01 | P1 | Login succeeds. User is taken to the dashboard. |
| TS-LOGIN-002 | Log in with correct credentials after a failed attempt in the same browser session. | P | REQ-01 | P2 | Login succeeds. User is taken to the dashboard. No earlier toast/error is still shown. |

**Invalid Credentials**

| Scenario ID | Scenario | Type | Req | Priority | Expected Result |
|---|---|---|---|---|---|
| TS-LOGIN-003 | Incorrect email and correct password, click Login. | N | REQ-02 | P1 | Toast "Invalid Credentials". User stays on the login page. |
| TS-LOGIN-004 | Unregistered email and any password, click Login. | N | REQ-01, REQ-02 | P1 | Login fails. Toast "Invalid Credentials". User stays on the login page. |
| TS-LOGIN-005 | Correct email and incorrect password, click Login. | N | REQ-03 | P1 | Toast "Invalid Credentials". User stays on the login page. |
| TS-LOGIN-006 | Correct email with one character changed, and correct password. | B | REQ-02 | P2 | Toast "Invalid Credentials". |
| TS-LOGIN-007 | Correct email, and correct password with its last character removed. | B | REQ-03 | P2 | Toast "Invalid Credentials". |
| TS-LOGIN-008 | Correct email, and correct password with one extra character added. | B | REQ-03 | P2 | Toast "Invalid Credentials". |
| TS-LOGIN-009 | Incorrect email and incorrect password, click Login. | N | – | P2 | Requires clarification. |
| TS-LOGIN-010 | Correct email in different letter case, with correct password. | B | – | P2 | Requires clarification (email case sensitivity not specified). |
| TS-LOGIN-011 | Correct password in different letter case, with correct email. | B | REQ-03 | P2 | Requires clarification (password case sensitivity not specified). If case-sensitive: toast "Invalid Credentials". |
| TS-LOGIN-012 | Correct email with leading/trailing spaces, and correct password. | B | – | P2 | Requires clarification (input trimming not specified). |

**Empty Fields**

| Scenario ID | Scenario | Type | Req | Priority | Expected Result |
|---|---|---|---|---|---|
| TS-LOGIN-013 | Blank Email, correct password, click Login. | N, B | REQ-04 | P1 | Error "Email ID is invalid". Login does not proceed. |
| TS-LOGIN-014 | Valid email, blank Password, click Login. | N, B | REQ-05 | P1 | Error "Enter the password". Login does not proceed. |
| TS-LOGIN-015 | Both Email and Password blank, click Login. | N, B | – | P2 | Requires clarification (which error or errors appear). |
| TS-LOGIN-016 | Spaces only in Email, correct password, click Login. | B | – | P2 | Requires clarification (whether whitespace-only counts as blank). |
| TS-LOGIN-017 | Valid email, spaces only in Password, click Login. | B | – | P2 | Requires clarification (whether whitespace-only counts as blank). |
| TS-LOGIN-018 | Malformed email (e.g. no "@") and correct password, click Login. | N | – | P2 | Requires clarification (REQ-04 defines "Email ID is invalid" only for a blank email). |
| TS-LOGIN-019 | Trigger the blank Email error, then type a valid email. | N | REQ-04 | P2 | Requires clarification (whether the error clears on typing or on the next Login click). |

**Access to the Dashboard After Login**

| Scenario ID | Scenario | Type | Req | Priority | Expected Result |
|---|---|---|---|---|---|
| TS-LOGIN-020 | After TS-LOGIN-001, confirm the dashboard loads for the logged-in user. | P | REQ-01 | P1 | Dashboard is displayed. Exact landing URL and identifying elements: Requires clarification. |
| TS-LOGIN-021 | After any failed login (TS-LOGIN-003 to 005, 013, 014), confirm the dashboard is not shown. | N | REQ-01 | P1 | User remains on the login page. |
| TS-LOGIN-022 | Without logging in, open the dashboard URL directly. | N | REQ-01 | P1 | Dashboard is not accessible. Exact behavior (redirect, error page): Requires clarification. |
| TS-LOGIN-023 | After successful login, refresh the dashboard page. | P | – | P2 | Requires clarification (session persistence on refresh). |
| TS-LOGIN-024 | After successful login, press the browser Back button. | N | – | P2 | Requires clarification. |

**Requirement Traceability**

| Req ID | Scenarios |
|---|---|
| REQ-01 | TS-LOGIN-001, 002, 004, 020, 021, 022 |
| REQ-02 | TS-LOGIN-003, 004, 006 |
| REQ-03 | TS-LOGIN-005, 007, 008, 011 |
| REQ-04 | TS-LOGIN-013, 019 |
| REQ-05 | TS-LOGIN-014 |
| No requirement | TS-LOGIN-009, 010, 012, 015, 016, 017, 018, 023, 024 |

---

## 3. Test Schedule

No dates or durations were supplied, so the schedule shows the phase order only. Dates and effort: Requires clarification.

| Phase | Activities | Owner | Start / End |
|---|---|---|---|
| Planning | Prepare and review this test plan; raise open questions | QA Engineer, QA Lead | Requires clarification |
| Test design | Write detailed test cases and the test data sheet | QA Engineer | Requires clarification |
| Environment and data setup | Confirm preprod access and test accounts | QA Engineer, Dev/DevOps | Requires clarification |
| Test execution | Execute TS-LOGIN-001 to 024, log defects | QA Engineer | Requires clarification |
| Defect retest and regression | Retest fixes, re-run P1 scenarios | QA Engineer | Requires clarification |
| Test closure | Execution report and sign-off | QA Lead | Requires clarification |

---

## 4. Test Deliverables

| Deliverable | Description |
|---|---|
| Test Plan | This document (TP-PP-LOGIN-001). |
| Test Cases | Detailed steps and expected results for TS-LOGIN-001 to TS-LOGIN-024. |
| Test Data Sheet | TD-01 to TD-06, with passwords stored outside the document. |
| Traceability Matrix | Requirement-to-scenario mapping, updated after execution. |
| Defect Reports | Jira issues with steps, evidence and environment details. |
| Test Evidence | Screenshots and screen recordings for each executed scenario. |
| Test Execution / Summary Report | Pass/fail/blocked counts, defect summary, open questions and sign-off status. |

---

## 5. Entry and Exit Criteria

These criteria apply to the test cycle as a whole.

### Entry Criteria

- Requirements REQ-01 to REQ-05 are baselined.
- This test plan is reviewed and approved.
- Open questions that block P1 scenarios (Q-10, Q-11, Q-13 in Section 9) are answered, or the affected scenarios are deferred by agreement.

### Exit Criteria

- All test phases (execution and closure) have met their own exit criteria.
- No open Critical or High defects on the login flow.
- Every "Requires clarification" item is answered and tested, or accepted as an open item by the Product Owner.

---

## 6. Test Execution

### Entry Criteria

- The login page build is deployed to preprod and the URL is reachable.
- TD-01 is verified as a working login.
- Test cases are written and reviewed by the QA Lead.
- The Jira project for defect logging is available.

### Exit Criteria

- All P1 scenarios are executed and passed.
- All P2 scenarios are executed, or deferred with a documented reason (for example, "Requires clarification").
- All fixed defects are retested.
- No open Critical or High defects. Medium and Low defects are reviewed and accepted, or have a fix plan.

**Suspension:** stop execution if preprod is down, the login page does not load, or TD-01 cannot log in for a reason unrelated to a defect (for example, account locked).
**Resumption:** restart once the environment is stable and valid test data is restored.

---

## 7. Test Closure

### Entry Criteria

- Test Execution exit criteria are met.
- All defects are in a final state (Closed, Deferred, or Accepted).

### Exit Criteria

- Test Execution / Summary Report is published.
- Traceability matrix is updated with final results.
- Test evidence is archived.
- Remaining open questions are handed over to the Product Owner.
- Sign-off is recorded in Section 10.

---

## 8. Tools

| Purpose | Tool |
|---|---|
| Test management and defect tracking | Jira |
| Test documentation | Markdown / Excel test case workbook |
| Browser | Google Chrome (latest), others per the supported matrix (Requires clarification) |
| Inspection | Browser DevTools (network responses, console errors) |
| Evidence | Screenshot and screen recording tool |
| Future automation (optional) | Requires clarification (tool not specified) |

---

## 9. Risks and Mitigations

### Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| R-01 | Repeated failed attempts may lock or throttle the test account (policy unknown). | Testing blocked | Keep at least two test accounts; confirm the lockout policy before negative testing. |
| R-02 | Toast messages disappear quickly, so text checks and evidence may be missed. | Missed or disputed defects | Use screen recording; check text right after clicking Login. |
| R-03 | Preprod instability or deployments during execution. | Delays, false failures | Agree on a deployment freeze window; re-run failures after an environment health check. |
| R-04 | Requirements define only five rules; many behaviors are undefined. | Incomplete coverage, late changes | Raise the open questions below before execution; mark affected scenarios "Requires clarification". |
| R-05 | Dashboard landing page and URL are not defined. | Cannot confirm the REQ-01 end state | Get the expected landing page from Product before execution. |
| R-06 | Test credentials could be exposed in evidence. | Security issue | Mask passwords in screenshots; share credentials only through a secure channel. |
| R-07 | The supported browser/device list is unknown. | Browser-specific defects found late | Confirm the supported matrix. |
| R-08 | No schedule or dates are defined. | Testing squeezed before release | Agree dates for each phase in Section 3. |

### Open Questions (Requires clarification)

| Q ID | Question | Affects |
|---|---|---|
| Q-01 | What happens when both email and password are incorrect? | TS-LOGIN-009 |
| Q-02 | Which error or errors appear when both fields are blank? | TS-LOGIN-015 |
| Q-03 | What happens for blank email + incorrect password, or incorrect email + blank password? | Decision table |
| Q-04 | Is the email field case-sensitive? | TS-LOGIN-010 |
| Q-05 | Is the password case-sensitive? | TS-LOGIN-011 |
| Q-06 | Are leading/trailing spaces trimmed? Is whitespace-only input treated as blank? | TS-LOGIN-012, 016, 017 |
| Q-07 | Is there email format validation? If so, what is the message? | TS-LOGIN-018 |
| Q-08 | Where do "Email ID is invalid" and "Enter the password" appear (inline or toast), and when do they clear? | TS-LOGIN-013, 014, 019 |
| Q-09 | How long does the "Invalid Credentials" toast stay visible? Can it be dismissed? | TS-LOGIN-003 to 008 |
| Q-10 | What is the dashboard landing URL, and which elements confirm the user is on it? | TS-LOGIN-020 |
| Q-11 | What happens when an unauthenticated user opens the dashboard URL directly? | TS-LOGIN-022 |
| Q-12 | Does the session persist on refresh? What happens on browser Back after login? | TS-LOGIN-023, 024 |
| Q-13 | Is there an account lockout or rate limit after repeated failed attempts? | R-01, all negative scenarios |
| Q-14 | How should inactive, unverified or suspended accounts behave on login? | Test data scope |
| Q-15 | Is the Login button always enabled, or disabled until both fields are filled? | TS-LOGIN-013, 014, 015 |
| Q-16 | Can the form be submitted with the Enter key? | All scenarios |
| Q-17 | What are the password rules and field maximum lengths? | Boundary coverage |
| Q-18 | Which browsers and devices are supported? | Environment, Tools |
| Q-19 | What are the test schedule dates and effort? | Section 3 |

---

## 10. Approvals

| Role | Name | Signature | Date |
|---|---|---|---|
| QA Engineer (Author) | | | |
| QA Lead | | | |
| Development Lead | | | |
| Product Owner | | | |
