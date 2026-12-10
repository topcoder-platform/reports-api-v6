# reports-api-v6 — Architecture diagram

Produces operational, member and financial reports against live source systems. Returned rows can cross the ownership boundaries of several databases.

```mermaid
flowchart LR
    inputNode["Reporting clients"] -->|"HTTPS"| serviceNode["reports-api-v6 on ECS"]
    serviceNode -->|"query live domain records"| dep0["Source databases"]
```

CircleCI promotes an image digest to ECS. The production manifest identifies the service, task family and container-to-image mapping.

## References and evidence

- [src/reports/payment](../src/reports/payment) · [src/reports/topcoder](../src/reports/topcoder) · [src/db](../src/db)
- [Production target selection](https://github.com/topcoder-platform/reports-api-v6/blob/5157e65420c87692958b6487fc9d3f34c046162f/deploy/prod.json)
- [Restricted infrastructure evidence](https://github.com/topcoder-platform/v6-services-iac/blob/dee28e8a34b08f5c049c863f49560f96f01b7ae7/services/reports-api-v6/deploy/prod-baseline.json)
