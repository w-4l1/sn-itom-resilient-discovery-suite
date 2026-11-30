# ITOM Resilient Discovery Suite

A ServiceNow scoped application (`x_1850267_itom_r_0`) that detects and remediates stale CMDB servers, deduplicates external monitoring alerts into CI-bound Incidents, and parses raw OpenSSL Discovery output to catch expiring SSL certificates before outages occur.

Built and verified on ServiceNow PDI `dev421737` using classic scoped scripting, Scripted REST APIs, Identification and Reconciliation Engine (IRE) governance, and GitHub Pull Request workflows (`PR #1`–`PR #3`).

---

## Operational Problems Solved

1. **Stale CMDB Server Records (Milestone 1):** Servers that stop reporting to Discovery remain active in `cmdb_ci_server` and distort impact analysis. `OrphanedCIRemediationUtil` runs a daily staleness scan and creates deduplicated `CI Remediation Task` (`CIRT`) records under IRE governance.
2. **Alert-Storm Incident Floods (Milestone 2A):** Repeated webhook fires from Splunk or Datadog flood ITSM queues with unbound duplicate tickets. `POST /events` collapses repeated open alerts by `message_key`, binds active servers by hostname or IP, and opens an Incident only when severity meets the configured threshold.
3. **Unmonitored SSL Certificate Expirations (Milestone 2B):** Raw OpenSSL output from Discovery patterns goes unparsed without custom extraction rules. `POST /certificates/parse` extracts certificate metadata via RegEx, evaluates days remaining against externalized thresholds, suppresses healthy certificates, and reuses the alert correlation engine.

---

## Architecture

### End-to-End Scoped Overview
![ITOM Resilient Discovery Suite Architecture](docs/diagrams/architecture-overview.png)

### Alert Ingestion & SSL Expiry Correlation Pipeline
![Event Ingestion and SSL Expiry Correlation Pipeline](docs/diagrams/api-correlation-flow.png)

---

## Core Data Model

```mermaid
erDiagram
    CMDB_CI_SERVER ||--o{ CI_REMEDIATION_TASK : tracks
    CMDB_CI_SERVER ||--o{ ITOM_ALERT_EVENT : binds
    ITOM_ALERT_EVENT ||--o| INCIDENT : escalates_to

    CMDB_CI_SERVER {
        string sys_id PK
        string name
        string ip_address
        int operational_status
    }

    CI_REMEDIATION_TASK {
        string number UK
        int days_stale
        datetime last_discovered_snapshot
        string remediation_action
    }

    ITOM_ALERT_EVENT {
        string number UK
        string message_key
        string configuration_item FK
        int severity
        string state
        int event_count
        string incident FK
    }

    INCIDENT {
        string number UK
        string cmdb_ci FK
        string assignment_group FK
        int priority
    }
```

### `ITOM Alert Event` Table Specification

| Field | Column | Type | Behavior |
| :--- | :--- | :--- | :--- |
| Number | `number` | String (40) | Auto-numbered `ALRT0001000+` (7 digits, Display field) |
| Message Key | `message_key` | String (120) | Deduplication key matched across open alerts |
| Source / Node | `source`, `node` | String | Monitoring source and hostname/IP for CI resolution |
| Configuration Item | `configuration_item` | Reference (`cmdb_ci`) | Bound active `cmdb_ci_server` (`operational_status != 6`) |
| Metric Name | `metric_name` | String (80) | Monitored metric (CPU Utilization, Disk Usage, SSL Certificate Expiry) |
| Severity | `severity` | Integer (Choice) | `1 - Critical`, `2 - High`, `3 - Warning`, `4 - Info` |
| State | `state` | String (Choice) | `Open` (default), `Processed` (Incident linked), `Closed` |
| Event Count | `event_count` | Integer | Defaults to `1`; increments on every deduplicated payload |
| Incident | `incident` | Reference (`incident`) | Linked ITSM Incident auto-created for Severity `1–2` alerts |
| Description / Raw Payload | `description`, `raw_payload` | String (4000) | Alert summary and verbatim JSON payload for auditability |

