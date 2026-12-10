# reports-api-v6 — Service overview

Produces operational, member and financial reports against live source systems. Returned rows can cross the ownership boundaries of several databases.

CircleCI promotes an image digest to ECS. The production manifest identifies the service, task family and container-to-image mapping.

Reviewed against [`develop@bef4fec4`](https://github.com/topcoder-platform/reports-api-v6/tree/bef4fec40c97eaaf01decc32619370726ea68cfe) and [`master@5157e654`](https://github.com/topcoder-platform/reports-api-v6/tree/5157e65420c87692958b6487fc9d3f34c046162f) on 10 December 2026. The release job identifies the artifact deployed for a particular run.

## Runbook

- [Architecture diagram](runbook-02-architecture.md)
- [Service flow](runbook-03-service-flow.md)
- [Data flow and classification](runbook-04-data-classification.md)
- [API and Swagger reference](runbook-05-api-reference.md)
- [Authentication and authorization](runbook-06-authentication-authorization.md)
- [Secrets and certificate management](runbook-07-secrets-certificates.md)
- [Logging and monitoring](runbook-08-logging-monitoring.md)
- [L1 troubleshooting guide](runbook-09-l1-troubleshooting.md)
- [Deployment and rollback](runbook-10-deployment-rollback.md)
- [Backup, recovery and disaster recovery](runbook-11-backup-recovery-dr.md)
- [Vulnerability and patch management](runbook-12-vulnerability-patch-management.md)
- [Known risks and security exceptions](runbook-13-risks-exceptions.md)

## References and evidence

- [README.md](../README.md) · [.nvmrc](../.nvmrc)
- [Production workflow](https://github.com/topcoder-platform/reports-api-v6/blob/5157e65420c87692958b6487fc9d3f34c046162f/.circleci/config.yml) · [Production target selection](https://github.com/topcoder-platform/reports-api-v6/blob/5157e65420c87692958b6487fc9d3f34c046162f/deploy/prod.json) · [Production deployment job](https://app.circleci.com/workflow/655c5cb4-5429-4d18-bf39-9e1196320640/job/b2fc6892-7cf7-4caf-8935-b7b31a7dd48c) · [Merged production PR](https://github.com/topcoder-platform/reports-api-v6/pull/234)
