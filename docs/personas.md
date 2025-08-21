# Personas (v0)

## 1. Property Seeker (Primary)
- Goals: Quickly find trustworthy listings, negotiate directly, finalize agreements securely.
- Pains: Fraud risk, slow agent responses, hidden fees, lack of clarity on status.
- Motivators: Transparency, speed, verified owners, secure payment & agreements.
- Success Signals: Finds 3+ viable listings first session, starts a chat within 24h, completes an agreement in < 14 days.
- Environment: Mobile-first browsing evenings/weekends; desktop for agreement/payment.
- Accessibility: Needs clear filters, readable contrast, mobile performance.

## 2. Property Owner (Primary)
- Goals: List property easily, attract qualified seekers, manage negotiations, close with minimal friction.
- Pains: Time wasted on unserious inquiries, manual document handling, pricing uncertainty.
- Motivators: Direct qualified leads, verification trust badge, simple digital contracts.
- Success Signals: Publishes listing within 10 mins, receives first qualified inquiry < 48h, agreement initiated < 30 days.
- Environment: Desktop for listing creation, mobile notifications for chat.

## 3. Platform Admin / Moderator (Supporting)
- Goals: Maintain trust & safety, resolve disputes fast, reduce fraud exposure.
- Pains: Manual verification fatigue, unclear audit trails, slow tooling.
- Success Signals: 90% verifications under 24h, flagged listing resolution < 8h, fraud rate < 1%.
- Environment: Desktop dashboard (multi-window), requires advanced filters & bulk actions.

## 4. (Future) Data / Risk Analyst
- Goals: Monitor anomaly patterns, feed ML models, reduce fraudulent intent early.
- Not in MVP-0 scope but influences event tracking schema.

## Persona Prioritization
| Persona | MVP-0 Priority | Core Flows |
|---------|----------------|------------|
| Seeker  | High           | Browse, Filter, Chat, Agreement, Payment |
| Owner   | High           | Listing Creation/Manage, Chat, Agreement |
| Admin   | Medium         | Verification, Moderation, Dispute Mgmt |
| Analyst | Future        | Event Extraction, Fraud Models |

## Open Questions
- Do seekers require any verification before messaging?
- Are owners allowed to list multiple properties in MVP-0?
- Geographic scope (single region vs multi-country) for first release?
