# Test Cases and Execution Results

## Summary

| Status | Count |
|---|---:|
| PASS | 29 |
| FAIL | 1 |
| BLOCKED | 0 |
| Total | 30 |

## Execution matrix

| ID | Area | Test | Expected result | Status |
|---|---|---|---|---|
| TC-001 | Login | Valid `standard_user` credentials | Inventory opens | PASS |
| TC-002 | Login | Invalid password | Clear authentication error | PASS |
| TC-003 | Login | Empty username | Username-required validation | PASS |
| TC-004 | Login | Empty password | Password-required validation | PASS |
| TC-005 | Login | Locked-out user | Locked-out error message | PASS |
| TC-006 | Inventory | Inventory loads | Six products display with required data | PASS |
| TC-007 | Inventory | Sort name A–Z | Alphabetical ascending order | PASS |
| TC-008 | Inventory | Sort name Z–A | Alphabetical descending order | PASS |
| TC-009 | Inventory | Compare `problem_user` product images with the reference account | Every product retains its matching image | **FAIL — BUG-001** |
| TC-010 | Inventory | Reapply name Z–A after navigation | Correct order is produced | PASS |
| TC-011 | Inventory | Sort price low–high | Numeric ascending price order | PASS |
| TC-012 | Inventory | Sort price high–low | Numeric descending price order | PASS |
| TC-013 | Details | Open Backpack details | Name, description, image and $29.99 price match | PASS |
| TC-014 | Details | Back to products | Inventory opens without error or state loss | PASS |
| TC-015 | Cart | Add one product from inventory | Badge becomes 1 and item appears in cart | PASS |
| TC-016 | Cart | Remove item from inventory | Badge clears and cart is empty | PASS |
| TC-017 | Cart | Add multiple products | Correct badge count and line items | PASS |
| TC-018 | Cart | Remove one item in cart | Only selected item is removed | PASS |
| TC-019 | Cart | Continue shopping | Inventory opens and cart state persists | PASS |
| TC-020 | Checkout | Begin checkout with product | Information form opens | PASS |
| TC-021 | Checkout | Submit all required information | Overview opens with correct item | PASS |
| TC-022 | Checkout | First name missing | First-name-required validation | PASS |
| TC-023 | Checkout | Last name missing | Last-name-required validation | PASS |
| TC-024 | Checkout | Postal code missing | Postal-code-required validation | PASS |
| TC-025 | Checkout | Cancel from information screen | Cart opens and item persists | PASS |
| TC-026 | Checkout | Cancel from overview screen | Inventory opens without completing order | PASS |
| TC-027 | Checkout | Verify overview totals | Item, subtotal, tax and total are consistent | PASS |
| TC-028 | Checkout | Finish order | Completion confirmation appears | PASS |
| TC-029 | Checkout | Back Home after completion | Inventory opens in expected state | PASS |
| TC-030 | Session | Logout then browser Back | Protected inventory remains inaccessible | PASS |

## Exploratory defect check

The planned suite was supplemented by a focused visual comparison using `problem_user`. All six product cards displayed the same dog image while product names and prices differed. The behavior reproduced after a clean-session rerun and is documented as BUG-001.

## Notes

- TC-014 and TC-024 initially showed unexpected session loss, but both passed controlled clean-session reruns and were closed as not reproducible.
- Full-screen execution captures are retained locally and excluded from the public repository for privacy.
