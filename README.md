# CareTab Healthcare Platform - Manual QA Project

CareTab is a healthcare platform I made up as a practice scenario: a patient registers, logs in, and resets a password. There is no application behind it, so nothing in this repository has been executed. What is here is the documentation I would produce for that epic: 18 test cases with expected results, the test data behind them, a one page test plan, and a traceability matrix.

I would rather say that plainly than leave a green column that means nothing. Every case is marked Designed, and the Actual Result column is empty, because a result belongs there only after a case has actually been run.

## Scope

In scope for this scenario:

- Patient registration, including validation of the registration form
- Patient login, including failed and repeated login attempts
- Password reset by email
- The session after logout
- Basic input security on the registration and login forms

Out of scope: the rest of the product's epics, API and mobile testing, performance and load, accessibility, and email delivery beyond confirming the message arrived.

## What is in the repository

| File | What it holds |
| --- | --- |
| `CareTab_Test_Cases.xlsx` | Three sheets: the test cases with expected results, the test data, and the traceability matrix |
| `TEST_PLAN.md` | The one page plan for this scenario: scope, approach, environment, entry and exit criteria, risks |
| `README.md` | This page |

## Test coverage

18 test cases for Epic 1, grouped by area:

| Area | Test cases |
| --- | --- |
| Registration and its validation | TC_AUTH_01, 02, 06, 07, 08, 09, 10, 16 |
| Login | TC_AUTH_03, 04, 11, 12, 13, 15 |
| Password reset | TC_AUTH_05, 17, 18 |
| Session after logout | TC_AUTH_14 |

The cases cover the happy path, the negative and boundary cases around it, and the input security cases a login form attracts. Five were the first draft. The other thirteen were added to close the gaps in that draft: required fields, email format, password rules, confirm password, duplicate phone, unknown email, empty login fields, repeated failed logins, the session after logout, SQL injection, script input, and two cases on the reset link.

## Status

Designed only. No case in this repository has been executed against a real application, so there is no pass or fail result to report, and no defect log. When there is an application to test, the results go into the Actual Result column and the Status column follows from them.

## Test data

Every case points to a test data ID, for example TD_AUTH_01. The values behind each ID are in the **Test Data** sheet of `CareTab_Test_Cases.xlsx`, so a case can be run without guessing what to type: valid registration data, an existing account, a wrong password, the invalid email formats, the weak passwords, the duplicate phone number, the unregistered addresses, the SQL injection strings and the script payload.

## Traceability

The **Traceability** sheet maps each requirement to the cases that cover it. In short:

| Requirement | Test cases |
| --- | --- |
| CHP-5 Patient registration and its validation | TC_AUTH_01, 02, 06, 07, 08, 09, 10, 16 |
| CHP-6 Patient login and failed login handling | TC_AUTH_03, 04, 11, 12, 13, 15 |
| CHP-7 Password reset by email | TC_AUTH_05, 17, 18 |
| Session handling after logout (no requirement ID recorded) | TC_AUTH_14 |
| Input security on the login and registration forms (no requirement ID recorded) | TC_AUTH_15, 16 |

The CHP requirement IDs come from the Jira project I used for the scenario.

## How the cases would be run

Manually, case by case, on the application under test. For each one the preconditions, the numbered steps, the test data, the expected result and the actual result are recorded, with a priority and a severity. A case is marked Pass only when the actual result matches the expected one; anything else is logged as a defect and linked from the case. `TEST_PLAN.md` lists what the run needs before it can start.

## The working sheet

I wrote the cases in a Google Sheet first: [CareTab manual testing test cases](https://docs.google.com/spreadsheets/d/1KNjW2azMEVhJ0J42fewT5my9xOVwJP2WtT_9KsBpG5k/edit?usp=sharing). It holds the same 18 cases, the test data, the traceability matrix and the test plan. The spreadsheet and the file here are kept in step.
