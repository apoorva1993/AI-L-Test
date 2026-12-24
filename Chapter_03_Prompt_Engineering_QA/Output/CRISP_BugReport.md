> **HYPOTHETICAL TRAINING EXAMPLE – not a confirmed defect**

# Bug Report

## 1. Title

Login form submits with an empty password and shows no validation feedback

## 2. Environment

| Field | Value |
|---|---|
| URL | https://business.preprod.dataflowgroup.com/en/onboarding/log-in |
| Environment | Pre-production (taken from the URL) |
| Browser and version | Not supplied |
| Operating system | Not supplied |
| Build / version | Not supplied |
| Execution date and time | Not supplied |

## 3. Preconditions

- The user is logged out.
- A registered test account exists.

## 4. Test Data

| Field | Value |
|---|---|
| Email | `<registered_test_email>` |
| Password | (empty) |

## 5. Steps to Reproduce

1. Confirm the user is logged out.
2. Open https://business.preprod.dataflowgroup.com/en/onboarding/log-in.
3. Enter `<registered_test_email>` in the Email field.
4. Leave the Password field empty.
5. Submit the login form.
6. Observe the page.

## 6. Expected Result

Based on the requirement "Email and password are mandatory": the form is not accepted with an empty password, visible validation feedback shows that the password is required, and the user stays logged out. The exact validation text is not defined in the requirement.

## 7. Actual Result

**Observed:** The form submits. No visible validation feedback appears.

**Not verified:** Whether the user was logged in, whether the page navigated, whether a login request reached the server, and any console or network errors.

**Assumption:** "Form submits" is based on what the page showed, not on network logs.

## 8. Reproducibility

3 out of 3 attempts, following the steps above. Other browsers or devices: Not supplied.

## 9. Environment

Same as section 2. Browser, operating system, build and execution time: Not supplied.

## 10. Suggested Severity (Provisional)

**Provisional severity: Medium**

Rationale: a mandatory-field check is not enforced and the user gets no feedback, which can confuse users and hide input errors. The observation does not show that a login without a password succeeds. Raise to High or Critical if investigation shows the user is authenticated with an empty password.

## 11. Attachments

| Type | Status |
|---|---|
| Screenshots | Not provided |
| Video | Not provided |
| Logs | Not provided |
