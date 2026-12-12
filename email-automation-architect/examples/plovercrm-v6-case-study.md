# PloverCRM V6 case study — historical requirements and revision discipline

**Purpose:** demonstrate how to use this skill, NOT to claim these funnels currently run on production. Source: `PloverCRM_Evergreen_Automation_Blueprint_V6.html` (read from project Library) and subsequent staging/boss-review artifacts.

## V6 source baseline (original, not final implementation approval)
- 38 email templates identified E01–E38; 10 independent automation families F01–F10.
- No cold outreach or arbitrary launch broadcast; event- or consent-based enrollment.
- F01 demo form lead: E01 immediately, E03 on Day+2, E04 on Day+6. E02 belongs to the separate exit-intent route.
- F02 confirmed exit-intent marketing opt-in: E02 immediately, E03 on Day+2, E04 on Day+6. `education:eligible` after consent confirmation is a separate F06 entry; not contingent on open.
- F03 trial start: E05 plus conditional E06/E07/E08, and site-connected E09 event handled in its model.
- F04 originally routes designated demo form submissions to F01; V6 source lists this as a distinct funnel.
- F05 first successful mobile login: E10; no forced education restart.
- F06 tag `education:eligible` enrolls `SEQ_EDU_V6`; 12 emails E11–E14 plus E29–E36 at D+3, 9, 15, 21, 27, 33, 39, 45, 51, 57, 63, 69.
- F07 trial expiry/recovery: E15–E19, verified trial/paid/offer eligibility required.
- F08 paid membership: E20–E23, E37–E38, three eligibility-gated review invitations.
- F09 inactivity: E24/E25.
- F10 billing failure/lapse: E26–E28; billing state must come from verified provider events.
- V6 original global non-engagement rule: 3 consecutive nonengaged marketing emails across funnels. Do not substitute a local-phase rule without approval.

## Later user/boss review decisions — NOT automatically authoritative over source V6
1. Requested simpler **local** engagement checkpoints: F01 after 3 pre-check emails before a fourth E04; F04 after 3; F06 three sets of 4 emails; F07 after 3; F08 after 3; F02/F03/F05/F09/F10 no open checks.
2. Later boss requested **remove F04 diagram entirely**, replacing its function by an upstream demo form→`demo_form_lead` tag operation. This is a *design change*, not proof that a working form trigger exists in WordPress.
3. Boss requested explicit `Tag applied`/`List applied` naming and a tag/list purpose sidebar; source-tracking and suppression tags are not to be invented as already active.
4. F01 changed request has an unresolved conflict: V6 assigned three emails E01/E03/E04, while later instruction expects *three sends before* final E04 (four total). No approved third pre-check EID was provided. Flag instead of silently using E02 (reserved for F02).
5. After later review, some plans show nine funnels; the original V6 source shows ten. Always ask for/use the latest approved design version, never silently change counts.

## Real-world staging findings (historical, not live verification)
Staging handoff documented 10 draft funnels and 24 tags as of 2026-11-28, with zero enrolled contacts. It also flagged missing external event producers and unsatisfied global engagement evaluator. Production differs; inspect the target environment at runtime.

## Example funnel contract: F02
| Property | Value / interpretation |
|---|---|
| Trigger | Designated popup + verified consent; actual trigger implementation is environment-specific |
| First email | E02 immediately after confirmation |
| Follow-ups | E03 Day+2 and E04 Day+6 if no verified trial; shared send-once guards |
| F06 handoff | Apply `education:eligible` once after confirmed permission; F06 separate trigger; do not wait for opens under source V6 |
| Consent | Must be specifically valid for marketing; pending/unsubscribed users excluded |
| Stop | trial starts, unsubscribes, suppression, or normal E04 completion |
| Risks | Source-tag not applied; duplicate E03/E04; overlapping F06 frequency; no live producer verification |

## Example email asset record
`E11 | How PloverCRM Captures WordPress Leads | F06 | D+3 | approved copy + primary documentation CTA | responsive HTML + plain text | no send before staging QA`

## Example boss-facing explanation
"Demo form F01 aur exit-intent F02 alag sources hain. Unke shared follow-up E03/E04 dobara na jayein, is liye duplicate protection chahiye. `education:eligible` contact ko F06 ke liye eligible banata hai, iska matlab paid ya opened nahi hota. Browser mein diagram banana aur actual production automation chalna alag cheezein hain."

## Required before using these facts for new work
Retrieve the latest authoritative blueprint and approved post-V6 changes; inspect current production/staging inventories. Confirm F04 decision, F01 fourth email, global-vs-local engagement policy, tag/list producers, subscription consent, scheduled jobs, and business events. Never transplant historic tag IDs from staging to production.
