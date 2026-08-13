# Defect Reports

## BUG-001 — Product images do not correspond to products for `problem_user`

| Field | Value |
|---|---|
| Status | Open / Reproducible |
| Severity | Medium |
| Priority | Medium |
| Environment | SauceDemo public training site; Safari and Chromium-based browser on macOS |
| Reproducibility | 2/2 controlled attempts |

### Preconditions

- User is logged out.
- Application-provided `problem_user` account is available.

### Steps to reproduce

1. Open SauceDemo.
2. Log in as `problem_user` using the application-provided password.
3. Review all six product cards on the inventory page.

### Expected result

Each product card displays an image corresponding to its product name.

### Actual result

All six product cards display the same dog image although the names and prices describe different products.

### Impact

Customers cannot reliably identify products visually. This reduces trust and can lead to selection errors.

### Evidence

- [Actual behavior — problem_user](BUG-001-problem-user-product-images.jpg)
- [Reference behavior — standard_user](REFERENCE-standard-user-product-images.jpg)

---

## BUG-002 — Unexpected logout after Back to products

| Field | Value |
|---|---|
| Status | Closed — Not Reproducible |
| Initial observation | User was redirected to login after using Back to products |
| Controlled rerun | Passed in a clean authenticated session |
| Disposition | No active defect; retain as an execution observation |

---

## BUG-003 — Unexpected session loss during postal-code validation

| Field | Value |
|---|---|
| Status | Closed — Not Reproducible |
| Initial observation | Session ended before validation result could be assessed |
| Controlled rerun | Correct `Error: Postal Code is required` message displayed |
| Disposition | No active defect; retain as an execution observation |

## Evidence policy

Only privacy-safe, application-only evidence is published. Full-screen captures containing unrelated desktop content are retained locally.
