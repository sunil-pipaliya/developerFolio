# BSP Life (Fiji) Limited
## Automated Online Application Solution (Life & Health Insurance)

## 1. Solution Overview

### Purpose and business outcomes
- Deliver a secure, mobile-first online application platform that digitizes customer onboarding for Life and Health insurance products.
- Reduce application turnaround time by automating eligibility checks, validations, and internal workflow routing.
- Improve data quality and straight-through processing by enforcing business rules at point of capture.
- Strengthen compliance readiness with complete auditability, role-based controls, and regulatory reporting outputs.

### Target users
- **External customers / proposers**
  - Submit new applications from mobile or desktop.
  - Upload required identity, medical, and supporting documents.
  - Save drafts and track application progress.
- **Internal business users**
  - Underwriters: risk assessment, additional info requests, approvals/rejections.
  - Supervisors: oversight, escalations, SLA monitoring, final authorization.
  - Operations: data quality checks, case handling, handoff coordination.
- **System administrators (BSP Life + solution provider)**
  - User and access management.
  - Product, rule, and workflow configuration.
  - API key lifecycle management, feature controls, and audit visibility.

### Supported products
- Configurable Life and Health products through metadata-driven product definitions:
  - Individual life, term, savings-linked plans (where applicable).
  - Health and medical riders/plans.
  - Add-on benefits and optional riders.
- Product eligibility, pricing parameters, underwriting triggers, and document requirements configurable without code release for standard changes.

### Key benefits
- **Speed:** reduced cycle time through automated checks and workflow orchestration.
- **Accuracy:** data validation and rule enforcement at entry.
- **Compliance:** end-to-end audit trail, data protection controls, and policy governance.
- **Scalability:** modular service architecture, API-first integrations, and cloud scaling.

---

## 2. Functional Modules

### 2.1 Customer Online Application Portal
- Responsive UI (mobile-first) supporting modern browsers and low-bandwidth optimization.
- Guided multi-step online application forms:
  - Customer details
  - Proposer details
  - Beneficiary details
  - Product selection and coverage options
  - Dynamic quotations
- Real-time validation and contextual business rules (field-level and cross-field).
- Secure document upload:
  - National ID/passport
  - Medical declarations and reports
  - Proof-of-address and supporting documentation
- Save draft and resume:
  - Secure session persistence
  - Resumable via OTP/email-link authentication
- Application tracking:
  - Reference number generation
  - Status milestones and pending actions

### 2.2 Business Rules & Validation Engine
- Centralized, configurable rules service for:
  - Eligibility checks by age, residency, product, and coverage limits.
  - Mandatory field validation and document completeness checks.
  - Product constraints (sum assured ranges, rider dependencies, occupation factors).
  - Underwriting pre-check triggers (medical, financial, fraud indicators).
- Rule versioning and effective-date support for change governance.
- Sandbox mode for rule testing before production activation.

### 2.3 Workflow & Approval Engine
- BPM-style configurable process flows for all application states.
- Core state transitions:
  - Draft → Submitted → Under Review → Approved / Rejected
  - Optional loopbacks for “Additional Information Required”.
- Role-driven task assignment and queue management.
- SLA tracking with alerts for overdue cases.
- Escalation and supervisory override controls with mandatory reason capture.

### 2.4 Internal Staff Portal
- Role-based dashboards for Underwriter, Supervisor, and Operations personas.
- Features:
  - Search and filter applications.
  - View complete application packet + document set.
  - Approve, reject, or request additional information.
  - Internal comments, disposition notes, and decision rationale capture.
- Audit visibility:
  - Full timeline of user actions, status transitions, and changes.

### 2.5 Admin Portal (Critical Requirement)
- Dedicated administration workspace for BSP Life and authorized solution provider teams.
- Core capabilities:
  - Manage BSP Life business customers and organizational entities.
  - Create/manage internal users (invite, activate/deactivate, reset access).
  - Assign roles, permission groups, and scoped access by business unit.
  - Generate, rotate, and revoke API keys/credentials for integrated services.
  - Configure product catalog, rule sets, underwriting thresholds, and workflows.
  - Feature flags per business unit/channel (enable/disable capabilities).
  - View operational logs, security events, and immutable audit trails.
- Governance:
  - Maker-checker controls for critical configuration changes.
  - Version history and rollback for configuration artifacts.

### 2.6 Integration Layer
- API-only integration architecture (no DB/file-level coupling).
- Secure RESTful connectivity to:
  - Core Policy Administration System
  - Underwriting systems
  - CRM platforms
- API gateway pattern enforcing:
  - OAuth2/OIDC token validation
  - Rate limiting and throttling
  - Request/response schema validation
  - API analytics and anomaly detection
- Reliability features:
  - Retry policies with exponential backoff
  - Circuit breaker for downstream instability
  - Idempotency keys for safe resubmissions
  - Dead-letter/error queue for integration exceptions

