---
name: email-automation-architect
description: >-
  Plan, write, design, implement, audit, and document permission-based
  lifecycle email campaigns and CRM automations. Use when asked to create
  email sequences, responsive HTML emails, FluentCRM vertical flow maps,
  triggers/tags/lists/custom-field conditions, QA plans, or an implementation
  handoff. Includes PloverCRM V6 as an example, not as a universal default.
version: 1.0.0
---

# Email Automation Architect

## Goal
Deliver an approved, traceable lifecycle system: **source requirements → event/permission model → email inventory → HTML emails → vertical automation map → staging verification → release/operations handoff**. Default to planning and inactive drafts; live sending requires explicit approval.

## Activation / when to use
Run for requests involving a CRM email flow, lifecycle email, HTML email template, funnel map, FluentCRM implementation, tag/list conditions, or lifecycle QA. For unrelated requests, do not force this skill.

## Operating contract
1. **Identify authoritative inputs.** Request/locate brand kit, latest approved blueprint, version/change log, email library, event catalog, automation exports and consent policy. Read actual sources before claiming their contents. Distinguish *source*, *proposed*, *verified in staging*, and *verified in production*.
2. **Resolve conflicts.** Build a decision ledger for changes made after the blueprint. Never quietly replace old schedules, IDs, tag meanings, or template assignments. Hold unresolved high-risk nodes as `APPROVAL REQUIRED`.
3. **Define audience and permission first.** Separate customers of the SaaS platform from those customers' own sales leads. Marketing consent, subscribed status, transactional basis, and unsubscribes are distinct. Never auto-enroll nonconsenting leads.
4. **Design each funnel.** For every entry: state exact trigger type (`Tag Applied`, `List Applied`, form submission, authenticated webhook), field/value, owner, duplicate protection, timing anchor, Yes/No conditions, applied/removed tags/lists, purpose, termination, handoff, and failure mode. See `references/flow-planning.md` and `references/fluentcrm-implementation.md`.
5. **Build email copy and HTML.** Use a stable ID, approved subject/preheader, CTA and URL, UTM, reusable design system, plain-text alternative, dynamic fields with fallbacks, working unsubscribe/preference links and correct sender. See `references/email-html-standard.md` and `assets/email-template.html`.
6. **Build vertical flow HTML.** Top-down FluentCRM-like cards: trigger → action → email → wait → condition with clear Yes/No branches → terminal END. Show exactly what is checked and which email(s) count. Each node exposes side-panel tags/lists *with reasons*, or expressly says 'None'. See `references/vertical-flow-spec.md` and `assets/vertical-flow-starter.html`.
7. **Audit with gates.** Validate source accuracy, consent, event provenance, stale/custom-field checks, duplicate sends, unsubscribe, scheduling, open-tracking limitations, email rendering, links, suppressed states, staging tests and operational recovery. Follow `references/qa-release.md`.
8. **Document actual actions.** Record page/location, before, after, why, evidence, status, and rollback. Never describe a planned action as completed. Use `assets/implementation-log-template.md`.
9. **Deliver.** Supply approved blueprint table/decision ledger, email inventory, HTML drafts, vertical HTML diagram, QA matrix, and implementation log. Report blockers and test status compactly.

## Rule priority
Safety, consent and current user-approved changes > formally approved blueprint > historical drafts/examples. The V6 case study records an original design and subsequent review requests; **do not assume later revisions were implemented**. If the user requests only a plan, do not modify external systems.

## Source of truth and evidence
- **Planning ≠ installation.** A screenshot of a funnel is not proof of trigger firing or email delivery.
- An existing contact field value is not proof that a newly submitted sync processed it.
- Create/update of a tag definition is different from `Apply Tag` to a contact. A tag can trigger another automation; never apply to production contacts without permission.
- A condition checks data **when the contact reaches it**. A custom-field value change does not necessarily cause a new automation to run.
- Email-open tracking is approximate (privacy/proxy opens); clicked links can also be prefetched. Don't infer purchases or review completion from clicks.
- Do not modify a user's existing unsubscribes, subscription state, or hard suppressions merely to pass a test.

## Playbooks (read the applicable reference)
- Strategy/requirements: `references/flow-planning.md`
- Email writing and responsive HTML: `references/email-html-standard.md`
- FluentCRM configuration and event integration: `references/fluentcrm-implementation.md`
- Vertical visual flow output: `references/vertical-flow-spec.md`
- QA, approvals, monitoring: `references/qa-release.md`
- PloverCRM V6 studied example: `examples/plovercrm-v6-case-study.md`
- Reusable prompt commands: `prompts/ready-to-use-prompts.md`

## User-facing response standard
Work step-by-step for a beginner. For short operational questions provide *current finding + one next action*; keep long procedures in downloadable files. Do not require the user to re-answer information already supplied. Never claim Work/ChatGPT can control a site without a connected, authorized browser/tool.
