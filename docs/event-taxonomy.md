# Event Taxonomy (MVP-0 Draft)

| Event Name | Trigger (When) | Payload Schema (Key Fields) | PII? | KPI Mapping | Notes |
|------------|----------------|-----------------------------|------|-------------|-------|
| user_signed_up | User completes registration form | { userId, method, ts } | Indirect | Activation denominator |  |
| user_verified | Verification passes | { userId, type, durationSec, ts } | Indirect | Activation numerator | durationSec = submitted→approved |
| listing_created | Owner publishes listing | { listingId, ownerId, price, locationRegion, hasMedia, ts } | Indirect | Supply metric |  |
| listing_viewed | Listing detail viewed | { listingId, userId?, sessionId, referrer, ts } | Partial | Views per session | userId optional if anon |
| search_performed | Search executed | { userId?, filters: { location?, minPrice?, maxPrice?, type? }, resultsCount, ts } | Partial | Search engagement |  |
| filter_applied | Filters changed | { userId?, filterType, value, resultsCount, ts } | Partial | Relevance & UX friction | Debounced |
| conversation_started | First message sent in new convo | { conversationId, listingId, seekerId, ownerId, ts } | Indirect | Engagement numerator |  |
| message_sent | Message persisted | { conversationId, messageId, senderId, length, ts } | Indirect | Engagement depth |  |
| message_read | Recipient opens message | { conversationId, messageId, readerId, ts, readDelayMs } | Indirect | Responsiveness | readDelayMs = read - sent |
| agreement_draft_created | Draft generated | { agreementId, listingId, initiatorId, ts } | Indirect | Agreement initiation rate |  |
| agreement_signed | Party signs agreement | { agreementId, signerId, role, ts, step } | Indirect | Agreement completion | step=1 or 2 |
| payment_initiated | Payment attempt | { paymentId, agreementId, amount, currency, ts } | Financial | Funnel |  |
| payment_succeeded | Payment success callback | { paymentId, agreementId, amount, currency, providerLatencyMs, ts } | Financial | Completion |  |
| payment_failed | Payment failure | { paymentId, agreementId, amount, currency, failCode, ts } | Financial | Drop-off |  |
| listing_flagged | Flag submitted | { listingId, reporterId, reasonCode, ts } | Indirect | Trust & Safety |  |
| moderation_action_taken | Admin acts | { actionId, actorId, entityType, entityId, actionType, ts } | Indirect | Operational efficiency |  |

## Governance
- Naming: snake_case.
- Timestamp: ISO 8601 UTC (ts field).
- Delivery: Client → ingestion API (batched) with retry + backoff.
- Privacy: PII minimized; userId hashed if not authenticated context.

## Quality Checks
- Schema versioning via version field if mutation needed.
- 1% sampling to data validation service.
- Dead letter queue for malformed events.

## Open Questions
- Need session attribution strategy (cookie vs local storage vs backend session id)?
- Do we emit listing_viewed pre or post image lazy-load? (Recommend post for UX realism.)
