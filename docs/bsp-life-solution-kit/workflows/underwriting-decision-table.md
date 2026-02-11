# Underwriting Pre-Check Decision Table (Starter)

| Rule ID | Condition | Outcome | Action |
|---|---|---|---|
| UW-001 | Applicant age outside product range | FAIL | Block submission; show eligibility error |
| UW-002 | Sum assured exceeds non-medical threshold | REFER | Route to medical evidence required task |
| UW-003 | Occupation in high-risk class | REFER | Supervisor review mandatory |
| UW-004 | Declared critical condition present | REFER | Require medical report + underwriter manual review |
| UW-005 | Missing mandatory KYC documents | FAIL | Prevent submission until complete |
| UW-006 | Existing policy conflict from core system | REFER | Operations case investigation |
| UW-007 | Risk score <= low-risk threshold | PASS | Straight-through approval path candidate |
| UW-008 | Risk score >= reject threshold | FAIL | Provisional reject with supervisor confirmation |

## Governance notes
- Rule thresholds are product- and channel-specific and controlled in Admin Portal.
- All rule changes require maker-checker approval and version tagging.
- Rule execution traces must be retained for audit and model explainability.
