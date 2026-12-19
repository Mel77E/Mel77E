# Melda Elmas

**Applied Industrial AI & Process Engineering | Bridging Shop-Floor OT, Robotics, and Deterministic-First AI Systems**

Chemical & Process Engineer with hands-on expertise in nanotechnology, polymer/sol-gel thermal curing, and industrial automation. I design verifiable software bridges between physical production assets (PLCs, robotics, curing units, plant documentation) and modern Python/FastAPI/AI pipelines—keeping safety-critical control loops strictly deterministic.

---

## Engineering Principles

* **Deterministic First, AI Second:** Safety interlocks, parsing, and hard process constraints stay rule-based. LLMs and agents operate only in bounded, schema-validated, read-only or fallback layers.
* **OT-to-IT Grounding:** Built from shop-floor realities—KUKA KRL motion logic, Node-RED/MQTT telemetry, phase-aware SPC, and EU Digital Product Passport (DPP) compliance.
* **Measurable & Reproducible:** Every reference architecture ships with automated test/eval suites, explicit pass/fail criteria, and zero-cost offline reproducibility.

---
## System Architecture Map (OT-to-AI)

```mermaid
flowchart TB
    subgraph OT["1. Shop-Floor OT & Physical Domain"]
        R["KUKA Robotics & PLC Logic"]
        P["Sol-Gel / Polymer Thermal Curing"]
        D["EN/DE Chemical & Polymer TDS"]
    end

    subgraph CORE["2. Deterministic Engineering & Control Core"]
        K["kuka-krl-digital-twin-bridge<br/>KRL-to-IR v1.0 & MQTT / Node-RED"]
        N["nodered-robotics-kpi-pipeline<br/>MySQL → Node-RED → Exception QA"]
        S["process-batch-spc-guard (L1–L2)<br/>Safety Interlocks, SPC & CO₂ Delta"]
        T["industrial-tds-extractor (Core)<br/>Deterministic Parser & Pydantic"]
    end

    subgraph AI["3. Bounded AI, Compliance & Human-in-the-Loop"]
        DT["Digital Twin Sync & Audited OEE KPIs"]
        AG["Read-Only HITL Triage Agent<br/>(control_write_permitted = False)"]
        DPP["Field-Level LLM Fallback & FinOps<br/>→ EU Digital Product Passport (DPP)"]
    end

    R --> K --> DT
    R --> N --> DT
    P --> S --> AG
    D --> T --> DPP

    style OT fill:none,stroke:#6b7280,stroke-width:1.5px,stroke-dasharray: 4 4
    style CORE fill:none,stroke:#2563eb,stroke-width:2px
    style AI fill:none,stroke:#0d9488,stroke-width:2px





## Selected Reference Architectures

| Repository | Domain | Architecture & Verification Focus | Core Stack |
| :--- | :--- | :--- | :--- |
| **[`process-batch-spc-guard`](https://github.com/Mel77E/process-batch-spc-guard)** | Process Engineering & Industrial AI | 3-layer deterministic safety interlocks, phase-aware SPC & energy/CO₂ drift monitor, and strictly read-only HITL triage agent (with abstention evals) for a synthetic sol-gel curing unit. | Python, FastAPI, Pydantic, Pytest |
| **[`industrial-tds-extractor`](https://github.com/Mel77E/industrial-tds-extractor)** | EU DPP & Document AI | Deterministic-first hybrid extraction for EN/DE EU Digital Product Passport (DPP) datasheets with field-level LLM fallback, FinOps cost telemetry, and 3-tier benchmarks. | Python, FastAPI, Pydantic, CI |
| **[`kuka-krl-digital-twin-bridge`](https://github.com/Mel77E/kuka-krl-digital-twin-bridge)** | Industrial Robotics & OT/IT | Fault-tolerant ("No Crash") KUKA KRL-to-IR v1.0 parser and bi-directional MQTT / Node-RED Digital Twin bridge with automated CI validation. | Node.js, JavaScript, MQTT, Node-RED |
| **[`nodered-robotics-kpi-pipeline`](https://github.com/Mel77E/nodered-robotics-kpi-pipeline)** | Manufacturing Analytics & OEE | Automated `MySQL → Node-RED → Exception-Based QA → Multi-Sheet Excel` pipeline for industrial robotics KPI curation, audit logging, and CI-verified validation. | Python, Node-RED, MySQL, CI |

---

## Core Technical Stack

* **Physical & Industrial Domains:** Chemical & Process Engineering, Sol-Gel / Polymer Thermal Curing, SPC & Process Control, Robotics Telemetry (KUKA KRL), OEE/KPI Engineering, EU Digital Product Passport (DPP)
* **Backend, Data & OT Integration:** Python, FastAPI, Pydantic v2, Node.js, Node-RED, MQTT, MySQL, Automated Testing (`pytest`) & GitHub Actions CI
* **Applied AI Systems:** Hybrid Deterministic + LLM Pipelines, Read-Only HITL Triage Agents, Structured Outputs, Agent Evals & Abstention Testing, FinOps Cost Telemetry

---

> **Clean-Room & IP Notice:** All public repositories in this profile are built from scratch using 100% synthetic datasets and reference implementations. No proprietary plant, customer, or employer data is included.

<!-- Proudly created with GPRM ( https://gprm.itsvg.in ) -->
