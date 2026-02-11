# Target Operating Model (TOM)

## 1) Product and platform ownership
- **Business Product Owner (BSP Life)**
  - Owns product definitions, underwriting policy, acceptance criteria, compliance sign-off.
- **Technology Platform Owner (BSP Life IT / Partner)**
  - Owns runtime reliability, integration availability, release governance, incident response.
- **Security & Compliance Owner**
  - Owns IAM policy, audit controls, retention policy, and regulatory evidence packs.

## 2) RACI summary
| Capability | BSP Life Business | BSP Life IT | Solution Provider | Compliance/Risk |
|---|---|---|---|---|
| Product setup and pricing rules | A/R | C | C | C |
| Workflow configuration | A | C | R | C |
| API gateway/security policy | C | A/R | R | C |
| User administration | A/R | R | C | C |
| Production release | C | A/R | R | C |
| Audit evidence preparation | C | C | C | A/R |

## 3) Environment model
- **DEV**: feature development + mock integrations.
- **SIT**: end-to-end API contract/integration testing.
- **UAT**: business validation, underwriting sign-off, control evidence checks.
- **PROD**: active customer onboarding with 24x7 monitoring.

## 4) Change classes
- **Standard change**: parameterized product/rule updates (no code deployment).
- **Normal change**: workflow updates requiring UAT approval.
- **Major change**: API/schema/security model changes requiring CAB and regulator-impact assessment.

## 5) Mandatory governance controls
- Dual approval (maker-checker) for:
  - role/permission changes
  - API key generation/rotation
  - product and underwriting rule publication
- Immutable audit logging for all control-plane and data-plane actions.
- Quarterly access recertification for privileged and underwriting roles.