### 2.7 Reporting & Audit Module
- Operational reporting:
  - Application volumes by product/channel/time period.
  - Turnaround time, queue aging, and SLA compliance.
  - Approval/rejection rates and reason-code analysis.
- User and security reporting:
  - Login activity, privilege changes, API key events.
  - User action logs by case.
- Compliance outputs:
  - Audit-ready event history and control evidence.
  - Exportable reports in PDF and CSV.
- Scheduled and on-demand report generation with access controls.

---

## 3. Non-Functional Requirements

### Performance
- Target p95 response time:
  - < 2.5 seconds for standard UI/API interactions.
  - < 5 seconds for quote calculations with complex rule evaluation.
- Concurrency baseline:
  - Minimum 500 concurrent customer sessions at launch, scalable to 5x during campaign peaks.

### Availability & uptime
- Production service availability target: **99.9%** monthly uptime.
- Zero-downtime deployment strategy for minor releases.

### Scalability
- Horizontal auto-scaling of stateless services.
- Queue-based decoupling for heavy/long-running integration tasks.

### Disaster recovery & backups
- Defined RTO/RPO targets (e.g., RTO ≤ 4 hours, RPO ≤ 15 minutes).
- Automated daily full backup + point-in-time recovery for transactional data.
- Regular DR drills with evidence capture.

### Logging & monitoring
- Centralized logs, metrics, and distributed tracing.
- Real-time alerting for API failures, workflow backlog, auth anomalies, and SLA breaches.
- Security incident dashboard for SOC/operations teams.

---

## 4. Security, Data & Compliance

### Hosting model
- Cloud-first deployment in a region with strong enterprise support and acceptable latency to Fiji (e.g., Australia/Singapore), with data-residency controls defined by BSP Life policy and regulator expectations.
- Segregated environments: Dev, SIT, UAT, Prod, and dedicated management boundaries.

### Data encryption
- In transit: TLS 1.2+ (prefer TLS 1.3), HSTS, secure ciphers only.
- At rest: AES-256 for databases, object storage, and backups.
- Key management via managed KMS/HSM with key rotation policies.

### Identity & access management
- Enterprise IAM with SSO (OIDC/SAML) for internal users and MFA enforcement.
- Customer authentication via OTP + risk-based controls.
- Privileged access management for administrators.

### Role-based access control
- Fine-grained RBAC/ABAC:
  - Function-level permissions
  - Data-scope restrictions by role/business unit
  - Least privilege and periodic access recertification

### Audit logging
- Immutable audit records for:
  - Authentication/authorization events
  - Data changes (before/after)
  - Workflow actions and approvals
  - Administrative configuration changes
- Time-synchronized logs and tamper-evidence controls.

### Regulatory & privacy compliance alignment
- Align controls to insurance-sector obligations and Fiji privacy expectations, including:
  - Lawful purpose limitation and data minimization
  - Consent capture and records
  - Retention/disposal policy enforcement
  - Data subject request handling workflows
  - Breach detection and notification procedures
- Maintain evidence packs for external and internal audits.

---

## 5. System Architecture

### Logical architecture components
- **Frontend layer**
  - Customer portal (web/mobile responsive)
  - Internal staff portal
  - Admin portal
- **Backend services layer**
  - Application service
  - Quotation service
  - Rules/validation service
  - Workflow/orchestration service
  - Document management service
  - Notification service
- **API gateway layer**
  - External/internal API routing
  - AuthN/AuthZ enforcement
  - Traffic governance and observability
- **Integration services layer**
  - Policy admin connector
  - Underwriting connector
  - CRM connector
  - Async messaging/error handling components
- **Security & authentication services**
  - IAM/SSO/MFA
  - API token service
  - Secrets & key management
- **Reporting & logging layer**
  - Reporting data mart/read model
  - Audit event store
  - SIEM/monitoring stack

### Text-based architecture diagram description
1. **Users** (Customers, Underwriters, Supervisors, Ops, Admins) access portals over HTTPS.
2. Requests pass through **WAF + API Gateway** for security inspection, authentication, rate limiting, and routing.
3. **Portal frontends** call **backend microservices** through secure API endpoints.
4. **Business Rules Engine** validates application data and returns eligibility/underwriting pre-check outcomes.
5. **Workflow Engine** manages case state transitions, tasks, SLAs, and approvals.
6. **Document Service** stores encrypted files in secure object storage and records metadata in transactional DB.
7. **Integration Services** call external enterprise systems via REST APIs only (Policy Admin, Underwriting, CRM).
8. **Event bus/queue** handles asynchronous retries, notifications, and resilience patterns.
9. **Reporting & Audit services** consume operational events and produce dashboards/reports.
10. **Security services** (IAM, KMS, SIEM) provide centralized identity, encryption keys, and threat monitoring.