---

## Scoped Component Inventory

| Component | Artifact Name | Responsibility |
| :--- | :--- | :--- |
| **Table** | `x_1850267_itom_r_0_ci_remediation_task` (`CIRT`) | Extends `task` to track stale CI remediation actions, days stale, and last-discovered snapshots |
| **Table** | `x_1850267_itom_r_0_itom_alert_event` (`ALRT`) | Standalone event staging table storing `message_key`, `event_count`, CI binding, Incident link, and raw JSON |
| **Script Include** | `OrphanedCIRemediationUtil` | Audits stale servers by class and opens deduplicated remediation tasks |
| **Script Include** | `ITOMAlertCorrelationUtil` | Validates payloads, deduplicates open alerts, binds active `cmdb_ci_server` CIs, and creates Incidents |
| **Script Include** | `ITOMCertDiscoveryParserUtil` | Parses comma- and slash-delimited OpenSSL outputs, classifies expiry windows, and audits `cmdb_ci_certificate` |
| **Scripted REST API** | `ITOM Alert Ingest` (`itom_alert_ingest`) | Exposes authenticated `POST /events` and `POST /certificates/parse` endpoints |
| **Scheduled Jobs** | `Daily Orphaned CI Remediation Audit` (10:00)<br/>`Daily SSL Certificate Expiry Audit` (03:00) | Automates daily CMDB staleness and SSL certificate expiration scans |
| **Cross-Scope Access** | 14 `sys_scope_privilege` records | Explicit permissions for `cmdb_ci`, `cmdb_ci_server`, `incident` (Read/Create), `sys_user_group`, and REST APIs |

---

## API Contracts

Base URL: `https://<instance>.service-now.com/api/x_1850267_itom_r_0/itom_alert_ingest`

### 1. `POST /events`
Ingests monitoring alerts, deduplicates open events by `message_key`, binds active Server CIs, and creates an Incident for Critical/High alerts.

```json
{
  "source": "Splunk",
  "node": "Car-3",
  "metric_name": "CPU Utilization",
  "severity": 1,
  "description": "CPU utilization exceeded 95% for 5 consecutive minutes.",
  "message_key": "splunk-car3-cpu-high-001"
}
```

**Response (`201 Created` on initial ingest, `200 OK` on deduplication):**
```json
{
  "result": {
    "http_status": 201,
    "action": "CREATED",
    "alert_number": "ALRT0001002",
    "event_count": 1,
    "ci_bound": "Car-3",
    "incident_number": "INC0010001"
  }
}
```

### 2. `POST /certificates/parse`
Parses raw OpenSSL text (supporting both `CN = host, O = Org` and `/C=US/O=Org/CN=host` subject formats), evaluates expiry thresholds, suppresses healthy certificates, and routes expiring certificates into `ITOMAlertCorrelationUtil`.

```json
{
  "source": "DiscoveryCertPattern",
  "node": "Car-3",
  "raw_output": "subject=CN = api.car3.corp.local, O = Enterprise IT\nissuer=CN = DigiCert TLS RSA SHA256 2020 CA1\nserial=0A1B2C3D4E5F\nnotBefore=Dec 07 00:00:00 2025 GMT\nnotAfter=Dec 07 23:59:59 2026 GMT"
}
```

---

## Externalized System Properties

All operational thresholds live in scoped System Properties (zero hardcoded values):

| Property Name | Type | Default | Purpose |
| :--- | :--- | :--- | :--- |
| `x_1850267_itom_r_0.alert_auto_incident_max_severity` | `integer` | `2` | Maximum numeric severity that triggers automatic Incident creation (`1` = Critical, `2` = High) |
| `x_1850267_itom_r_0.alert_default_assignment_group` | `string` | `Service Desk` | Fallback assignment group when the bound CI has no Support Group |
| `x_1850267_itom_r_0.cert_critical_expiry_days` | `integer` | `14` | Days remaining threshold for Critical (`Severity 1`) SSL alerts and auto-Incidents |
| `x_1850267_itom_r_0.cert_warning_expiry_days` | `integer` | `30` | Days remaining threshold for Warning (`Severity 3`) SSL alerts without Incident creation |

