
# Backend Deep Dive

## Overview

The AutoComplyAI backend is built using **FastAPI** and serves as the intelligence core of the platform.

It is responsible for:

* Handling scan requests
* Managing detection orchestration
* Executing hybrid detection engines
* Mapping findings to MITRE & compliance frameworks
* Persisting structured intelligence data

---

## High-Level Flow

```text
Client Request
    ↓
FastAPI Route
    ↓
Agent Orchestrator
    ↓
Detection Engine (Rule | ML | LLM)
    ↓
Risk Scoring & Normalization
    ↓
MITRE & Compliance Mapping
    ↓
PostgreSQL Persistence
    ↓
Structured JSON Response
```

---

## Core Components

### 1. API Layer (FastAPI)

* REST endpoints
* Pydantic validation models
* Structured JSON responses
* Swagger documentation (`/docs`)

Benefits:

* High performance
* Async support
* Automatic OpenAPI generation
* Clear schema validation

---

### 2. Agent Orchestrator

The Orchestrator dynamically determines:

* Which detection engine to invoke
* Whether hybrid scoring is required
* How to aggregate outputs

Capabilities:

* Confidence-based routing
* Fallback logic
* Multi-engine execution
* Score normalization

---

### 3. Risk Scoring Engine

Standardizes scoring across detection engines:

* Rule weight scoring
* ML probability normalization
* LLM contextual confidence scoring
* Composite risk calculation

Ensures consistent severity classification across all detection types.

---

### 4. Compliance & Threat Mapping Engine

After detection:

* Maps findings to MITRE ATT&CK techniques
* Aligns detections with ISO/NIST controls
* Generates compliance-aligned intelligence metadata

This bridges Security Operations and Governance.

---

### 5. Persistence Layer

Using PostgreSQL to store:

* Scan results
* Risk scores
* Engine metadata
* MITRE mappings
* Compliance mappings
* Audit logs

Supports:

* Historical analytics
* Audit traceability
* Executive reporting

---

## Backend Design Principles

* API-first architecture
* Modular orchestration logic
* Pluggable detection engines
* Compliance-by-design
* Enterprise auditability

---
