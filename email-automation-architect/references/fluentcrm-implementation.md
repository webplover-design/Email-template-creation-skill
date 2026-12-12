# FluentCRM implementation SOP (WordPress)

## Connection and contact governance
1. Identify exact site: staging vs production; verify plugin/version and authorization.
2. Read live lists, tags, custom-field slugs, automation inventory and email campaign/sequence inventory before writing.
3. Verify PloverCRM→FluentCRM mapping and **fresh single-contact test**. A matching record before and after without a new revision/log is inconclusive.
4. Keep new contacts pending unless subscription evidence authorizes subscribed; do not import users' customers' unrelated sales leads into platform marketing.
5. If historical reconciliation is paused or safety jobs exist, investigate actor/generation/job state before resuming. Never run a bulk migrate just to test.

## Choosing a trigger
- `Tag Applied`: use when a confirmed event integration applies that exact tag to the contact. Example: `trial_started` (confirmed by account backend).
- `List Applied`: use when list assignment genuinely represents permission or workflow entry, with duplicate protection.
- `Form Submitted`: requires correct form, field mapping and consent handling. A form-trigger may merely create/update a contact; separately apply a tag for downstream funnel routing.
- `Custom-field Check Condition`: reads an existing value at the *moment that branch executes*; does not by itself subscribe the contact to a new funnel when the field changes.
- `Date based`: verify anchor field type and timezone. For event-critical expiry notifications, use verified event scheduler/webhook if time/date triggers aren't supported.

## Node-by-node configuration
Each action must record editor menu path, internal label, check type, data property, exact comparator and value, branch polarity, email ID, date/time wait, tags/lists applied/removed, next node, and terminal path. Never infer actual side effects from visual layout alone.

## Tags versus lists versus fields
- Tag = event/interest/eligibility/marker; `Tag Applied` trigger only on attachment, not on reading existing tag.
- List = organizational segment or eligible audience; not a substitute for consent evidence.
- Field = typed current state (status/date/usage). Prefer checking current paid status right before a reminder instead of trusting an old tag.
- `Apply Tag` can fire other funnels; `Remove Tag` can break a future trigger; know both producers and consumers before changing.
- Record any tag deletion/merge or owned-tag cleanup as destructive and confirm before doing it.

## Email and sequence actions
- Distinguish Campaign draft, saved template, automated send, and reusable email sequence. A draft campaign isn't automatically an automation step.
- `Set Sequence Emails` usually enrolls the contact; do not assume it blocks the funnel until the sequence finishes. Use explicit waits/conditions where needed.
- On paid conversion, cancel trial-only sales paths without restarting pre-existing education.
- Verify cancellation of queued sequence emails, especially if tag-based stop goals and current time matter.
- `End This Funnel Here` should lead to no further outgoing action in that path. Test actual runtime exit, not just visual connectors.

## Required build gates
G0 design signed off → G1 field/event/scope mapping proven → G2 draft created on staging → G3 single-contact branch tests → G4 link/content rendering → G5 queue delivery, unsubscribe and cancellation → G6 permission to publish → G7 production canary → G8 monitoring + rollback log.

## Use of ChatGPT Work
Work can navigate the browser if access is explicitly available. Do not request credentials in chat. Use read-only inspections by default; ask authorization before applying tags to production contacts, migrating lists, publishing funnels, or sending emails. The connected FluentCRM connector may be read-only for automation definitions even if its account has WordPress permissions; browser use may be required.
