# Omnichannel Support & SLA Governance (Salesforce Service Cloud)

An end-to-end Salesforce Service Cloud solution that automates high-priority case triage, enforces refund data integrity, prevents approval-loop regressions, and provides live executive visibility into SLA and refund governance.

## Key Features Built
- **Automated Priority Escalation (Flow):** Record-triggered Flow (`High Priority Case Task`) automatically creates an *Urgent follow-up* task whenever a high-priority Case is logged, ensuring immediate agent ownership.
- **Data Integrity & Validation:** Custom Validation Rule enforces mandatory `Refund Amount` entry for all Cases categorized as `Refund`, blocking incomplete submissions before they reach finance queues.
- **Loop-Safe Refund Approval Process:** Built the `Safe Refund Approval Flow` for high-value refunds (`USD 75,000+`). Uses status-based record locking (`Not Submitted` → `Pending` → `Approved`) to route requests cleanly through Finance without triggering duplicate approval loops.
- **Executive Reporting & Dashboarding:** Built two summary reports (*Cases by Category & SLA Status* and *Refund Approval Pipeline*) powering the live *Omnichannel Support & SLA Governance* dashboard.

## End-to-End Verification
| Test Scenario | Expected Outcome | Verified Result |
| :--- | :--- | :--- |
| **Test 1:** High-Priority Case | Auto-generates *Urgent follow-up* Task | Verified on Case `00001033` (Due `25/12/2026`) |
| **Test 2:** Refund Validation | Blocks save when `Refund Amount` is blank | Verified with custom error message on `Billing` Case |
| **Test 3:** Safe Refund Approval | Locks record, routes to Finance, updates to `Approved` with no loop | Verified on Case `00001034` (`USD 75,000.00` approved cleanly) |
| **Test 4:** Governance Dashboard | Live charts reflect live case categories and approval states | Verified on *Omnichannel Support & SLA Governance* dashboard |

## Evidence Pack (Recommended Screenshots)
1. **Case `00001033`** – Auto-created *Urgent follow-up* task under Open Activities.
2. **Billing Case Modal** – Validation rule blocking blank `Refund Amount`.
3. **Case `00001034`** – Approval History showing `Approved` status with no duplicate pending loop.
4. **Omnichannel Support & SLA Governance Dashboard** – Live side-by-side report widgets.

## Tech Stack
- **Platform:** Salesforce Lightning (Service Cloud, Developer Edition)
- **Tools:** Record-Triggered Flows, Approval Processes, Validation Rules, Custom Fields, Lightning Report Builder, Dashboards

---
*Built by [@Chetan07012006](https://github.com/Chetan07012006)*