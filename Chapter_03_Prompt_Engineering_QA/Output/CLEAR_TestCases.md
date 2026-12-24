# Functional Test Cases: Partner Portal Login

| Field | Value |
|---|---|
| Application | DataFlow Partner Portal (Business) |
| Page under test | https://business.preprod.dataflowgroup.com/en/onboarding/log-in |
| Environment | Pre-production (preprod) |
| Prepared by | Senior QA Engineer |
| Prompt framework | CLEAR (Context, Limits, Example, Action, Review) |
| Test case count | 10 |
| Execution status | All Not Run |

## Requirements

| Req ID | Approved Requirement |
|---|---|
| REQ-01 | Valid registered credentials allow login. |
| REQ-02 | Invalid credentials are rejected. |
| REQ-03 | Email and password are mandatory. |
| REQ-04 | Successful login opens the authenticated dashboard. |

## Test Data Placeholders

| Placeholder | Meaning |
|---|---|
| `<registered_email>` | Email of an active registered test account |
| `<valid_password>` | Correct password for `<registered_email>` (shared through a secure channel, never written down) |
| `<incorrect_password>` | Any password that is not the correct password for `<registered_email>` |
| `<unregistered_email>` | Email in a valid format that is not registered in the portal |
| `<any_password>` | Any non-empty password value |
| `<dashboard_url>` | URL of the authenticated dashboard (Requires clarification: not supplied) |

---

## Test Cases

| Test Case ID | Requirement | Summary | Preconditions | Test Data | Steps | Expected Result | Priority | Test Type | Status |
|---|---|---|---|---|---|---|---|---|---|
| VWO-LOGIN-TC-001 | REQ-01, REQ-04 | Verify login with valid registered credentials | An active registered test account is available; the user is logged out. | `<registered_email>`, `<valid_password>` | 1. Open https://business.preprod.dataflowgroup.com/en/onboarding/log-in.<br>2. Enter the registered email.<br>3. Enter the valid password.<br>4. Submit the login form. | Login succeeds and the authenticated dashboard opens. Exact landing URL and dashboard elements: Requires clarification. | High | Positive | Not Run |
| VWO-LOGIN-TC-002 | REQ-02 | Verify login is rejected with a registered email and an incorrect password | An active registered test account is available; the user is logged out. | `<registered_email>`, `<incorrect_password>` | 1. Open the login page.<br>2. Enter the registered email.<br>3. Enter the incorrect password.<br>4. Submit the login form. | Login is rejected. The user stays on the login page and the dashboard does not open. Exact error message text and display style: Requires clarification. | High | Negative | Not Run |
| VWO-LOGIN-TC-003 | REQ-02 | Verify login is rejected with an unregistered email | `<unregistered_email>` is confirmed as not registered; the user is logged out. | `<unregistered_email>`, `<any_password>` | 1. Open the login page.<br>2. Enter the unregistered email.<br>3. Enter any password.<br>4. Submit the login form. | Login is rejected. The user stays on the login page and the dashboard does not open. Exact error message text: Requires clarification. | High | Negative | Not Run |
| VWO-LOGIN-TC-004 | REQ-03 | Verify login is blocked when the Email field is empty | The user is logged out. | Email: (empty), `<valid_password>` | 1. Open the login page.<br>2. Leave the Email field empty.<br>3. Enter the valid password.<br>4. Submit the login form. | Login does not proceed. The user stays on the login page and the Email field is indicated as required. Exact validation message and whether the Login button is disabled: Requires clarification. | High | Negative | Not Run |
| VWO-LOGIN-TC-005 | REQ-03 | Verify login is blocked when the Password field is empty | An active registered test account is available; the user is logged out. | `<registered_email>`, Password: (empty) | 1. Open the login page.<br>2. Enter the registered email.<br>3. Leave the Password field empty.<br>4. Submit the login form. | Login does not proceed. The user stays on the login page and the Password field is indicated as required. Exact validation message: Requires clarification. | High | Negative | Not Run |
| VWO-LOGIN-TC-006 | REQ-03 | Verify login is blocked when both Email and Password are empty | The user is logged out. | Email: (empty), Password: (empty) | 1. Open the login page.<br>2. Leave the Email field empty.<br>3. Leave the Password field empty.<br>4. Submit the login form. | Login does not proceed and the user stays on the login page. Whether one or both fields are flagged, and the message text: Requires clarification. | Medium | Negative | Not Run |
| VWO-LOGIN-TC-007 | REQ-04 | Verify the dashboard cannot be accessed before login | The user is logged out; browser cookies and storage for the portal are cleared; `<dashboard_url>` is known. | `<dashboard_url>` | 1. Open a new browser window.<br>2. Enter `<dashboard_url>` in the address bar.<br>3. Press Enter and wait for the page to load. | The authenticated dashboard content is not displayed. Exact behavior (redirect to the login page, error page or other): Requires clarification. | High | Negative (Access control) | Not Run |
| VWO-LOGIN-TC-008 | REQ-01, REQ-04 | Verify the dashboard can be accessed by URL after successful login | VWO-LOGIN-TC-001 preconditions are met; `<dashboard_url>` is known. | `<registered_email>`, `<valid_password>`, `<dashboard_url>` | 1. Log in with the registered email and valid password.<br>2. Confirm the dashboard opens.<br>3. Open a new tab in the same browser.<br>4. Enter `<dashboard_url>` and press Enter. | The authenticated dashboard opens in the new tab without asking the user to log in again. | Medium | Positive (Access control) | Not Run |
| VWO-LOGIN-TC-009 | REQ-02, REQ-04 | Verify the dashboard cannot be accessed after a failed login | An active registered test account is available; the user is logged out; `<dashboard_url>` is known. | `<registered_email>`, `<incorrect_password>`, `<dashboard_url>` | 1. Open the login page.<br>2. Enter the registered email and the incorrect password.<br>3. Submit the login form and confirm the login is rejected.<br>4. Enter `<dashboard_url>` in the address bar and press Enter. | The authenticated dashboard content is not displayed. Exact behavior (redirect to the login page, error page or other): Requires clarification. | High | Negative (Access control) | Not Run |
| VWO-LOGIN-TC-010 | REQ-01, REQ-02 | Verify login succeeds with valid credentials after a rejected attempt | An active registered test account is available; the user is logged out; the account is not locked. | `<registered_email>`, `<incorrect_password>`, `<valid_password>` | 1. Open the login page.<br>2. Enter the registered email and the incorrect password.<br>3. Submit the login form and confirm the login is rejected.<br>4. Clear the Password field and enter the valid password.<br>5. Submit the login form. | The second attempt succeeds and the authenticated dashboard opens. Whether any lockout applies after repeated failed attempts: Requires clarification. | Medium | Positive | Not Run |

