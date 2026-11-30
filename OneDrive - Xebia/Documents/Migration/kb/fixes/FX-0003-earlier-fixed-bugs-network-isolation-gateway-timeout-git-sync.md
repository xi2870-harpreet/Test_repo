---
id: FX-0003
title: Earlier fixed bugs: Labs 2.0 network isolation, 30-second gateway cutoff, editor expired credential, git sync, live-update navigation
category: fix
products: [tracks1, labs2]
status: draft
audience: internal
source:
  - type: unthread
    ref: tickets 4292, 4269, 4208, 4169, 4000, 4132, 4264, 4255, 4051 (closed 2026-10-01 to 2026-10-09)
last_verified:
verified_by:
owner: Support
tags: [fixed, labs2, network, gateway, editor, git-sync, cli, idle]
---

## Fixed (tell the customer to retry or restart, and check the date)
- **Labs 2.0 VMs on different networks could reach each other.** Reproduced, escalated and fixed.
- **Task checks and solves cut off after 30 seconds (504 Gateway Timeout)** regardless of the configured timeout. Gateway issue fixed.
- **Text editor or terminal tabs fail permanently.** Caused by an expired session credential plus a brief network interruption; Engineering fixed it.
- **Lab session crashed.** An older session left open in another browser tab exceeded the idle limit and affected the active one. Platform bug fixed; close old tabs meanwhile.
- **Labs 2.0 Git sync:** branch import, escaped variables, workspace target prefixes and pinned k3s images fixed.
- **Challenge navigation errors during live plays** after a scheduled track update changed challenge IDs. Fixed; avoid editing a track mid-event.
- **Clipped buttons at section starts**, **lab time not matching completed challenges** (wrong time while the session was still active), and **CLI `lab logs` failure** were fixed.

## Notes
Time-sensitive and from Support statements, so Unverified. Check the release notes before saying a bug is fixed. Customer details left out on purpose.
