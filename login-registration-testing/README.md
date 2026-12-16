# Login & Registration Module – Manual Testing Project

A practice software testing project where I planned, designed and executed test cases for the **login and registration module** of a small web application. It covers sign-up, login, logout, forgot/reset password and session behaviour.

> **Project type:** Academic / practice project. The application under test is a simple demo app included in this repository, built only so the testing can be repeated by anyone.

**Live demo:** `https://<your-github-username>.github.io/login-registration-testing/` (replace with your username after enabling GitHub Pages)

## What I tested

| Module | What was covered |
|--------|------------------|
| Registration | Field validations for name, email, phone, password, confirm password and terms checkbox |
| Login | Valid and invalid credentials, blank fields, case-insensitive email, account lock after 3 failed attempts |
| Session | Logout, browser Back button after logout, opening the dashboard without logging in |
| Forgot / Reset password | Reset flow, weak or mismatched passwords, unlocking a locked account |
| UI | Labels, alignment, tab order, responsive layout, cross-browser behaviour |

## Testing types

Manual · Functional · Smoke · Regression · UI / Usability · Negative · Boundary Value Analysis · Equivalence Partitioning · Cross-Browser

## Tools

Microsoft Excel (test documentation) · JIRA-style defect reporting (bug sheet in Excel) · Chrome DevTools (inspecting messages, device mode, storage)

## Test design techniques used

- **Boundary value analysis** – name (1, 2, 50, 51 characters), phone (9, 10, 11 digits), password (7, 8, 20, 21 characters)
- **Equivalence partitioning** – valid and invalid classes for every input field
- **Negative testing** – blank fields, wrong credentials, injection-style input, duplicate email

## Repository structure

```
login-registration-testing/
├── index.html                   # Demo application under test
├── docs/
│   └── Requirements.md          # Requirements and expected messages
├── test-documentation/
│   └── Login_Registration_Test_Documentation.xlsx
│       ├── Summary              # Auto-calculated pass/fail and defect counts
│       ├── Requirements
│       ├── Test Scenarios       # 14 scenarios
│       ├── Test Cases           # 51 test cases
│       ├── Bug Report           # Defect log
│       └── RTM                  # Requirement Traceability Matrix
└── screenshots/                 # Evidence for bugs and test runs
```

## How to run the application

**Online:** open the live demo link above.

**Locally:**
1. Download or clone this repository.
2. Open `index.html` in Chrome, Firefox or Edge. No installation is needed.
3. Test data is stored in the browser only (localStorage). To reset it, clear site data in DevTools → Application.

## How the testing was done

1. Read the requirements in `docs/Requirements.md` and wrote test scenarios.
2. Wrote detailed test cases (steps, test data, expected result) in the **Test Cases** sheet.
3. Executed the cases and filled in **Actual result** and **Status** (Pass / Fail / Blocked).
4. Logged every failure in the **Bug Report** sheet with steps to reproduce, severity, priority and a screenshot.
5. Retested fixed bugs, then ran smoke and regression checks.
6. Reviewed the **Summary** sheet for the final execution status.

## Results

See the **Summary** sheet in the Excel file for the latest numbers.

<!-- Fill this in after you execute the tests, using only real numbers from the Summary sheet.
Example: "Executed 51 test cases: X passed, Y failed. Logged Z defects." -->

## What I learned

- How to turn requirements into scenarios and test cases, and trace them with an RTM
- How boundary value analysis and equivalence partitioning reduce the number of test cases without losing coverage
- Writing clear defect reports that a developer can reproduce
- The bug life cycle: New → Open → Fixed → Retest → Closed

## Author

**Neetu Vishwakarma** – B.Tech in Computer Science (AIML)
