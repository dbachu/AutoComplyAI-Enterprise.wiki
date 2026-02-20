Welcome to the AutoComplyAI-Enterprise wiki!
Perfect — below is a **clean, GitHub Wiki–ready page** (Markdown formatted).

You can copy this directly into:

> `Wiki → New Page → Architecture Overview`

---

# AutoComplyAI-Enterprise – Architecture & Repository Overview

## 📌 Overview

**AutoComplyAI-Enterprise** is an AI-driven phishing detection and compliance intelligence platform designed to deliver enterprise-grade SOC visibility, hybrid threat detection, and compliance mapping.

The platform combines:

* Multi-layer detection engines (Rule, ML, LLM)
* Intelligent AI orchestration
* MITRE ATT&CK & ISO/NIST compliance mapping
* Executive SOC dashboard with analytics
* Containerized deployment for enterprise environments

This is not just a phishing classifier — it is a full security intelligence pipeline.

---

# 🏗 High-Level Architecture

```
Frontend (React + Vite)
        ↓
FastAPI Backend (REST API)
        ↓
Agent Orchestrator (AI Routing Engine)
        ↓
Detection Engines (Rule | ML | LLM)
        ↓
MITRE & Compliance Mapper
        ↓
PostgreSQL (Persistence Layer)
```

### Architectural Philosophy

* API-first design
* Pluggable detection engines
* Compliance-by-design mapping
* Defense-in-depth detection strategy
* Containerized deployment

---

# 📁 Repository Structure

```
AutoComplyAI-Enterprise/
│
├── backend/                     # FastAPI backend + detection logic
├── frontend/                    # React + Vite SOC dashboard
├── .github/workflows/           # CI/CD automation
├── podman-compose.yml           # Container orchestration
├── requirements.txt             # Backend dependencies
├── README.md                    # Project overview
├── CONTRIBUTING.md              # Contribution guide
└── AutoComplyAI_Local_Execution_Guide.md
```

---

# 🎯 Core Capabilities

## 1️⃣ Hybrid Detection Stack

AutoComplyAI uses a multi-layer detection strategy:

### Detection Modes

* Rule-based detection
* Machine Learning classifier
* Hybrid risk scoring
* LLM mock mode
* OpenAI-powered semantic analysis

This layered approach reduces blind spots and improves detection confidence.

---

## 2️⃣ AI Agent Orchestrator

The Agent Orchestrator dynamically selects the optimal detection engine based on:

* Risk signals
* Confidence scoring
* Contextual indicators

This enables:

* Adaptive detection routing
* Reduced false positives
* Intelligent threat evaluation

---

## 3️⃣ MITRE & Compliance Mapping

Every detection can be mapped to:

* MITRE ATT&CK techniques
* ISO controls
* NIST framework controls

This bridges the gap between:

Security Operations ↔ Governance ↔ Compliance

The system produces compliance-aware intelligence reports.

---

## 4️⃣ SOC Dashboard & Analytics

The frontend (React + Vite) provides:

* KPI metrics
* Detection distributions
* Risk trend visualizations
* MITRE frequency charts
* Executive summaries
* Export capabilities (PDF / JSON / CSV)

This delivers operational visibility and executive-ready reporting.

---

# 🗄 Persistence Layer

PostgreSQL stores:

* Scan results
* Risk scores
* Detection metadata
* MITRE mappings
* Compliance mappings
* Audit logs

This ensures:

* Data integrity
* Audit traceability
* Historical analytics capability

---

# 🚀 Deployment & Execution

The platform supports containerized deployment:

### Using Podman

```
podman-compose up --build
```

### Using Docker

```
docker-compose up --build
```

### Default Local Endpoints

Frontend:

```
http://localhost:5173
```

Backend (Swagger Docs):

```
http://localhost:8000/docs
```

---

# 🧠 Architectural Principles

### AI-Driven Detection Orchestration

Intelligent routing selects detection strategies based on contextual signals and confidence scoring.

### Defense-in-Depth Design

Rule + ML + LLM layers provide redundancy and reduce detection blind spots.

### Compliance-by-Design

Threat findings are automatically mapped to compliance frameworks to support audit readiness.

### API-First Architecture

Frontend and backend are fully decoupled, enabling scalability and future integrations.

### Pluggable Detection Engines

Detection engines can be upgraded or replaced without disrupting orchestration flow.

### Auditability & Traceability

All detections and risk scores are persisted for enterprise audit and compliance review.

### Containerized & Cloud-Ready

Built for Docker/Podman deployment, supporting enterprise scalability and portability.

---

# 🔒 Security & Enterprise Positioning

AutoComplyAI-Enterprise is designed to:

* Serve SOC teams
* Support compliance teams
* Provide executive-level visibility
* Scale across containerized environments
* Evolve toward microservices architecture

This architecture positions the platform as:

**Enterprise-ready AI security intelligence infrastructure**

---

# 📈 Future Roadmap Considerations

Potential enterprise enhancements:

* CI/CD testing for detection engines
* Security scanning in pipelines
* RBAC authentication layer
* Multi-tenant architecture
* Real-time streaming detection
* Microservices decomposition

---

# 🏁 Conclusion

AutoComplyAI-Enterprise delivers:

* Hybrid AI detection
* Intelligent orchestration
* Compliance-aware intelligence
* Executive analytics
* Enterprise deployment readiness

It is a scalable, AI-enabled security intelligence platform designed to bridge detection, orchestration, compliance, and executive visibility.


