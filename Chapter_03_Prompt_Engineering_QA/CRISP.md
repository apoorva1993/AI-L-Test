# CRISP
<!-- CRISP - Useful when you want cocise, direct prompts with strong task control.

Context - the background or situation.
Role - The persona or expertise to act as.
Instructions - The exact task or steps to follow.
Style - The tone, format, or structure.
Parameters - Length, output type, or constraints.

TEMPLATE
Context - What is the background?
Role - Who should the model act as?
Instructions - What exactly should be done?
Style - Tone, format or structure
Parameters - Length, output type, constraints

EXAMPLE
Context - I teach Automation testing.
Role - Act as a Senior Quality Assurance Analyst.
Instructions - Explain Page Objects.
Style - Use simple bullets and beginner-friendly language.
Parameteres - 6 bullets, short, no jargon

Best for - direct Execution, faster prompting, and clean outputs. 

Key Focus - Short and practical
Best Use Cases- Execution, instructions, fast prompting
-->

**Context:**  
For a training exercise, assume I observed the following defect at https://business.preprod.dataflowgroup.com/en/onboarding/log-in:

- Requirement: Email and password are mandatory.
- Starting state: The user is logged out.
- Action: Enter a registered test email, leave the password empty, and submit the login form.
- Observation: The form submits, but no visible validation feedback appears.
- Reproducibility: 3 out of 3 attempts.
- Browser/version, operating system, build, and execution time: Not supplied.
- Screenshots, video, and logs: Not supplied.

This is a hypothetical defect, not a confirmed issue in VWO.

**Role:**  
Act as a senior QA engineer writing a clear, reproducible bug report.

**Instructions:**  
Create a bug report with:
1. Title
2. Environment
3. Preconditions
4. Test Data
5. Steps to Reproduce
6. Expected Result
7. Actual Result
8. Reproducibility
9. Environment
10. Suggested Severity and rationale
11. Attachments

Base the expected result on the mandatory-password requirement. Do not invent the exact validation text. Distinguish observed behavior from assumptions. Label severity as provisional.

Create the final result here C:\Users\apoorvabaranwal_data\Documents\AI-L-Test\Chapter_03_Prompt_Engineering_QA\Output in docx and md format

**Style:**  
Use concise, factual language and numbered reproduction steps. Write for a developer who has not seen the issue.

**Parameters:**  
- Produce one bug report.
- Keep it under 500 words.
- Use placeholders for account details.
- Mark missing environment details as “Not supplied.”
- Mark attachments as “Not provided.”
- Clearly label the report “Hypothetical training example.”