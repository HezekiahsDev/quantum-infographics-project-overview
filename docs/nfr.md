# Non-Functional Requirements (MVP-0)

## Performance
| Area | Target | Metric | Notes |
|------|--------|--------|-------|
| Initial Landing (P95) | < 2.0s TTI | Web vitals | CDN + edge cache |
| Auth Page Load (P95) | < 2.5s | TTFB + contentful paint |  |
| Listing Search Response (P95) | < 500ms | API latency | Index & caching |
| Message Send → Display (P95) | < 2s | RTT | WebSocket / RT infra |
| Agreement Draft Generation | < 1.2s | API latency | Pre-render templates |

## Scalability
- Horizontal scale stateless services (container orchestration or serverless where suitable).
- Read-heavy patterns: search index + read replicas.
- Target 10k DAU baseline; design for 10x without re-architecture.

## Availability & Reliability
| Aspect | Target |
|--------|--------|
| Uptime (core APIs) | 99.5% MVP, roadmap 99.9% |
| RPO | < 15 min |
| RTO | < 60 min |
| Error Budget | 0.5% of requests per month |

## Security
- JWT auth (15m access, refresh 24h) or Cognito/Auth0 managed.
- Encrypt PII & media at rest (KMS-managed keys).
- WAF + basic bot mitigation.
- Principle of least privilege IAM.
- Audit trail for admin actions (immutable log storage).

## Privacy & Compliance
- Store only necessary verification images; purge rejected after 30 days.
- GDPR-ready data export & delete (deferred if out of initial region scope).
- Consent banner if tracking cookies used.

## Observability
| Layer | Tooling | KPIs |
|-------|---------|------|
| Metrics | Prometheus / CloudWatch | Latency, error rate |
| Logging | Structured JSON | Correlation IDs |
| Tracing | OpenTelemetry | Cross-service latency |
| Dashboards | Grafana | SLO visualization |
| Alerts | PagerDuty / OpsGenie | Breach of SLO/Error budget |

## Maintainability
- Code coverage target 65% MVP (critical paths higher).
- Lint + type checks in CI (fail fast).
- Modular domain-driven packages.

## Accessibility
- WCAG 2.1 AA: color contrast, keyboard navigation, focus states.
- ARIA roles on interactive components.
- Form validation with inline guidance + programmatic announcements.

## Internationalization (Forward Compatible)
- Currency & number formatting central utility.
- Text externalized (even if single locale first).

## Disaster Recovery
- Automated daily backups (encrypted) + point-in-time for database.
- Chaos test (light) every sprint on staging.

## Open Questions
- SLA for chat delivery acknowledgement? (Add ack event?)
- Rate limiting thresholds (per IP / per user) still TBD.
