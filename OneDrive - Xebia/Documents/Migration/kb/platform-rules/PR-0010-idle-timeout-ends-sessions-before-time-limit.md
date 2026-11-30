---
id: PR-0010
title: Idle timeout ends sessions before the track time limit
category: platform-rule
products: [tracks1]
status: draft
audience: internal
source:
  - type: unthread
    ref: tickets 4348, 4406, 4379 (closed 2026-10-16 to 2026-11-10)
last_verified:
verified_by:
owner: Support
tags: [tracks1, idle-timeout, time-limit, session, pause, workshop]
---

## Rule
A track has a separate idle timeout setting in addition to its overall time limit. Sessions end when either is reached. A long time limit (for example 180 or 400 minutes) does not stop a session from ending after a short idle period.

## Symptoms
"The lab exits before the timer ends" or "sessions stop during a break". In three tickets the cause was an idle timeout of 5 or 15 minutes. Raising the idle timeout fixed it.

## Guidance
- Set the idle timeout to cover breaks and listen-only parts of a workshop.
- Allowing attendees to pause and resume is another option. Pausable hours count as one-quarter of regular track hours and need a contract addendum, per one reply, so check this before offering it.

## Notes
Three tickets, so Unverified. The setting location was explained in the replies but not recorded here; check the track settings docs. Related: PR-0003 (hot start sessions follow the same limits) and PR-0002 (Labs 2.0 Duration). Customer details left out on purpose.
