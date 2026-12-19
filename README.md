## Melda Elmas

**Process Digitalization, Industrial Automation & Applied AI** · Hamburg, Germany

I build deterministic-first industrial software connecting shop-floor systems (PLCs, robotics, OPC UA, MQTT) with automated data quality pipelines and applied AI. Background in Chemical & Process Engineering (BASF, R&D/automotive), industrial robotics & OPC UA (Fraunhofer IFAM), and Python data automation (Statista).

---

### Industrial OT-to-AI Reference Architecture

```mermaid
flowchart LR
    subgraph OT ["Shop-Floor & Edge (OT)"]
        A["KUKA KRL & MQTT<br/>kuka-krl-digital-twin-bridge"]
        B["Beckhoff TwinCAT & OPC UA<br/>SHM Telemetry + ML (M.Sc. Thesis)"]
    end

    subgraph DATA ["Data Ops & Quality (IT)"]
        C["MySQL 8.0 & Node-RED<br/>nodered-robotics-kpi-pipeline"]
    end

    subgraph AI ["Applied AI & Compliance"]
        D["Hybrid LLM / EU DPP<br/>industrial-tds-extractor"]
    end

    A --> C
    B --> C
    C --> D
```

---

### Reference Repositories

| Repository | Layer | Engineering Focus | CI |
| :--- | :--- | :--- | :--- |
| **[`industrial-tds-extractor`](https://github.com/Mel77E/industrial-tds-extractor)** | Applied AI / EU DPP | Deterministic-first bilingual (EN/DE) technical datasheet extraction with FastAPI, Pydantic validation, and targeted LLM fallback | [![CI](https://github.com/Mel77E/industrial-tds-extractor/actions/workflows/ci.yml/badge.svg)](https://github.com/Mel77E/industrial-tds-extractor/actions/workflows/ci.yml) |
| **[`nodered-robotics-kpi-pipeline`](https://github.com/Mel77E/nodered-robotics-kpi-pipeline)** | Data Ops & QA | Automated MySQL 8.0 -> Node-RED -> exception-based QA validation, audit logging, and multi-sheet Excel reporting | [![CI](https://github.com/Mel77E/nodered-robotics-kpi-pipeline/actions/workflows/ci.yml/badge.svg)](https://github.com/Mel77E/nodered-robotics-kpi-pipeline/actions/workflows/ci.yml) |
| **[`kuka-krl-digital-twin-bridge`](https://github.com/Mel77E/kuka-krl-digital-twin-bridge)** | Robotics / Digital Twin | Fault-tolerant ("No Crash") KUKA KRL-to-IR v1.0 parser and bi-directional MQTT/Node-RED bridge in Node.js (ESM) | [![CI](https://github.com/Mel77E/kuka-krl-digital-twin-bridge/actions/workflows/ci.yml/badge.svg)](https://github.com/Mel77E/kuka-krl-digital-twin-bridge/actions/workflows/ci.yml) |

---

### Engineering Principles

* **Deterministic-first AI:** Parse structured industrial rules and schemas deterministically before invoking LLMs, keeping hallucination risk and runtime costs bounded.
* **Fault-tolerant OT/IT boundaries:** Malformed robot commands, noisy sensor streams, or intermittent broker outages must degrade safely without crashing runtime loops.
* **Reproducible verification:** Every reference pipeline ships with synthetic test data, containerized local stacks, and automated CI checks.

---

### Core Technical Stack

| Domain | Technologies |
| :--- | :--- |
| **OT, PLC & Robotics** | Beckhoff TwinCAT, OPC UA, MQTT, KUKA KRL, Node-RED, Digital Twins |
| **Backend & Data Pipelines** | Python, Node.js (ESM), FastAPI, MySQL 8.0, Pandas, Pydantic |
| **Applied AI & Analytics** | Hybrid LLM Extraction, Machine Learning (SHM / Anomaly Detection), KPI & QA Automation |
| **Infrastructure & Verification** | Docker, Docker Compose, GitHub Actions CI, Pytest, `node --test` |

<!-- Proudly created with GPRM ( https://gprm.itsvg.in ) -->
