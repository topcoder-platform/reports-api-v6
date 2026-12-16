# reports-api-v6 — Authentication and authorization

## Trust decision

Access is report-specific. AdminPaymentReportsGuard requires a human administrator and denies machines. Other report families have separate guards and visibility predicates.

## Verification

For an authorized test identity, compare the requested operation, caller class and target resource with the policy in the linked implementation. Verify an allowed case and the corresponding denial in a controlled environment. Retain the policy revision and outcome. Omit credentials, raw claims and personal identifiers from audit evidence.

## References and evidence

- [src/reports/payment/guards/admin-payment-reports.guard.ts](../src/reports/payment/guards/admin-payment-reports.guard.ts) · [src/auth/guards/topcoder-reports.guard.ts](../src/auth/guards/topcoder-reports.guard.ts)
- [src/auth/guards/topcoder-reports.guard.spec.ts](../src/auth/guards/topcoder-reports.guard.spec.ts)
- [Data flow and classification](runbook-04-data-classification.md)
