# reports-api-v6 — L1 troubleshooting guide

## Initial triage

1. Record the UTC onset, affected operation, observed status and scope of impact. Identify the last successful request or event without collecting its payload.
2. Compare desired and running ECS task counts, deployment events and the latest task probe for `/v6/reports/health`. Determine whether the first failure coincided with a new task revision.
3. Record report family, response format, row count, elapsed time and source errors. Query latency and response size have different operational causes.

## Financial or member export disagrees with source

A stale or slow report may originate in a single source query. Record the report, normalized filters, output format and time window. Keep exported rows out of incident chat.

If the affected state remains ambiguous, escalate to the service on-call with the revision, time window, correlation reference and dependency observations. Route suspected disclosure or incorrect authorization to Security through the restricted incident channel. Leave write retries, replay and rollback with the incident owner.

## Read-only ECS triage

With the production account and region selected, obtain the cluster and service from the linked target. This query returns rollout counts without fetching task environment values.

```bash
aws ecs describe-services --cluster "$ECS_CLUSTER" --services "$ECS_SERVICE" \
  --query 'services[].{desired:desiredCount,running:runningCount,pending:pendingCount,deployments:deployments[].[status,rolloutState,runningCount,desiredCount]}'
```

A healthy primary deployment with continuing business failures directs the investigation to the request or consumer path. Repeated task starts or a failed rollout directs it to the service events, stopped reason and application log stream.

## References and evidence

- [Production task probe](https://github.com/topcoder-platform/reports-api-v6/blob/5157e65420c87692958b6487fc9d3f34c046162f/deploy/prod-healthcheck.json)
- [src/reports/payment](../src/reports/payment) · [src/reports/topcoder](../src/reports/topcoder) · [src/db](../src/db)
- [Logging and monitoring](runbook-08-logging-monitoring.md)
- [Deployment and rollback](runbook-10-deployment-rollback.md)
- [Production target selection](https://github.com/topcoder-platform/reports-api-v6/blob/5157e65420c87692958b6487fc9d3f34c046162f/deploy/prod.json)
