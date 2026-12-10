# reports-api-v6 — Data flow and classification

## Personally identifiable information (PII)

**Member and identity reports.** Report results can include handle, first and last name, email, country and user ID. Member search can return a full name, profile-photo URL and member-linked professional attributes. The columns depend on the report and caller permissions. [identity-users.dto.ts](../src/reports/identity/dtos/identity-users.dto.ts) · [member-search-response.dto.ts](../src/reports/member/dto/member-search-response.dto.ts)

**Financial exports.** Reports that associate a payment or accrual with a member are restricted financial PII. JSON responses and downloaded CSVs retain the classification of the selected columns. Redact or omit identifiers when sharing examples and reconciliation totals. [payment-reports.service.ts](../src/reports/payment/payment-reports.service.ts) · [README.md](../README.md)

## Data in motion

Select the report handler, authorize its audience and validate filters. Execute the report against its configured data sources. Serialize the permitted projection to JSON or, where supported, CSV. A later run can change as upstream transactions commit.

| Boundary | Data or operation | Handling |
| --- | --- | --- |
| Business data | Leaderboards, member data and payment or sales exports | Public or restricted according to the individual report and columns. |
| Live source connections | Member, challenge, payment or sales records selected by a report | Use the data owner's access restrictions and the report's field projection. |
| JSON response or CSV export | Rows or aggregates valid at query time | Classify the whole extract by its most sensitive column. Restrict saved exports separately from API access. |
| Diagnostic record | Time, operation, status and redacted correlation reference | Internal operational data. Restrict access to any identifier that can be joined back to a person. |
| Authentication boundary | Credentials, tokens and signed capabilities used by this workload | Restricted. Keep values out of URLs shared for support, exports and scan evidence. |

## Persistence and disclosure

Access is report-specific. AdminPaymentReportsGuard requires a human administrator and denies machines. Other report families have separate guards and visibility predicates.

Use the classifications above as engineering handling guidance. The data owner supplies the applicable retention period and deletion schedule for each production store and export.

## References and evidence

- [prisma/schema.prisma](../prisma/schema.prisma) · [src/reports/payment](../src/reports/payment) · [src/reports/topcoder](../src/reports/topcoder) · [src/db](../src/db)
- [Architecture diagram](runbook-02-architecture.md)
- [Backup, recovery and disaster recovery](runbook-11-backup-recovery-dr.md)
