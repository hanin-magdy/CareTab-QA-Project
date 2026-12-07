# Test Plan - Epic 1: User Authentication and Account Management

## Objective

Check that a patient can create an account, log in, and reset a password on CareTab, and that the platform rejects the invalid and unsafe input these flows attract.

## Scope

In scope: registration (valid data, duplicate email, duplicate phone, empty and invalid fields, password rules, confirm password mismatch), login (valid, wrong password, unknown email, empty fields, repeated failures), password reset (request, unregistered email, link reuse), the session after logout, and SQL injection and script input on the login and registration forms.

Out of scope: the rest of the product's epics, API and mobile testing, performance and load, accessibility, and email delivery beyond confirming the message arrived.

## Approach

Manual, black box, one case at a time. Each case carries preconditions, numbered steps, the test data used, the expected result and the actual result, plus a priority and a severity. A case is marked Pass only when the actual result matches the expected one. Anything else is logged as a defect and linked from the case.

## Environment

| Item | Value |
| --- | --- |
| Application | CareTab healthcare platform, web interface |
| URL | Not recorded in this cycle |
| Browser | Not recorded in this cycle |
| Operating system | Not recorded in this cycle |
| Build | Hosted application, no build number was published |
| Test data | Test Data sheet in `CareTab_Test_Cases.xlsx` |
| Account used | One registered patient account plus the addresses listed in the test data |

## Entry criteria

- The authentication epic is deployed to the environment under test.
- A registered patient account exists and its credentials are known.
- The registration, login and forgot password pages are reachable.

## Exit criteria

- Every case in the test case file has a status: Pass, Fail, or Designed - not executed.
- Every failed case has a defect with steps, expected result and actual result.
- No open blocker or critical defect is left in the registration, login or reset flow.

## Risks

- Reset email delivery depends on the platform's mail provider, so a slow email can look like a product failure.
- Lockout and throttling behaviour can lock the test account out of the environment for the rest of the cycle.
- Test data on a shared environment may already exist from someone else, so the duplicate email and phone checks need fresh values on every run.
- The injection and script input cases can only run on a test environment with the owner's permission, never on production.

## Deliverables

- `CareTab_Test_Cases.xlsx`: the cases, the test data and the traceability matrix
- Defect entries, linked from the affected case, when a case fails
- This plan

## Effort

Five cases written and executed in the first pass. Thirteen more designed in the second pass to close the coverage gaps. The second pass is not executed yet.
