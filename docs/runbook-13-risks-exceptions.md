# reports-api-v6 — Known risks and security exceptions

## Operational risk

A stale or slow report may originate in a single source query. Record the report, normalized filters, output format and time window. Keep exported rows out of incident chat.

## Exception status

Formal acceptance requires the restricted Security exception register. No approval identifier, expiry or residual-risk sign-off for this scenario was established by this source review.

## Accountability

The service owner tracks mitigation and closure evidence. Security maintains any formal acceptance, affected environment and artifact, compensating control, review date and expiry. Confirm current status in that register for the audit period.

## References and evidence

- [src/reports/payment](../src/reports/payment) · [src/reports/topcoder](../src/reports/topcoder)
- [README.md](../README.md)
- [Vulnerability and patch management](runbook-12-vulnerability-patch-management.md)
