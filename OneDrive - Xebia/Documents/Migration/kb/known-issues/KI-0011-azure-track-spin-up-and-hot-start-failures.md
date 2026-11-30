---
id: KI-0011
title: Azure tracks fail to start intermittently: tenant concurrency, slow permission propagation, password rules
category: known-issue
products: [tracks1, cloud]
status: draft
audience: internal
source:
  - type: unthread
    ref: tickets 4261, 4221 (closed 2026-10-02 to 2026-10-09)
last_verified:
verified_by:
owner: Support
tags: [azure, spin-up, authentication, hot-start, subscription, password]
---

## Symptoms
Intermittent Azure track spin-up or authentication failures, or hot starts stuck in provisioning before an event.

## Causes found
- **Tenant concurrency limits** and **delayed propagation of subscription permissions** after a sandbox is created (ticket 4261). The reply recommended a service-principal based approach; details are not recorded here.
- **Generated passwords that did not meet Azure complexity rules** made track setup fail, and the hot starts kept failing (ticket 4221).

## Guidance
For an Azure event, use a scheduled hot start pool and run it ahead of time (see PR-0011). If many sandboxes fail setup, check the setup script's password generation and Azure error text first.

## Notes
Two tickets, so Unverified. Ask Engineering for the current Azure concurrency limits before promising capacity. Related: KI-0005 (GCP capacity). Customer details left out on purpose.
