# Test Plan

## Project

SauceDemo Manual Web QA Project

## Status

Complete — Version 1.0

## Purpose

Evaluate the core e-commerce flow and document an evidence-based release recommendation for the public SauceDemo training application.

## In scope

- Login and authentication validation
- Inventory display and sorting
- Product details
- Cart operations
- Checkout validation and order completion
- Logout and protected-page behavior
- Basic usability and visual consistency

## Out of scope

- Payment processing
- Backend, database, and internal API testing
- Performance and load testing
- Security penetration testing
- Accessibility audit
- Native mobile applications

## Approach

1. Define risks and expected behavior.
2. Design 30 traceable manual test cases.
3. Execute positive, negative, boundary, state-transition, and exploratory tests.
4. Record PASS/FAIL results and reproduce suspected defects.
5. Compare behavior in a Chromium-based browser and Safari on macOS.
6. Summarize residual risk and issue a release recommendation.

## Entry criteria

- Public application is reachable.
- Application-provided training credentials are available.
- Supported test browsers are available.

## Exit criteria

- All 30 planned cases executed.
- Failed cases investigated and documented.
- Suspected defects rerun to determine reproducibility.
- Test summary and release recommendation completed.

## Risks

- Public training environment may change without notice.
- Application-provided special users intentionally demonstrate defective behavior.
- No access to requirements, source code, backend logs, or production analytics.

## Deliverables

- Test plan
- Test cases and results
- Defect reports
- Privacy-safe evidence
- Test summary and release recommendation
