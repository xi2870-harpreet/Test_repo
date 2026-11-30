---
id: KI-0010
title: Lab tab shows "Unauthorized" when two Instruqt accounts are signed in in one browser
category: known-issue
products: [tracks1, labs2]
status: draft
audience: internal
source:
  - type: unthread
    ref: ticket 4559 (closed 2026-11)
last_verified:
verified_by:
owner: Support
tags: [tab, proxy, unauthorized, login, multiple-accounts]
---

## Symptom
A service tab in a lab shows an "Unauthorized" error.

## Cause
The Instruqt tab proxy could use the wrong login when two Instruqt accounts were signed in in the same browser.

## Workaround
Refresh the tab. Signing out of the extra account (or using a separate browser profile) avoids it.

## Notes
One ticket, so Unverified. The reply said a release fix followed; check Linear for its status before telling anyone it is fixed. Customer details left out on purpose.
