📘 1️⃣ Backend Deep Dive

Overview

The AutoComplyAI backend is built using FastAPI and acts as the core orchestration and intelligence engine of the platform.

It is responsible for:

Handling scan requests

Managing detection routing

Executing hybrid detection engines

Mapping results to MITRE & compliance frameworks

Persisting structured intelligence data

Architectural Flow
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
Database Persistence
    ↓
Structured JSON Response
Core Components
1. API Layer (FastAPI)

REST endpoints

Request validation (Pydantic models)

Structured JSON responses

OpenAPI documentation (/docs)

Benefits:

Type safety

High performance

Built-in Swagger documentation

Async-ready

2. Agent Orchestrator

The Orchestrator determines:

Which detection engine to invoke

Whether to run hybrid scoring

How to aggregate outputs

It supports:

Confidence-based routing

Fallback logic

Multi-engine evaluation

3. Risk Scoring Engine

The backend standardizes risk scoring across engines:

Rule-based weight scoring

ML probability normalization

LLM confidence interpretation

Composite risk score calculation

This ensures consistent severity classification.

4. Mapping Engine

After detection:

Maps findings to MITRE ATT&CK techniques

Maps findings to ISO/NIST controls

Generates compliance-aligned intelligence metadata

5. Persistence Layer

Using PostgreSQL:

Stored entities:

Scan metadata

Detection results

Risk scores

MITRE mappings

Compliance mappings

Audit logs

This supports:

Historical analytics

Reporting

Audit traceability

Backend Design Principles

API-first architecture

Pluggable detection engines

Separation of concerns

Modular routing logic

Enterprise-grade auditability