# SauceDemo Manual Web QA Project

Independent manual testing project for the public [SauceDemo](https://www.saucedemo.com/) e-commerce training application.

## Objective

Demonstrate a complete, evidence-based manual QA workflow: scope definition, risk assessment, test design, execution, defect reporting, and release recommendation.

## Test results

| Metric | Result |
|---|---:|
| Test cases executed | 30 |
| Passed | 29 |
| Failed | 1 |
| Blocked | 0 |
| Pass rate | 96.7% |

One reproducible product-image defect was confirmed for `problem_user`. Two initially suspected issues were closed as not reproducible after controlled reruns.

**Release recommendation:** GO WITH KNOWN ISSUE.

## Project artifacts

- [Test plan](test-plan.md)
- [Test cases and execution results](test-cases.md)
- [Defect reports](defect-reports.md)
- [Test summary and release recommendation](test-summary.md)
- [Actual defect evidence](BUG-001-problem-user-product-images.jpg)
- [Expected reference evidence](REFERENCE-standard-user-product-images.jpg)

## Scope

- Authentication and validation messages
- Product inventory and sorting
- Product details
- Cart management
- Checkout and order completion
- Session and navigation behavior
- Basic usability and visual consistency

## Environment

- Application: SauceDemo / Swag Labs
- Browsers: Chromium-based browser and Safari on macOS
- Test accounts: application-provided training accounts
- Test type: manual functional, negative, boundary, exploratory, and compatibility testing

## Evidence policy

Only application-only, privacy-safe images are published. Full-screen execution captures containing unrelated desktop content are retained locally and excluded from this public repository.

## Disclaimer

This is an independent portfolio project. It is not affiliated with, endorsed by, or produced for Sauce Labs.
