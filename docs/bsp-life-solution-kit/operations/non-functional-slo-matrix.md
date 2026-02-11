# Non-Functional SLO Matrix

| Domain | Metric | Target | Measurement window | Owner |
|---|---|---|---|---|
| Availability | Platform uptime | >= 99.9% | Monthly | Platform Ops |
| Performance | API p95 latency (read/write) | <= 2.5s | 5-min rolling | Engineering |
| Performance | Quote p95 latency | <= 5.0s | 5-min rolling | Engineering |
| Throughput | Concurrent active sessions | >= 500 baseline | Peak campaign | Engineering |
| Reliability | Failed integration call recovery | >= 99% auto-recovered | Daily | Integration Team |
| Security | Critical vulnerability remediation | <= 7 days | Continuous | Security Team |
| DR | Recovery Time Objective (RTO) | <= 4 hours | DR exercise | Platform Ops |
| DR | Recovery Point Objective (RPO) | <= 15 minutes | DR exercise | Platform Ops |
| Audit | Missing immutable audit events | 0 | Weekly | Compliance/IT |

## Monitoring implementation
- Metrics: Prometheus/Grafana or managed cloud equivalent.
- Logs: centralized structured logging pipeline with retention policy.
- Tracing: distributed tracing for API and integration call chains.
- Alerts: P1/P2 paging via incident-management platform.
