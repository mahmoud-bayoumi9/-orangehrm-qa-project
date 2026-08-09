
# OrangeHRM QA Testing Project

Manual QA testing project for the [OrangeHRM Open Source Demo](https://opensource-demo.orangehrmlive.com/web/index.php/) application — covering test planning, test case design, execution, and defect reporting.

## Project Structure

```
.
├── test-plan/
│   └── OrangeHRM_Test_Plan.docx        # Scope, approach, schedule, entry/exit criteria
├── test-cases/
│   └── Test_Cases_Corrected.xlsx       # Admin & PIM module test cases (Pass/Fail tracked)
├── bug-reports/
│   └── OrangeHRM_Bug_Report.docx       # Logged defects with repro steps
└── screenshots/                        # Evidence for bugs / test execution
```

## Application Under Test

- **URL:** https://opensource-demo.orangehrmlive.com/web/index.php/
- **Test accounts:** Admin / admin123 (publicly documented demo credentials)
- **Browsers covered:** Chrome (primary), Firefox, Edge

## Modules Covered

- Admin (User Management)
- PIM (Employee records)
- *(Leave, Time, Recruitment, My Info — planned, see test-plan)*

## Known Issues (see bug-reports/)

| ID | Title | Severity | Status |
|----|-------|----------|--------|
| BUG-001 | Admin User Search accepts special characters in Username field with no validation | Medium | Open |
| BUG-002 | Admin User Search accepts numeric-only input in Username field with no validation | Medium | Open |
| BUG-003 | PIM "Add Employee" empty-form validation message field name inconsistency | Low | Needs Verification |

## How to Use

1. Open `test-plan/` for scope and approach before executing a new test cycle.
2. Track execution in `test-cases/` (Pass/Fail per test case).
3. Log any failures found as a new entry in `bug-reports/`.

## Status

Work in progress — Admin and PIM modules covered so far.
