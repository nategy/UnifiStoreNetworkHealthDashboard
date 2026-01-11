# UniFi Store Network Health Dashboard (WIP)

A work‑in‑progress AWS project that collects network health metrics from UniFi Dream Machines in supermarket stores and visualizes them in a central dashboard.

The goal is to give IT and operations a **single place to see store network health** – WAN latency, offline devices, and client counts – so they can spot issues *before* they impact registers and shoppers.

> Status: **Prototype / In Progress**  
> Metrics are currently populated with sample/simulated UniFi data while the final data collection pipeline is being refined.

---

## Overview

This project is being built to:

- Practice designing an **end‑to‑end observability pipeline** on AWS.
- Turn UniFi Dream Machine metrics into **store‑level health signals** (per store, per device).
- Experiment with **QuickSight dashboards** for non‑technical stakeholders (store managers, IT leadership).
- Stay within the **AWS Free Tier** by using lightweight services and small sample datasets.

At a high level, the app will:

1. Collect or simulate UniFi metrics from each store router.
2. Push those metrics into AWS via a scheduled Lambda.
3. Store them in DynamoDB for historical analysis.
4. Use QuickSight to visualize trends and surface problem stores.

---

## High‑Level Architecture (Planned)

```text
UniFi Dream Machines (per store)
        |
        |  (metrics export / simulated JSON)
        v
AWS Lambda (scheduled - EventBridge)
        |
        |  (PutItem / BatchWrite)
        v
Amazon DynamoDB  <---- QuickSight SPICE dataset
        |
        v
Amazon QuickSight Dashboards
```

**Key ideas:**

- Each **store** is a logical entity with one or more UniFi Dream Machines.
- Each **metric record** is time‑stamped and stored in DynamoDB.
- QuickSight reads from DynamoDB (direct query or SPICE import) to build dashboards.

---

## Metrics Tracked (Initial Set)

Planned fields for each metric record:

- `storeId` – logical store identifier (e.g. `DAL‑012`, `HOU‑034`).
- `deviceId` – UniFi device or router identifier.
- `timestamp` – ISO 8601 timestamp for the sample.
- `wan1LatencyMs` – measured latency for WAN1.
- `wan2LatencyMs` – measured latency for WAN2 (if present).
- `activeClients` – number of connected client devices.
- `offlineAps` – count of access points currently offline.
- `status` – derived health status such as `HEALTHY`, `DEGRADED`, `DOWN`.
- `notes` – optional free‑text for test data or debugging.

For early iterations these are populated from **sample JSON files** to validate the schema and dashboards before wiring in real UniFi exports.

---

## AWS Services Used (Planned)

- **AWS Lambda** – Scheduled function to read UniFi / sample data and write to DynamoDB.
- **Amazon EventBridge** – Triggers the Lambda on a fixed interval (e.g. every 5 minutes).
- **Amazon DynamoDB** – NoSQL store for time‑series router and AP metrics.
- **Amazon QuickSight** – Dashboards for WAN latency, offline devices, and per‑store health.
- **AWS IAM** – Roles and policies for least‑privilege access between services.
- (Optional later) **Amazon S3** – Archive raw metric files if needed.

---

## How It Works (Planned Flow)

1. **Metric collection**
   - Phase 1: Read metrics from local/sample JSON representing UniFi API output.
   - Phase 2: Replace with a job that calls UniFi’s API or an export process to pull real router stats.

2. **Ingestion Lambda**
   - Runs on a schedule using EventBridge.
   - Normalizes incoming metrics into a consistent schema.
   - Writes records to DynamoDB with `storeId` + `timestamp` as the primary key (plus sort key).

3. **Analytics & Dashboards**
   - QuickSight dataset is created against the DynamoDB table.
   - Dashboards show:
     - WAN1/WAN2 latency over time.
     - Stores with the most offline APs.
     - Heatmap of stores by overall health score.
     - Client count trends for busy hours.

4. **Alerting (Future Idea)**
   - Use metric thresholds (e.g. latency > X ms, APs offline > Y) to flag problem stores.
   - Potential integration with email/Slack for alert notifications outside of QuickSight.

---

## DynamoDB Table Design (Draft)

Example logical schema:

```text
Table: unifi_store_metrics

Partition key (PK): storeId
Sort key (SK):      timestamp

Attributes:
- deviceId
- wan1LatencyMs
- wan2LatencyMs
- activeClients
- offlineAps
- status
- notes
```

This design makes it easy to:

- Query all metrics for a **single store over time**.
- Later add GSIs if needed (e.g. by `status` or `deviceId`).

---

## Current Status & Next Steps

**Current:**

- Basic architecture defined.
- Sample metric format drafted.
- README created to document direction and goals.

**Next steps:**

1. Build a simple **data generator** Lambda that writes synthetic metrics into DynamoDB.
2. Create an initial **QuickSight dataset and dashboard** using sample data.
3. Refine the **health scoring logic** (e.g. mapping latency + offline APs → `HEALTHY/DEGRADED/DOWN`).
4. Explore **real UniFi data integration** from a test environment.
5. Tighten IAM roles and confirm resource usage stays within the AWS Free Tier.

---

## Repository Structure (Planned)

Expected layout as the project grows:

```text
unifi-store-network-health-dashboard/
├─ src/
│  ├─ lambda/
│  │  ├─ ingest-unifi-metrics/
│  │  │  └─ index.py
│  │  └─ data-generator/        # optional synthetic data function
│  └─ sample-data/
│     └─ unifi-metrics-sample.json
├─ infra/
│  ├─ cdk-or-cloudformation/    # IaC templates (future)
├─ dashboards/
│  └─ quicksight-layout-notes.md
└─ README.md
```

---

## Why This Project Exists

This repository is meant to show a **practical, operations‑focused AWS project** that connects directly to real‑world work:

- Supermarket / retail environments with dozens of stores.
- UniFi Dream Machines as the edge networking gear.
- The need for **simple, visual answers** to: _“Which stores are hurting right now?”_

Even while it is still in progress, the project documents how to think about **network health monitoring on AWS** using small, cost‑effective building blocks.
