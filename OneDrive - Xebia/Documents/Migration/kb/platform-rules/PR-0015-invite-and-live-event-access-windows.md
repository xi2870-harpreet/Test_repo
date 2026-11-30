---
id: PR-0015
title: Invite access windows: live-event invites open 24 hours early, access runs 14 days from first use
category: platform-rule
products: [tracks1, live-event]
status: draft
audience: internal
source:
  - type: unthread
    ref: tickets 4299, 4248, 4274 (closed 2026-10-06 to 2026-10-09)
  - type: unthread
    ref: tickets 4202, 4206 (closed 2026-10-02 to 2026-10-06)
last_verified:
verified_by:
owner: Support
tags: [invite, access-expired, live-event, retry-limit, claim]
---

## Rules
- **Live-event invites** become available **24 hours before** the scheduled event. Before that the invite page shows "Access expired" or not yet available.
- **Standard invite access** runs for a set period from the learner's **first use** (14 days in one ticket), not from when the invite was sent. A "six-day" timer a customer saw was this window counting down.
- **Two tracks on one invite:** the learner can choose either from the invite page, and retry limits are counted separately per track.

## Related outage
Two invite-claim outages were traced to an application release that went live before its required authorization update. Both were fixed. Treat repeat "can't claim invite" reports across many users as a platform incident and escalate.

## Notes
Five tickets, so Unverified. Check the invite and live-event docs for the current periods before quoting numbers. Customer and learner details left out on purpose.
