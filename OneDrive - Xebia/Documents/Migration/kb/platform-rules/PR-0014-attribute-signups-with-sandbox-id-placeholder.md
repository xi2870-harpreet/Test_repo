---
id: PR-0014
title: Attribute external sign-ups to labs with the ${_SANDBOX_ID} URL placeholder and webhooks
category: platform-rule
products: [tracks1]
status: draft
audience: internal
source:
  - type: unthread
    ref: ticket 4515 (closed 2026-11)
last_verified:
verified_by:
owner: Support
tags: [sandbox-id, webhook, sign-up, attribution, new-window]
---

## Guidance
- Put the `${_SANDBOX_ID}` placeholder in the sign-up URL a lab links to. The sign-up can then be matched to the play, together with webhook events.
- Open the sign-up in a new-window tab so learners stay logged in to the lab afterwards.

## Notes
One ticket, so Unverified. Check the placeholder and webhook docs for current names and event fields. Related: PR-0001. Customer details left out on purpose.