---

## 6. Technology Stack (Suggested)

### Frontend
- React + TypeScript (or Angular if BSP Life standard)
- Component library with accessibility support (e.g., MUI)
- Form engine with schema-based validation
- PWA capabilities for mobile-friendly access

### Backend
- Java (Spring Boot) or .NET (ASP.NET Core) for enterprise robustness
- Node.js service acceptable for non-core orchestration or notifications
- BPM/workflow engine (Camunda/Flowable) for configurable process control
- Rules engine (Drools or managed rules platform)

### Database & storage
- PostgreSQL (transactional)
- Redis (session/cache/rate-limit support)
- Object storage (encrypted) for document repository
- Optional analytics warehouse/read replica for reporting workloads

### Authentication & security
- Enterprise IdP (Azure AD/Okta/Keycloak depending on BSP standards)
- OAuth2/OIDC, JWT introspection/validation
- MFA for internal privileged roles
- Secrets/KMS via cloud-native managed service

### API management
- Managed API gateway (AWS API Gateway / Azure APIM / Kong Enterprise)
- Service mesh optional for advanced traffic policy and mTLS east-west

### Hosting & CI/CD
- Containerized deployment on Kubernetes (EKS/AKS/GKE or managed K8s)
- CI/CD pipeline (GitHub Actions/Azure DevOps/GitLab CI)
- IaC (Terraform/Bicep) + policy-as-code guardrails
- Blue/green or canary deployment strategy

### Pacific-region suitability considerations
- Region selection optimized for latency and compliance posture for Fiji operations.
- CDN and edge caching for static assets to improve customer experience.
- Offline-tolerant UX patterns for intermittent connectivity scenarios.

---

## 7. Implementation Phases

1. **Discovery & requirements confirmation**
   - Stakeholder workshops, process mapping, compliance/control baseline, integration contract definition.
2. **UX/UI design**
   - Customer journey design, multilingual/accessibility considerations, prototype validation.
3. **Core platform development**
   - Portal builds, rules/workflow foundations, admin module core features.
4. **Integration development**
   - API gateway setup, connector implementation, contract and resilience testing.
5. **Security & compliance testing**
   - VA/PT, IAM control checks, audit-trail validation, encryption and key management validation.
6. **User acceptance testing**
   - Business scenario testing, underwriting operations sign-off, admin process sign-off.
7. **Production deployment**
   - Cutover planning, runbook execution, hypercare monitoring.
8. **Post-launch support & optimization**
   - KPI reviews, tuning, backlog delivery for enhancements.

---

## 8. Training & Post-Launch Support

### Training
- **Admin training:** user management, role setup, product/rule/workflow configuration, API key governance.
- **Staff training:** case processing workflows, underwriting actions, escalation handling.
- **Operations training:** monitoring dashboards, incident triage, SLA tracking.

### Documentation
- System admin guide
- User operation manuals (by role)
- Integration/API contract documentation
- Security and compliance control matrix
- DR/BCP runbooks

### Support model
- Multi-tier support:
  - L1 service desk
  - L2 application support
  - L3 engineering/vendor support
- Hypercare (first 4–8 weeks) with daily operational review.

### SLA options (illustrative)
- P1 critical incident response: ≤ 30 minutes
- P2 high incident response: ≤ 2 hours
- P3 medium incident response: ≤ 8 business hours
- Monthly service reporting and governance cadence

---

## 9. Value-Added Services (Optional)

- Executive analytics dashboard with funnel performance, conversion, and risk indicators.
- AI-assisted underwriting pre-check recommendations (human-in-the-loop, explainable outputs).
- SMS/Email/WhatsApp notification orchestration for application updates and reminders.
- eKYC integrations (where available) for identity verification acceleration.
- Digital signature support for declarations and consent records.
- Future native mobile app readiness via shared API and authentication platform.
- A/B testing framework for customer journey optimization.

---


## 10. Build-Ready Delivery Artifacts

To support immediate implementation, a detailed execution kit is provided at `docs/bsp-life-solution-kit/` containing:
- API contracts (`apis/openapi-online-application.yaml`)
- Lifecycle and underwriting workflow definitions (`workflows/*`)
- Measurable non-functional SLO matrix and production readiness checklist (`operations/*`)
- Mermaid architecture diagram source (`architecture-diagram.mmd`)
- Target operating model and ownership baseline (`target-operating-model.md`)

These artifacts are intended to be version-controlled and promoted with each release to ensure architecture, compliance, and delivery alignment.

---

## Recommended Governance Model
- Establish a joint BSP Life–solution provider steering committee.
- Monthly architecture and risk review board.
- Quarterly compliance control attestation and DR validation.
- Change advisory process for product/rule/workflow updates with approval checkpoints.

