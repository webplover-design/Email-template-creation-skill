# QA, release, documentation and operations

## QA matrix (minimum)
| Area | Positive test | Negative / edge test | Evidence |
|---|---|---|---|
| Trigger | Verified event enrolls one test contact | Duplicate/replayed event does not resend | Logs, timestamps |
| Consent | Confirmed opt-in gets eligible marketing | Pending/unsubscribed receives none | Contact status/screenshot |
| Field mapping | Source change reaches destination | Blank source clears only permitted field | Both profiles + new revision |
| Tag/list | Exact tag applied at correct point | Missing tag; removal preserves source-history | Before/after memberships |
| Conditional | `paid` enters paid branch | Trial/unpaid enters appropriate alternate | Funnel step log |
| Delays | Correct T-relative schedule | Late/out-of-order event | Timeline |
| Cross-funnel | Shared email not double sent | F01/F02 race | Send claims/log |
| Education | Resumes from correct lesson | Conversion does not restart | Sequence enrollment |
| Engagement | Only designated emails count | Privacy opens/bot clicks/other funnel ignored | Raw tracking evidence |
| Unsubscribe | Suppresses promotional mail instantly | Transactional policy separately validated | Contact + queue |
| Review | Eligible, genuine invitation | Completed/opt-out/support-blocked skipped | Event+tags |
| Billing | Verified payment failure sends notice | Recovery before next send suppresses follow-up | Webhook/invoice ID |
| Render | Desktop & mobile email | Images blocked, dark mode, Outlook | Test previews |
| Links | SmartLink & UTM destination | Broken links/coupon disabled | URL/check result |
| Scheduler | Jobs run and log completion | paused reconciliation/blocked safety job | Worker logs |

## Definition of done
- Approved source and change ledger frozen.
- Every email ID accounted for; all branches explicitly terminal or connected.
- Source event producers tested in staging; retries/idempotency verified.
- Draft automation actions and actual saved templates manually compared.
- Rendering & plain-text QA done; accessible unsubscribe.
- No outbound email or production bulk enrollment during build.
- One production canary only after explicit sign-off; monitor queue, soft/hard bounces, unsubscribes and complaints.
- Change log, rollback plan and named owner delivered.

## Safety of historical migrations
A queue count is not completed sync count. Record discovery, queued, processed, succeeded, failed, skipped and retry IDs separately. Confirm target audience and subscription policy; migration tags might trigger live funnels. Use controlled batch and preview before bulk resuming.

## Final reporting format
Summary (status: Planned / Draft / Staging verified / Production verified); inventory counts; table of applied changes; QA evidence table; open risks (owner + severity + next action); go/no-go; rollback procedure; plain-language script for boss.
