# CareTab Healthcare Platform - Manual QA Project

Manual test documentation for Epic 1 of CareTab, a healthcare platform: User Authentication and Account Management. I wrote all the cases and ran five of them by hand on the platform, and those five record what it actually did. The other thirteen are designed and not run yet.

## Scope

In scope for this cycle:

- Patient registration, including validation of the registration form
- Patient login, including failed and repeated login attempts
- Password reset by email
- The session after logout
- Basic input security on the registration and login forms

Out of scope for this cycle: the rest of the product's epics, API and mobile testing, performance and load, accessibility, and email delivery beyond confirming the message arrived.

## What is in the repository

| File | What it holds |
| --- | --- |
| `CareTab_Test_Cases.xlsx` | Three sheets: the test cases with expected and actual results, the test data, and the traceability matrix |
| `TEST_PLAN.md` | The one page plan for this cycle: scope, approach, environment, entry and exit criteria, risks |
| `README.md` | This page |

## Test coverage

18 test cases for Epic 1, grouped by area:

| Area | Test cases | Executed |
| --- | --- | --- |
| Registration and its validation | TC_AUTH_01, 02, 06, 07, 08, 09, 10, 16 | TC_AUTH_01, 02 |
| Login | TC_AUTH_03, 04, 11, 12, 13, 15 | TC_AUTH_03, 04 |
| Password reset | TC_AUTH_05, 17, 18 | TC_AUTH_05 |
| Session after logout | TC_AUTH_14 | None |

Five cases were executed against the platform and all five passed. The other thirteen were written afterwards to cover the validation, security and session cases the first five did not touch. They are marked **Designed - not executed** in the Status column, and no result is claimed for them. A case is only marked Pass when the actual result matched the expected one.

## Results

| Executed | Passed | Failed | Designed, not executed |
| --- | --- | --- | --- |
| 5 | 5 | 0 | 13 |

No defect was raised against the platform in this cycle.

## Test data

Every case points to a test data ID, for example TD_AUTH_01. The values behind each ID are in the **Test Data** sheet of `CareTab_Test_Cases.xlsx`, so a case can be run again without guessing what was typed. The executed cases used the registered patient account `patient.test@caretab.com` and the account created during the registration test, `John.doe@caretab.com`.

## Traceability

The **Traceability** sheet maps each requirement to the cases that cover it and says which of those were executed. In short:

| Requirement | Test cases | Executed |
| --- | --- | --- |
| CHP-5 Patient registration and its validation | TC_AUTH_01, 02, 06, 07, 08, 09, 10, 16 | TC_AUTH_01, 02 |
| CHP-6 Patient login and failed login handling | TC_AUTH_03, 04, 11, 12, 13, 15 | TC_AUTH_03, 04 |
| CHP-7 Password reset by email | TC_AUTH_05, 17, 18 | TC_AUTH_05 |
| Session handling after logout (no requirement ID recorded) | TC_AUTH_14 | None |
| Input security on the login and registration forms (no requirement ID recorded) | TC_AUTH_15, 16 | None |

The CHP requirement IDs come from the original test management export for Epic 1.

## How the cases were run

Manually, case by case, on the CareTab web application. Preconditions, steps, test data, expected result and actual result were recorded for each one, and priority and severity were set per case. The environment used for the executed cases is listed in `TEST_PLAN.md`.

## The working sheet

I wrote the cases in a Google Sheet first: [CareTab manual testing test cases](https://docs.google.com/spreadsheets/d/1KNjW2azMEVhJ0J42fewT5my9xOVwJP2WtT_9KsBpG5k/edit?usp=sharing). The file in this repository is the cleaned version of it: the typos are fixed, the machine generated owner column is gone, the test data table, the traceability matrix and the thirteen extra cases are added. Where the two differ, `CareTab_Test_Cases.xlsx` is the current one.
