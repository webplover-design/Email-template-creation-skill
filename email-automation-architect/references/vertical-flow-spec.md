# Interactive vertical automation diagram specification

## Objective
Recreate the **structure** of the FluentCRM visual editor without implying the HTML diagram is a live automation. An executive should understand it top-to-bottom; a junior implementer should learn exactly which FluentCRM action to configure.

## Layout requirements
- Left navigation tabs by funnel ID and short name; center fixed-width vertical canvas; right details inspector.
- Cards: Trigger (blue), Apply/Remove tag or list (green), Send email (purple/white), Wait (neutral), Check condition (amber), End (green/gray). Legend visible.
- Each YES/NO condition has **separate branch lanes with named outcomes**; terminal branch must not visually merge and then continue.
- Sequence timing label must show clock origin (e.g. trial start T+2); 6-day delay means **T+6**, not automatically +6 after the immediately previous step.
- Every path ends in explicit `END`, including paid conversion, ineligible contacts, suppressed contacts, and normal completion.
- Node click opens details: exact field/tag/list, ID if verified, applied tags, removed tags, list changes, reason and evidence status, next node and risk.
- Do not mix code-configured and assumed steps; badges must distinguish `APPROVED`, `PROPOSED`, `STAGING VERIFIED`, `PRODUCTION VERIFIED`, `BLOCKED`.

## Data model
One object per node: `id`, `kind`, `title`, `subtitle`, `triggerType`, `condition`, `yes`, `no`, `applyTags`, `removeTags`, `applyLists`, `removeLists`, `why`, `source`, `verification`, `editorAction`. A funnel object: `id`, `name`, `entry`, `steps`, `owner`, `version`, `status`.

## Validation
- Every `yes`/`no` target exists and is reachable.
- Every nonterminal action has a next step.
- Every path eventually ends; no accidental cycles or graph-less action.
- Email ID refers to one known approved content asset.
- Applied/removed tag/list names exist in registry or marked proposed, with reason. Explicitly `None` when no mutation.
- After an END branch nothing else executes.
- No false guarantee that opening a different funnel's email will satisfy a local checkpoint.
- Color alone must not communicate path meaning; labels and accessible textual captions are required.

`assets/vertical-flow-starter.html` is a working miniature reference; replace its sample data with source-approved definitions before use.
