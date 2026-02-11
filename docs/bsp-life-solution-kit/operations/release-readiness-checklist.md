# Release Readiness Checklist (Production)

## Architecture and integration
- [ ] API contracts versioned and published in gateway developer portal.
- [ ] Contract tests passing for Policy Admin, Underwriting, and CRM connectors.
- [ ] Retry/circuit-breaker/idempotency behavior validated under fault injection.

## Security and compliance
- [ ] TLS and certificate hardening validated.
- [ ] MFA and privileged access controls tested.
- [ ] Data encryption at rest/in transit controls verified.
- [ ] Audit log immutability and time synchronization validated.
- [ ] Retention and data deletion policy automation confirmed.

## Functional readiness
- [ ] End-to-end customer application journey passed (draft -> decision).
- [ ] Admin portal critical functions validated (user roles, API key lifecycle, feature flags).
- [ ] SLA timers and escalation workflows validated.

## Operational readiness
- [ ] Runbooks approved: incident response, rollback, DR, and key rotation.
- [ ] Dashboards and alerts configured with on-call ownership.
- [ ] Backup restore and DR drill evidence captured.

## Business readiness
- [ ] UAT sign-off from BSP Life underwriting and operations.
- [ ] Training completed for admin and staff user groups.
- [ ] Hypercare support plan and escalation matrix approved.
