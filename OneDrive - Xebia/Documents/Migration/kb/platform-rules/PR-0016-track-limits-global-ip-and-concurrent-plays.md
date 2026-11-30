---
id: PR-0016
title: Track limits (concurrent plays, plays per IP, global IP) refuse sessions even when other limits are higher
category: platform-rule
products: [tracks1, live-event]
status: draft
audience: internal
source:
  - type: unthread
    ref: tickets 4233, 4263 (closed 2026-10-02 to 2026-10-09)
last_verified:
verified_by:
owner: Support
tags: [limits, concurrent-plays, per-ip, event, maximum]
---

## Symptom
"Maximum" or "limit reached" errors at an event, although a higher limit was configured elsewhere.

## Cause
A separate, lower per-track limit applied. In one ticket the concurrent plays per IP limit was 5, so the sixth session from a shared IP (a venue or office) was refused. In another, a restrictive track limit was found and Support raised the global IP and concurrent-play limits to 250.

## Guidance
- Before an event with many people on one network, check the track's per-IP and concurrent-play limits, not only the organization limit.
- Support can raise them. Ask in advance, not during the event.

## Notes
Two tickets, so Unverified. Check the track limit docs for the setting names. Related: PR-0004 (shared outbound IPs), PR-0011 (event prep). Customer details left out on purpose.