*(Three additional Milestone 1 System Properties govern CMDB staleness windows and remediation task routing.)*

---

## Verified Test Evidence

| Scenario | Endpoint | Outcome | Persisted Records |
| :--- | :--- | :--- | :--- |
| Critical Splunk alert (`Car-3`) | `POST /events` | `201 Created` | `ALRT0001002` (`State: Processed`, `Car-3`, `INC0010001`) |
| Alert storm repeat (`Car-3`) | `POST /events` | `200 OK` (`1102 ms`) | `DEDUPLICATED` — `ALRT0001002` `event_count` incremented to `2` |
| Datadog warning (`Car-4`, Sev 3) | `POST /events` | `201 Created` (`414 ms`) | `ALRT0001003` (`State: Open`, `Car-4`, no Incident) |
| Critical SSL cert (`Car-3`, 7 days) | `POST /certificates/parse` | `200 OK` (`355 ms`) | `ALRT0001004` (`api.car3.corp.local`, `INC0010002`, deduped) |
| SSL re-scan dedup (`Car-3`) | `POST /certificates/parse` | `200 OK` (`333 ms`) | `DEDUPLICATED` — `ALRT0001004` `event_count` incremented to `3` |
| Warning SSL cert (`Car-4`, 22 days) | `POST /certificates/parse` | `201 Created` (`348 ms`) | `ALRT0001005` (`web.car4.corp.local`, `Car-4`, no Incident) |
| Healthy SSL cert (`Car-3`, 197 days) | `POST /certificates/parse` | `200 OK` (`355 ms`) | `HEALTHY` / `SKIPPED` — zero alert rows inserted |

### Screenshots

**Unified ITOM Alert Events List (Milestones 2A & 2B)**
![Unified ITOM Alert Events List](docs/screenshots/unified-alert-list.png)

**Auto-Incident Creation & Deduplication in REST API Explorer**
![Critical Alert 201 Created](docs/screenshots/m2a-critical-incident.png)
![Alert Storm Deduplication 200 OK](docs/screenshots/m2a-deduplication.png)

**Configured Alert Event Form (`ALRT0001002`) & Scripted REST Endpoints**
![ALRT0001002 Form Layout](docs/screenshots/alrt0001002-form.png)
![Scripted REST Endpoints](docs/screenshots/rest-api-endpoints.png)

---

## Installation & Rollback

### Deploy to a Target Instance
1. In **ServiceNow Studio**, open **Source Control → Import From Source Control** and connect `https://github.com/w-4l1/sn-itom-resilient-discovery-suite` (`main` branch or tag `v1.0.0`).
2. Confirm an active group exists matching `x_1850267_itom_r_0.alert_default_assignment_group` (default: `Service Desk`).
3. Verify both `POST /events` and `POST /certificates/parse` appear in **REST API Explorer**. If applying incremental scripted updates, flush the REST route cache via `/cache.do`.

### Rollback
1. Deactivate both `sys_ws_operation` resources and both `sysauto_script` scheduled jobs to halt ingestion and scheduled scans immediately.
2. Revert the target merge commit on `main` and run **Source Control → Apply Remote Changes** in ServiceNow Studio.

---

## Engineering Notes
* **REST Route Cache Behavior:** Inserting a child `sys_ws_operation` record onto an existing `sys_ws_definition` via script leaves the parent API's in-memory route table stale until `/cache.do` runs.
* **Portable Metadata Commits:** Committing with `Include changes not tracked via the Customer Update (sys_update_xml) table` exports `sys_number` (`ALRT`, `CIRT`) and scheduled script records so target instances receive complete application metadata.
