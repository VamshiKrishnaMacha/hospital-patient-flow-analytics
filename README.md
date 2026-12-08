<p align="center"><img src="docs/portfolio-banner.svg" alt="Hospital Patient Flow Analytics — system overview" width="100%"></p>
<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-0f3452?style=for-the-badge">
  <img alt="Kafka" src="https://img.shields.io/badge/Kafka-0f3452?style=for-the-badge">
  <img alt="Azure Event Hubs" src="https://img.shields.io/badge/Azure%20Event%20Hubs-0f3452?style=for-the-badge">
  <img alt="Synthetic Data" src="https://img.shields.io/badge/Synthetic%20Data-0f3452?style=for-the-badge">
</p>
<p align="center"><a href="#implementation-status"><img alt="Explore" src="https://img.shields.io/badge/EXPLORE-SYSTEM-0f766e?style=for-the-badge"></a> <a href="#project-navigation"><img alt="Source" src="https://img.shields.io/badge/BROWSE-SOURCE-2563eb?style=for-the-badge"></a> <a href="https://github.com/VamshiKrishnaMacha/hospital-patient-flow-analytics/issues"><img alt="Issues" src="https://img.shields.io/badge/OPEN-ISSUES-334155?style=for-the-badge"></a></p>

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


