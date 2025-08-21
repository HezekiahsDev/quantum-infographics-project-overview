# Risks & Assumptions (MVP-0)

## Top Risks
| Risk | Category | Impact | Likelihood | Mitigation |
|------|----------|--------|------------|------------|
| Low owner adoption delays supply | Product | High | Medium | Early owner outreach + concierge onboarding |
| High spam / low quality inquiries | Trust | Medium | Medium | Rate limiting + light verification gating chat |
| Fraudulent listings undermine trust | Trust | High | Low/Med | Manual verification + image metadata checks |
| Payment integration delays | Technical | High | Medium | Stub payment interface early; parallel provider setup |
| Chat latency inconsistent | Technical | Medium | Medium | Load test; choose managed WebSocket infra |
| Scope creep into AI/Web3 prematurely | Process | Medium | Medium | Enforce out-of-scope list; change control | 
| Verification review backlog grows | Operational | Medium | Medium | Internal tooling + queue metrics + SLA alerts |
| Data model inflexibility for future escrow | Architectural | Medium | Low | Keep Agreement & Payment extensible (status enums, metadata) |

## Assumptions
| Assumption | Type | Validation Plan | Fallback if False |
|-----------|------|-----------------|-------------------|
| Users accept light KYC before messaging | User Behavior | Early beta interviews (5–7) | Allow browse & limited messaging pre-KYC |
| Owners can prepare listing assets quickly | Product | Pilot listing session timing | Provide template & checklist, drag-drop bulk upload |
| 1 payment method sufficient in MVP | Market | Survey target owners/seekers | Add 2nd provider adapter quickly |
| Single region launch reduces complexity | Strategy | Exec alignment doc | Add geo abstraction layer early |
| Fraud rate controllable with manual review | Operational | Track first 100 listings | Add automated heuristics rules engine |

## Decision Log (Initial)
| Decision | Date | Rationale | Revisit |
|----------|------|-----------|---------|
| Light KYC upfront | TBD | Build trust baseline | After beta metrics |
| WebSockets for chat vs polling | TBD | Real-time experience & fewer round trips | Only if infra complexity high |
| Single currency (USD) initial | TBD | Simplify accounting | After first 50 agreements |

## Open Questions
- Do we need escrow simulation or just deposit capture?
- Manual vs automated dispute triage threshold?
- Should listing expiration be automatic (e.g., 90 days)?
