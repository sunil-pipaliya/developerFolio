# Application Lifecycle State Machine

## States
- `DRAFT`
- `SUBMITTED`
- `UNDER_REVIEW`
- `INFO_REQUIRED`
- `APPROVED`
- `REJECTED`
- `CANCELLED`

## Transition rules
| From | To | Trigger | Role | Guard conditions |
|---|---|---|---|---|
| DRAFT | SUBMITTED | submitApplication | Customer | mandatory fields completed, required documents attached |
| SUBMITTED | UNDER_REVIEW | assignToQueue | System | business rules pre-check passed |
| UNDER_REVIEW | INFO_REQUIRED | requestMoreInfo | Underwriter | missing/unclear risk evidence |
| INFO_REQUIRED | UNDER_REVIEW | customerResubmits | Customer/System | all requested information received |
| UNDER_REVIEW | APPROVED | approve | Underwriter/Supervisor | underwriting threshold met; supervisor approval when required |
| UNDER_REVIEW | REJECTED | reject | Underwriter/Supervisor | policy/eligibility/risk constraints breached |
| DRAFT | CANCELLED | expireDraft | System | inactivity > configured retention window |
| INFO_REQUIRED | CANCELLED | expirePendingInfo | System | no response within SLA window |

## SLA timers
- Submission intake to first underwriting touch: <= 4 business hours.
- Information request turnaround (customer response): <= 5 business days.
- Underwriter final decision after complete data: <= 2 business days.

## Audit requirements
- Every transition must store:
  - actorId
  - actorRole
  - timestamp (UTC)
  - transition reason code
  - before/after payload hash
