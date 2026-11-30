---
id: RM-0006
title: Host images and Image Builder are UI-only: no CLI, API, config-as-code or automated patching
category: roadmap
products: [tracks1, labs2]
status: draft
audience: internal
source:
  - type: unthread
    ref: tickets 4350, 4408, 4393 (closed 2026-10-16 to 2026-10-28)
  - type: unthread
    ref: ticket 4324 (closed 2026-10-23)
last_verified:
verified_by:
owner: Support
tags: [host-image, image-builder, cli, api, patching, packer, labs2]
---

## Question
Can host images or Image Builder configurations be managed as code (CLI, API), or patched automatically?

## Answer (as of 2026-10-28)
No. Host images are created and edited only in the Instruqt web UI, with no CLI, API or config-as-code support, including in Labs 2.0, and no timeline. Images can still be referenced and version-pinned in lab HCL. Patching is manual: regularly rebuild images with a tool such as Packer to pick up OS and software patches.

## Workarounds
- Mirror the image to a registry without Docker Hub rate limits, update the mirror with CI, and pull it when labs start.

## Gotchas
- An image whose recorded disk size is smaller than the saved image (50 GB recorded, 51 GB saved) fails to start. Set the disk size to match or clear the field.
- Edits can be lost if Support opens sessions on the image while the author is editing it.

## Notes
Four tickets, so Unverified. Check Linear for whether CLI or API support has shipped before answering, and never give a date. Related: PR-0009 (Labs 2.0 VM limits). Customer details left out on purpose.
