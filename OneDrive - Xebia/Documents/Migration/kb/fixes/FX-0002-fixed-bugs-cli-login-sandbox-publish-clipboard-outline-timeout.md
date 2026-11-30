---
id: FX-0002
title: Recently fixed bugs: CLI login, sandbox publish, VM clipboard, large-lab outline timeout; full root disk
category: fix
products: [tracks1, labs2]
status: draft
audience: internal
source:
  - type: unthread
    ref: tickets 4603, 4580, 4521, 4585, 4600, 4597 (closed 2026-11)
last_verified:
verified_by:
owner: Support
tags: [cli, login, sandbox-publish, clipboard, timeout, disk, editor]
---

## Fixed (tell the customer to update or restart)
- **CLI login asks to create another account.** Fixed in a newer CLI; update to version 2459 or higher.
- **`instruqt sandbox publish` fails on version mismatch.** A CLI fix was released; publish works without adding memory and CPU settings. Update the CLI.
- **Cannot paste local content into a lab VM GUI.** Cause was network delay; fix released. Start a fresh lab session.
- **Large lab "Loading lab" times out in GetLabOutline.** Removing images did not help; Engineering deployed a fix.
- **Labs 2.0 editor missing VM and cluster targets for an Exec.** Fixed so the editor offers them.

## Not a bug: full root disk
A CLI test failed because the VM root filesystem ran out of space; mounting `/tmp` on an added disk fixed it. Related: FX-0001 (a different, GKE node cause).

## Notes
Time-sensitive and from Support statements, so Unverified. Check the CLI release notes for the exact version before quoting it. Customer details left out on purpose.
