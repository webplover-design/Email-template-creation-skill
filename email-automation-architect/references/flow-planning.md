# Lifecycle flow planning SOP

## Phase A: discovery
Gather: goal, audience, where contact data originates, marketing permission, transactional basis, CRM platform/version, exact event producers, custom-field schema, triggers, timing timezone, emails/CTAs, paid state authority, opt-out rules, ownership, rollback, success metrics.

## Phase B: funnel contract (required for every funnel)
| Field | Fill in |
|---|---|
| Funnel ID + business purpose | Fxx, purpose |
| Trigger | Exact type, event/tag/list/form, exact ID/value |
| Event producer | Plugin/app/backend/webhook and verification method |
| Entry policy | New/re-entry, unique key, debounce/idempotency |
| Audience + permission | Who may enter; consent evidence |
| Clock origin | Event timestamp, timezone; scheduled anchor |
| Emails | EIDs, approved subject, delay, prerequisites |
| Conditions | Field/tag/list read, comparator, freshness, YES/NO outcomes |
| Apply/remove tag | Exact name or ID and reason; whether owned by this funnel |
| Apply/remove list | Exact name or ID and reason; source-history preservation |
| Exit/hand-off | Explicit END and any next funnel trigger |
| Risks | Missing event, simultaneous funnels, unsubscribe, delays |
| Test | Synthetic contact + expected steps and counts |

## Phase C: reusable event model
Use event tags to mark *verified transitions*, and custom fields for *current state*. Example: `trial_started` applied only when backend confirms trial creation; `plovercrm_status=paid` checked at send time. A SmartLink click is interest, never confirmation of trial/purchase. Keep unique account/customer identity and verified event IDs. Avoid assuming a tag is freshly applied if it already exists.

## Phase D: email calendar
Build a matrix with ID, funnel, trigger time, absolute due time, critical suppression/recheck, CTA, promotion expiry, and expected next path. Deduplicate shared email actions across funnels by a server-side unique send claim when practical; a post-send tag alone can race between simultaneous funnels.

## Phase E: engagement rules
Choose **one** documented policy per version: global rolling non-engagement or phase-local checkpoints. If changed in boss review, record as an approved deviation. A rolling counter across unrelated funnels is not equivalent to opening at least one email in this funnel's last 3 or 4 messages. A contact must have enough time after the last email for tracking; define grace. Opens are approximate; offer clicks/verified site activity as corroboration. Non-engagement must not suppress necessary transactional/billing notices or override unsubscribe/consent policy.

## Phase F: signs of a broken design
- Branch terminates with `END` but rejoins the send path afterward.
- An email is listed twice on multiple branches without explicit intentional repeat.
- `E04` is sent after trial_started or after purchase.
- Condition checked too early or at enrollment instead of immediately before sending.
- Current-state field is used as if it were an event trigger.
- Tags are removed even though they represent enduring source history.
- Paid conversion restarts a 69-day education sequence.
- Removing the retired routing automation breaks its upstream form→tag assignment.

## Deliverables
A 1-page overview, funnel contracts, email matrix, tag/list registry with owners, event requirements for engineering, approval ledger, and verification scenarios. If uncertain, mark the node `PROPOSED / NOT VERIFIED`.