---

## Coverage Summary

| Area Requested | Test Cases |
|---|---|
| Valid login | VWO-LOGIN-TC-001, 010 |
| Incorrect password | VWO-LOGIN-TC-002 |
| Unregistered email | VWO-LOGIN-TC-003 |
| Empty fields | VWO-LOGIN-TC-004, 005, 006 |
| Access control before login | VWO-LOGIN-TC-007, 009 |
| Access control after login | VWO-LOGIN-TC-008 |

| Req ID | Test Cases |
|---|---|
| REQ-01 | VWO-LOGIN-TC-001, 008, 010 |
| REQ-02 | VWO-LOGIN-TC-002, 003, 009, 010 |
| REQ-03 | VWO-LOGIN-TC-004, 005, 006 |
| REQ-04 | VWO-LOGIN-TC-001, 007, 008, 009 |

---

## Review Checklist

| Check | Result |
|---|---|
| Every test case traces to a supplied requirement | Yes. Each row lists at least one of REQ-01 to REQ-04, and every requirement has at least three test cases. |
| Test cases are distinct | Yes. Each case differs in input data or in the point where access is checked (before login, after failed login, after successful login). |
| Expected results describe observable behavior | Yes. Results are stated as what the tester sees: the dashboard opens or does not open, the user stays on the login page, a field is indicated as required. |
| No test is marked Passed or Failed without execution | Yes. All 10 test cases are "Not Run". |
| Unknown behavior is clearly identified | Yes. Missing details are marked "Requires clarification" (see the list below). |
| Credentials | Placeholders only. No real email or password appears. |

## Items Requiring Clarification

1. Exact error message text and display style for rejected login (TC-002, TC-003).
2. Exact validation messages for empty fields, and whether the Login button is disabled until both fields are filled (TC-004, TC-005, TC-006).
3. Dashboard URL, and the page elements that confirm the user is on the authenticated dashboard (TC-001, TC-007, TC-008, TC-009).
4. Behavior when an unauthenticated user opens the dashboard URL: redirect, error page or other (TC-007, TC-009).
5. Account lockout or rate limiting after failed attempts (TC-010).

## Jira Import Note

The table above uses Jira-style columns. Exact import compatibility depends on the Jira project and the test-management app (for example Xray or Zephyr) and how their fields are mapped. Confirm that mapping before importing.
