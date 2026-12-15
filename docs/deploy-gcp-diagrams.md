# Google Cloud deployment diagrams: audit-service and organization-service

**Belongs to:** [deploy-gcp-terraform.md](deploy-gcp-terraform.md) (step by step) and
[`infra/terraform-gcp/main.tf`](../infra/terraform-gcp/main.tf) (everything named `im-gcp-…`)
**Date:** 2026-12-15

The picture in one sentence: **the only way in is the load balancer, and Cloud Armor lets only your IP through.**
Behind it, two Cloud Run services send all their traffic into a private VPC, where they reach one private Postgres
and each other. There is no API gateway and no NAT gateway: the load balancer is the way in, and nothing needs the
internet.

## 1. Architecture

Arrows: **thick = your requests**, **solid = calls inside Google Cloud**, **dotted = done by Google for the service
(image pull, secrets, logs)**.

```mermaid
flowchart LR
    you(["You: curl / Postman / browser<br/>X-User-Id: ada"])

    subgraph gcp["Google Cloud project, region europe-west3"]
        armor{{"Cloud Armor im-gcp-allow-me<br/>allow your IP, deny the rest (403)"}}
        lbo["Load balancer im-gcp-organization<br/>public IP #1 :80"]
        lba["Load balancer im-gcp-audit<br/>public IP #2 :80"]

        subgraph run["Cloud Run (ingress: load balancer + VPC only)"]
            org["organization-service<br/>:8081, 1 instance"]
            audit["audit-service<br/>:8083, 1 instance"]
        end

        subgraph vpc["VPC im-gcp, subnet 10.20.0.0/24, Private Google Access"]
            sql[("Cloud SQL Postgres 17<br/>private IP only<br/>db: organization, audit")]
        end

        ar[("Artifact Registry<br/>im-gcp")]
        sm[("Secret Manager<br/>DB passwords")]
        logs[("Cloud Logging")]
    end

    you ==> armor
    armor ==> lbo ==> org
    armor ==> lba ==> audit
    audit -->|"X-User-Id lookups<br/>https://organization-service-…run.app<br/>through the VPC = internal"| org
    org -->|"JDBC, TLS"| sql
    audit -->|"JDBC, TLS"| sql
    ar -.->|image| run
    sm -.->|DB_PASSWORD| run
    run -.->|stdout| logs
```









































