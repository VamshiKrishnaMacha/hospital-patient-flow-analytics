<p align="center"><img src="docs/portfolio-banner.svg" alt="Hospital Patient Flow Analytics — system overview" width="100%"></p>
<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-0f3452?style=for-the-badge">
  <img alt="Kafka" src="https://img.shields.io/badge/Kafka-0f3452?style=for-the-badge">
  <img alt="Azure Event Hubs" src="https://img.shields.io/badge/Azure%20Event%20Hubs-0f3452?style=for-the-badge">
  <img alt="Synthetic Data" src="https://img.shields.io/badge/Synthetic%20Data-0f3452?style=for-the-badge">
</p>
<p align="center"><a href="#implementation-status"><img alt="Explore" src="https://img.shields.io/badge/EXPLORE-SYSTEM-0f766e?style=for-the-badge"></a> <a href="#project-navigation"><img alt="Source" src="https://img.shields.io/badge/BROWSE-SOURCE-2563eb?style=for-the-badge"></a> <a href="https://github.com/VamshiKrishnaMacha/hospital-patient-flow-analytics/issues"><img alt="Issues" src="https://img.shields.io/badge/OPEN-ISSUES-334155?style=for-the-badge"></a></p>

## From problem to solution

<p align="center"><img src="assets/cinematic-storyboard.svg" width="100%" alt="Make streaming data quality visible. — visual explanation of the problem, mechanism and output"></p>

### The problem

Streaming healthcare-style data can contain invalid attributes and impossible event timestamps. A data pipeline needs realistic test inputs before downstream quality controls can be validated.

### The solution

The Python prototype creates fictional patient events, deliberately introduces two independent error scenarios and publishes JSON using a Kafka producer configured for Azure Event Hubs. It provides synthetic inputs, not real patient monitoring.

### Understand the mechanism

| Stage | Implementation and interpretation |
|---|---|
| **Schema** | Synthetic UUID, age, department, hospital, bed and admission/discharge timestamps. |
| **Perturbation** | Configured 5% invalid-age and 5% future-admission probabilities. |
| **Transport** | KafkaProducer with SASL_SSL and JSON value serialization; approximately one-second loop sleep. |
| **Boundary** | Downstream consumers, dashboards, watermarks, schema enforcement and dead-letter routing are proposed extensions, not implemented claims. |

<p align="center"><a href="simulator/patient_flow_generator.py"><img alt="Simulator source" src="https://img.shields.io/badge/Simulator%20source-0f766e?style=for-the-badge"></a> <a href="#implementation-status"><img alt="Implementation status" src="https://img.shields.io/badge/Implementation%20status-315ca8?style=for-the-badge"></a> <a href="#project-navigation"><img alt="Repository map" src="https://img.shields.io/badge/Repository%20map-334155?style=for-the-badge"></a></p>

*Illustration contains fictional event examples and no patient data.*

---

## Engineering case study

<p align="center"><img src="docs/capability-map.svg" alt="Synthetic Healthcare Event Streaming capability map" width="100%"></p>

An event generator designed to exercise streaming ingestion and data-quality scenarios without real patient records. It publishes fictional admission and discharge events through the Kafka-compatible Azure Event Hubs endpoint.

### Implementation evidence

| Competency | Repository evidence |
|---|---|
| **Data contract** | Patient UUID, synthetic demographics, department, hospital, bed and admission/discharge timestamps. |
| **Event generation** | One-second sleep between events; random identifiers and configured ranges. |
| **Data-quality scenarios** | Independent anomaly injection for age and future admission timestamps. |
| **Transport** | KafkaProducer with JSON serialization, SASL_SSL and PLAIN authentication configuration. |

### Validation and engineering roadmap

This is a producer prototype; no consumer, stream processing job, warehouse, dashboard or deployment is verified. Future work: schema registry, event-time validation, watermarking, dead-letter routing, idempotent ingestion, monitoring, occupancy reconciliation and synthetic-data privacy checks.

### Technical competencies and search keywords

Event-Driven Architecture, Streaming Data Engineering, Kafka Producer, Azure Event Hubs, JSON Serialization, SASL_SSL, Event Schema, Synthetic Data Generation, Data Quality, Anomaly Injection, Healthcare Analytics, Python, Distributed Messaging.

---

## Implementation status

**Simulator prototype** — the existing implementation generates fictional patient events and publishes JSON using a Kafka producer configured for Azure Event Hubs. Downstream analytics, dashboards and cloud infrastructure are not included in the current repository.

| Event field | Purpose |
|---|---|
| patient_id | Random UUID |
| hospital_id / bed_id | Synthetic location identifiers |
| department | One of seven configured departments |
| age / gender | Simulated attributes |
| admission_time / discharge_time | Synthetic event timestamps |

The script deliberately introduces invalid ages and future admission timestamps, each with a configured 5% probability. The main loop emits approximately one event per second, excluding processing time.

```mermaid
flowchart TD
 A["Synthetic patient event"] --> B{"Inject dirty data?"}
 B --> C["JSON event"]
 C --> D["Kafka producer"]
 D --> E["Azure Event Hubs"]
 E -. "Future scope" .-> F["Validation and analytics"]
```

To inspect the implementation, open [patient_flow_generator.py](simulator/patient_flow_generator.py). A working Event Hubs endpoint and credentials plus the `kafka-python` package are needed to run it. Do not commit real credentials; the existing file contains placeholders. No real patient data or clinical claims are included.

## Project navigation

```mermaid
flowchart LR
 A["Generate events"] --> B["Inject anomalies"] --> C["Publish JSON"]
```

[simulator/patient_flow_generator.py](simulator/patient_flow_generator.py)

<details open><summary><b>Repository map — selected files</b></summary>

```text
└── simulator/patient_flow_generator.py
```
</details>

**Keywords:** Python · Kafka · Azure Event Hubs · Synthetic Data · Generate events · Inject anomalies · Publish JSON


