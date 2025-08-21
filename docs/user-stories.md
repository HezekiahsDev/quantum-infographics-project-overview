# User Stories (MVP-0 Initial Backlog)

Format: As a <role> I want <capability> so that <value>.
Acceptance criteria bullets are concise; full Gherkin can be expanded later.

## Epic: Onboarding & Verification
1. As a seeker I want to create an account with email + password so that I can access listings.
   - Accepts valid email, strong password rule (min 8, 1 number, 1 symbol)
   - Duplicate email blocked with clear message
2. As a seeker I want to verify phone/email so that owners trust my inquiries.
   - Code resend cooldown 30s
   - 6-digit OTP, 3 failed attempts lock for 10m
3. As an owner I want to submit light KYC (ID front/back + selfie) so that I gain verified badge.
   - Upload accepts jpg/png <= 5MB each
   - Progress indicator through steps
4. As an admin I want to review pending verifications so that only legitimate users pass.
   - Filter by submission age, status
   - Decision requires reason (auto-saved)

## Epic: Listings
5. As an owner I want to create a property listing so that seekers can find it.
   - Required: title, type, location, price, description (>= 40 chars)
   - Draft autosaves every 15s
6. As an owner I want to edit or unpublish my listing so that outdated info is removed.
   - Unpublish removes from search immediately
7. As a seeker I want to filter listings by location, price range, type so that I narrow results.
   - Combined filters applied under 500ms with loading indicator
8. As a seeker I want to view detailed listing info so that I can evaluate suitability.
   - Show images gallery, owner badge, key details

## Epic: Search & Discovery
9. As a seeker I want search suggestions as I type so that I refine faster.
   - Debounce 250ms
10. As a seeker I want recent searches saved locally so that I can re-run them.

## Epic: Messaging
11. As a seeker I want to start a chat with an owner from a listing so that I can ask questions.
   - First message cannot be empty; send disabled while empty
12. As a participant I want to see read receipts so that I know if responses are pending.
13. As a participant I want real-time message delivery so that conversation feels immediate.
   - P95 send→display < 2s

## Epic: Agreements
14. As a seeker I want to request a digital agreement draft so that we formalize terms.
   - Prefills listing data
15. As an owner I want to edit allowable agreement fields so that I can adjust terms.
16. As a participant I want to e-sign an agreement so that it becomes active.
   - Signature audit log with timestamp & user ID

## Epic: Payments (Basic)
17. As a seeker I want to submit a deposit payment so that I secure the property.
   - Supports card + one alternative method
18. As a participant I want to view payment status so that I track completion.

## Epic: Admin & Moderation
19. As an admin I want to flag and remove fraudulent listings so that platform trust remains high.
   - Soft delete with audit trail
20. As an admin I want to view dispute cases so that I can resolve conflicts.

## Non-Functional Stories
21. As a user I want the app to load the main dashboard in < 2.5s (P95) so that I stay engaged.
22. As a user I want consistent keyboard navigation so that I can operate without a mouse.

## Out of Scope (MVP-0)
- Escrow smart contracts
- AI recommendations
- Tokenized ownership
- Multi-currency settlements

## Open Questions
- Do partial agreement drafts persist if one party disconnects?
- Payment refunds path in MVP?
