# STAR
<!-- STAR - Useful When you want structured answers, interview-style reasoning, or step-by-step response framing 
Situation - The context of back ground
Task - The goal or what needs to be done
Action - The specific steps or approach
Result- The expected final outcome or format


TEMPLATE
Situation - What is happening?
Task - What needs to be done?
Action - What should the modal do?
Result - What should be final Output look like?

EXAMPLE
Situation - I am a senior QA engineer preparing for the interview
Task - I want to explain API Testing clearly
Action - Give me a simple answer with one example
Result- A 5 bullet response in easy English

Best for - Structured answer and role-based scenarios 

Key Focus - Structured Thinking
Best Use Cases- Interviews Scenarios, Guided answers
-->

**Situation:** I am Senior QA Engineer and preparing Test cases for login page of partner portal https://business.preprod.dataflowgroup.com/en/onboarding/log-in

Assume the below requirement-

1- Only register user can login successfully if the email and password is correctly entered
2- If email is incorrect and password is correct then toast message apears on login as "Invalid Credentials".
3- If email is correct and password is incorrect then toast message apears on login as "Invalid Credentials".
4- Check the Error message for blank email and correct password then error "Email ID is invalid" on clicking on Login
5- Check the Error message for valid email and blank password then error "Enter the password" on clicking on Login

**Task:** Create a functional test plan using template C:\Users\apoorvabaranwal_data\Documents\AI-L-Test\Chapter_03_Prompt_Engineering_QA\TestPlanTemplate.md and add the testPlan here C:\Users\apoorvabaranwal_data\Documents\AI-L-Test\Chapter_03_Prompt_Engineering_QA\Output\STAR_TestPlan.md

**Action:** Define the Obsectives, Scope, and Testing Approach

Cover Valid login, Invalid credentials, Empty Fields, access to the dashboard after login

Include positive, negative, and boundary scenarios where the supplied requirements support them.

Define test environment needs, test data, entry criteria, exit criteria, deliverables, and risks.

Mark unspecified behavior as “Requires clarification.” Do not invent password rules, exact error messages, or session timeouts.

**Result:** Return a test plan containing
Test Plan ID and Title Objective In Scope and Out of Scope Test Approach Test Scenarios Environment and Test Data Entry and Exit Criteria Deliverables Risks and Open Questions