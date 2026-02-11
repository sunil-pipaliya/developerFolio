# BSP Life Automated Online Application - Implementation Kit

This package converts the solution blueprint into executable delivery artifacts that architecture, engineering, security, and operations teams can use immediately.

## What is included
- `target-operating-model.md` - production operating model with ownership matrix.
- `apis/openapi-online-application.yaml` - API-first contract pack for customer onboarding and underwriting workflow endpoints.
- `workflows/application-lifecycle-state-machine.md` - explicit state model and transition rules.
- `workflows/underwriting-decision-table.md` - starter underwriting pre-check matrix.
- `operations/non-functional-slo-matrix.md` - measurable SLO/SLA/NFR controls.
- `operations/release-readiness-checklist.md` - go-live controls and compliance evidence checklist.
- `architecture-diagram.mmd` - mermaid logical architecture diagram source.

## How to use this kit
1. Confirm each artifact with BSP Life product owner, risk/compliance, and IT security.
2. Import `apis/openapi-online-application.yaml` into the API gateway and contract-testing pipeline.
3. Implement `workflows/*` rules in chosen BPM/rules engines (e.g., Camunda + Drools).
4. Map `operations/*` controls into deployment gates before each release.
5. Keep artifact versions aligned with production releases using semantic version tags.

## Assumptions
- Integration to enterprise systems is REST API only.
- No direct DB or file-level integrations are permitted.
- BSP Life and implementation partner share administrative governance under maker-checker controls.
