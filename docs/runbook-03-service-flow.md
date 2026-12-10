# reports-api-v6 — Service flow

## Processing sequence

1. Select the report handler, authorize its audience and validate filters. Execute the report against its configured data sources.
2. Serialize the permitted projection to JSON or, where supported, CSV. A later run can change as upstream transactions commit.

## Failure at the boundary

A stale or slow report may originate in a single source query. Record the report, normalized filters, output format and time window. Keep exported rows out of incident chat.

Record report family, response format, row count, elapsed time and source errors. Query latency and response size have different operational causes.

## References and evidence

- [src/reports/payment](../src/reports/payment) · [src/reports/topcoder](../src/reports/topcoder) · [src/db](../src/db)
- [L1 troubleshooting guide](runbook-09-l1-troubleshooting.md)
