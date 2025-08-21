# Domain Model (Initial)

## Core Entities
- User (id, role[seeker|owner|admin], status[active|suspended|pending], email, phone, createdAt, verifiedAt)
- Profile (userId FK, displayName, avatarUrl, bio, location)
- VerificationRecord (id, userId FK, type[id|phone|email], status[pending|approved|rejected], submittedAt, decidedAt, reason)
- Property (id, ownerId FK, title, type, location, price, currency, status[active|unpublished|flagged], createdAt, updatedAt)
- PropertyMedia (id, propertyId FK, url, kind[image|video], orderIndex)
- ListingView (id, propertyId FK, userId FK nullable, viewedAt, source[organic|direct])
- Conversation (id, propertyId FK, seekerId FK, ownerId FK, createdAt, lastMessageAt, status[open|archived])
- Message (id, conversationId FK, senderUserId FK, body, sentAt, readAt nullable)
- Agreement (id, propertyId FK, seekerId FK, ownerId FK, status[draft|pending-signature|active|cancelled], createdAt, activatedAt, cancelledAt, termsJson)
- Signature (id, agreementId FK, signerUserId FK, signedAt, signatureHash)
- Payment (id, agreementId FK, payerUserId FK, amount, currency, status[pending|succeeded|failed|refunded], providerRef, createdAt, updatedAt)
- AuditLog (id, actorUserId FK nullable, entityType, entityId, action, metaJson, createdAt)
- Flag (id, entityType[property|message|user], entityId, reporterUserId FK, reasonCode, status[pending|reviewed], createdAt, resolvedAt)
- Dispute (id, agreementId FK, openedByUserId FK, status[open|investigating|resolved|closed], openedAt, resolvedAt, resolutionSummary)

## Relationships (Selected)
- User 1—1 Profile
- User 1—N VerificationRecord
- Owner(User) 1—N Property
- Property 1—N PropertyMedia
- Property 1—N Conversation (per seeker)
- Conversation 1—N Message
- Agreement references exactly one Property + one seeker + one owner
- Agreement 1—N Signature
- Agreement 1—N Payment (future: installments)
- Agreement 1—N Dispute (normally 0 or 1 active)

## State Transitions (Examples)
Agreement: draft → pending-signature → active → (cancelled | completed future)  
VerificationRecord: pending → (approved | rejected)  
Payment: pending → (succeeded | failed | refunded)  
Property: active → (unpublished | flagged) → (active)  

## Derived Metrics Fields
- Listing Quality Score (computed): weights (images count, description length, verification status, response time)
- Time to First Inquiry: first(conversation.createdAt) - property.createdAt
- Conversion Funnel: views → conversations → agreements → payments

## Data Classification
| Field Category | Examples | Sensitivity | Protection |
|----------------|----------|-------------|------------|
| PII Basic | email, phone | Medium | Hash phone, secure transit (TLS) |
| PII Sensitive | ID images | High | Encrypted at rest (KMS) |
| Financial | payment providerRef | High | Tokenize, limit retention |
| Behavioral | listing views | Low | Aggregate after 30 days |

## Open Questions
- Do we need soft delete vs hard delete for messages? (Likely soft + retention window.)
- Payment provider integration first: Stripe only or dual (Stripe/Paystack)?
- Multi-currency normalization strategy (store minor units + currency code)?
