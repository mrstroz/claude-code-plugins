# Example: Daily Summary

**Project:** ShopFlow (e-commerce SaaS platform)
**Jira project key:** SF
**Time frame:** Active sprint tasks assigned to me
**Language:** English

---

## Generated Output

# Daily JIRA Summary — 2026-03-04
**Project:** SF | **Time frame:** Active sprint | **Tasks:** 11

## Overview

You have 2 tasks needing immediate action, 4 tasks ready to proceed, and 5 informational updates. Focus first on SF-234 (payment timeout blocker — QA team is blocked) and SF-289 (Maria is waiting for your API review) before moving to the code reviews in Ready to Proceed.

## Action Needed (2)

| Task |   | Title | Summary |
|------|---|-------|---------|
| [SF-234](https://shopflow.atlassian.net/browse/SF-234) | A | Fix payment callback timeout | 4.2.0 · 🔵 In Progress · Mariusz — Blocker since yesterday — Anna and Piotr on QA are blocked on checkout regression testing, waiting for your hotfix. Deploy fix branch to staging so QA can resume. |
| [SF-289](https://shopflow.atlassian.net/browse/SF-289) | B | Order API rate limiting | 4.2.0 · 🔵 In Review · Mariusz — Maria asked you to review the rate limit config changes 2h ago. She needs your sign-off before merging to main. Review and respond. |

## Ready to Proceed (4)

| Task |   | Title | Summary |
|------|---|-------|---------|
| [SF-301](https://shopflow.atlassian.net/browse/SF-301) | B | Mobile storefront optimization | 4.2.0 · 🔵 In Review · Mariusz — Jan approved your code review on the mobile optimization PR — no blockers remain. Merge to main and deploy to staging for QA verification. |
| [SF-315](https://shopflow.atlassian.net/browse/SF-315) | B | CSV export date formatting | 4.2.0 · 🟢 Done · Mariusz — Anna verified the CSV date formatting fix in QA — all test cases pass. Move to Done and schedule for next production deploy. |
| [SF-342](https://shopflow.atlassian.net/browse/SF-342) | C | Customer cohort analysis dashboard | 4.3.0 · ⚪ To Do · Mariusz — Piotr completed the backend API for cohort data. Frontend integration is ready to start once your 4.2.0 items are clear. |
| [SF-356](https://shopflow.atlassian.net/browse/SF-356) | C | Marketing email triggers | 4.3.0 · ⚪ To Do · Mariusz — Product team approved the email trigger spec. Begin implementation after SF-342 cohort dashboard is done — no external dependencies. |

## Info (5)

| Task |   | Title | Summary |
|------|---|-------|---------|
| [SF-102](https://shopflow.atlassian.net/browse/SF-102) | C | Multi-currency support | 4.2.0 · 🔵 In Progress · Jan — Jan pushed currency conversion fixes for EUR and GBP. On track for 4.2.0 release, no action needed from you. |
| [SF-203](https://shopflow.atlassian.net/browse/SF-203) | C | Product performance insights | 4.2.0 · 🔵 Testing · Anna — Anna completed the dashboard widgets and moved to testing. Maria asked Jan to review the chart component — not directed at you. No action needed. |
| [SF-401](https://shopflow.atlassian.net/browse/SF-401) | C | Shipping provider API integration | 4.2.0 · 🔵 In Progress · Piotr — Piotr integrated the DHL carrier API and is starting UPS next. Anna asked Piotr to add tracking webhooks — not your action item. No action needed. |
| [SF-502](https://shopflow.atlassian.net/browse/SF-502) | D | PCI compliance updates | 4.2.0 · ⚪ Open · Mariusz — PCI compliance review assigned to you but Anna on the security team has more context on the requirements. Consider reassigning to Anna. |
| [SF-604](https://shopflow.atlassian.net/browse/SF-604) | E | Email notification language fix | 4.1.0 · 🟢 Released · Mariusz — Already released in 4.1.0 — Jan confirmed the fix is live in production. Close the ticket. |

---

## Example Walk-Through (Step 8)

The summary ends with "Do you want to go through the tasks one by one, starting with SF-234?" and the user says yes. The queue holds the 2 Action Needed tasks, then the 4 Ready to Proceed.

### A card with a decision

> ## 1/6: SF-234
>
> **TLDR:** On busy days the payment callback times out after 30 seconds, so paid orders stay unpaid in the shop. The fix gives the callback more time and retries it.
>
> **JIRA:**
> https://shopflow.atlassian.net/browse/SF-234
>
> **PR:**
> 1. API: https://github.com/shopflow/api/pull/812
>
> **Note:** Anna and Piotr cannot finish checkout testing for 4.2.0 until this is on staging.
>
> **Decision:** Jan asks whether to deploy the fix to staging today or wait for the new retry queue.
> 1. Deploy today (recommended, because QA is blocked and the queue can follow separately)
> 2. Wait for the retry queue
>
> **Proposed comment:**
> > @[Jan Nowak] Please deploy the fix to staging today. The retry queue can go in a separate task.
>
> Do you agree with option 1, and may I post this comment in SF-234?

*User: "yes, but ask him to tell Anna when it's there" → the sentence is added, the comment is posted, and the confirmation above the next card shows its final text.*

### A card ready to merge

> SF-289 done, comment posted: https://shopflow.atlassian.net/browse/SF-289?focusedCommentId=20421
>
> ## 3/6: SF-301
>
> **TLDR:** Product pages load faster on phones, because images are resized before they are sent.
>
> **JIRA:**
> https://shopflow.atlassian.net/browse/SF-301
>
> **PRs, merge in this order:**
> 1. API: https://github.com/shopflow/api/pull/820
> 2. Storefront: https://github.com/shopflow/storefront/pull/431
>
> **Note:** old images stay in the cache until `php yii cache/flush` runs on staging.
>
> **Proposed comment:**
> > Merged to staging
> >
> > @[Jan Nowak] please run `php yii cache/flush` on staging
>
> Are both PRs merged, and may I post this comment in SF-301?

*User: "merged, send it, and move it to Testing" → comment posted, status changed. The next card of this kind asks: "Is the PR merged, and may I post this comment in SF-315 and move it to Testing?"*

### The closing list

> That was the last task. 5 of 6 are settled.
>
> **Waiting:**
> - SF-356, on hold at your request: https://shopflow.atlassian.net/browse/SF-356
>
> **On your side:**
> - Create the task for the retry queue: https://shopflow.atlassian.net/browse/SF-234
>
> **Asked of others:**
> - Jan flushes the cache on staging: https://shopflow.atlassian.net/browse/SF-301
