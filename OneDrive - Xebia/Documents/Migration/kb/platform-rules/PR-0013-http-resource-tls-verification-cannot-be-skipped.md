---
id: PR-0013
title: Labs 2.0 http resource: TLS verification cannot be skipped or customized
category: platform-rule
products: [labs2]
status: draft
audience: internal
source:
  - type: unthread
    ref: ticket 4567 (closed 2026-11)
last_verified:
verified_by:
owner: Support
tags: [labs2, http-resource, tls, self-signed, certificate]
---

## Rule
The `http` resource was at first unavailable to a customer; Engineering enabled it. TLS verification cannot currently be skipped or customized, so a service with a self-signed certificate fails the check.

## Guidance
Use a certificate from a trusted CA for any endpoint the resource calls. Do not promise a setting or a date.

## Notes
One ticket, so Unverified. Check whether the resource is enabled for the account and look in Linear for TLS options. Customer details left out on purpose.
