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

The same as plain text, for a terminal:

```
                         you (your IP only): curl / Postman / browser
                                  │  HTTP :80
                                  ▼
                   ┌───────────────────────────────┐
                   │ Cloud Armor "im-gcp-allow-me" │   anyone else → 403
                   └──────────────┬────────────────┘
                 ┌────────────────┴────────────────┐
                 ▼                                 ▼
      Load balancer IP #1               Load balancer IP #2
     (im-gcp-organization)                (im-gcp-audit)
                 │                                 │
 ┌───────────────┼────────── Google Cloud ─────────┼───────────────┐
 │               ▼                                 ▼               │
 │   ┌───────────────────────┐   HTTPS   ┌───────────────────────┐ │
 │   │ organization-service  │◄──────────│     audit-service     │ │
 │   │ Cloud Run  :8081      │  run.app  │ Cloud Run  :8083      │ │
 │   └──────────┬────────────┘  via VPC  └──────────┬────────────┘ │
 │              │       (internal traffic)          │              │
 │   ┌──────────┴──── VPC im-gcp  10.20.0.0/24 ─────┴────────────┐ │
 │   │                         ▼                                 │ │
 │   │            ┌───────────────────────────────┐              │ │
 │   │            │ Cloud SQL Postgres 17         │              │ │
 │   │            │ private IP only               │              │ │
 │   │            │ databases: organization, audit│              │ │
 │   │            └───────────────────────────────┘              │ │
 │   └───────────────────────────────────────────────────────────┘ │
 │                                                                 │
 │   Artifact Registry (images)   Secret Manager (DB passwords)    │
 └─────────────────────────────────────────────────────────────────┘
```

## 2. One request: the audit history test

```mermaid
sequenceDiagram
    autonumber
    actor you as You (Postman / curl)
    participant armor as Cloud Armor
    participant lb as Load balancer IP #2
    participant audit as audit-service
    participant sql as Cloud SQL (audit db)
    participant org as organization-service

    you->>armor: GET /incidents/4000…0003/history<br/>X-User-Id: ada
    armor->>armor: source IP = allowed_cidr?
    alt another IP
        armor-->>you: 403 Forbidden
    else your IP
        armor->>lb: forward
        lb->>audit: forward
        audit->>org: who is "ada"? (run.app URL, through the VPC)
        org-->>audit: Ada Admin, ADMIN
        audit->>sql: select the incident's audit entries
        sql-->>audit: 4 rows
        audit-->>you: 200, 4 entries
    end
```

## 3. Deploying: the two passes

```mermaid
flowchart TD
    a["① terraform apply<br/>APIs, VPC, Cloud SQL + databases + users, secrets,<br/>Artifact Registry, Cloud Run with the placeholder 'hello' image,<br/>load balancers, Cloud Armor"]
    b["② docker build + push (your laptop)<br/>organization-service and audit-service → Artifact Registry"]
    c["③ terraform apply -var image_tag=$TAG<br/>Cloud Run switches to your images"]
    d["Each service starts → Flyway migrations<br/>tables + V3__demo_data.sql (the demo data)"]
    e["④ test: curl or Postman (collection IncidentManagement-gcp)"]
    f["⑤ terraform destroy"]
    a --> b --> c --> d --> e --> f
```

The demo data comes from Flyway on the first start of each service. `scripts/seed-audit-events.py` does not apply
here: it publishes to RabbitMQ, which this setup does not deploy.
