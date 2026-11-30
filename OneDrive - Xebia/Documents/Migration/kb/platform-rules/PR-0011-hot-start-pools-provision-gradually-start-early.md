---
id: PR-0011
title: Hot start pools provision gradually: create them at least an hour before an event
category: platform-rule
products: [tracks1, live-event]
status: draft
audience: internal
source:
  - type: unthread
    ref: tickets 4323, 4335, 4314, 4330, 4257, 4291 (closed 2026-10-13 to 2026-10-15)
last_verified:
verified_by:
owner: Support
tags: [hot-start, pool, provisioning, live-event, capacity, ttl]
---

## Rule
A hot start pool does not fill instantly. Sandboxes are provisioned gradually, so a pool created shortly before an event may still be provisioning when learners arrive.

## Guidance for event prep
- Create the pool **at least an hour before** the event and check that the tracks show as ready.
- Size the pool for expected attendance. Cold starts of 20 to 30 in one minute should work, but a scheduled pool pre-provisions and tests a custom image.
- Set a short time-to-live: unused hot sandboxes are billed.
- Simultaneous cold starts can exhaust virtual browser nodes (one customer's failures); a pool avoids this.
- If a pool stays inactive or a track does not provision, escalate: in one case Engineering found the cause and freed capacity, and a bad `setup-control` script or stale state in a baked image also kept a pool from coming up.

## Notes
Six tickets, so Unverified, but all consistent. Check the Live Event known-risks file and hot start docs before relying on it. Related: PR-0003 (what happens when a pool ends), RM-0005 (no hot starts in Labs 2.0), KI-0005 (capacity). Customer details left out on purpose.
