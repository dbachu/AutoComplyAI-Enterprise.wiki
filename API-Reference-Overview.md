# API Reference Overview
## Base URL
```
http://localhost:8000
```
## Swagger Documentation:

```
http://localhost:8000/docs
```

---

## Endpoints

### POST /scan

Submit content for phishing analysis.

Request:

```json
{
  "content": "Email body or message text",
  "mode": "rule | ml | hybrid | llm"
}
```

Response:

```json
{
  "risk_score": 0.87,
  "severity": "High",
  "engine_used": "hybrid",
  "confidence": 0.92,
  "mitre_mapping": [...],
  "compliance_mapping": [...]
}
```

---

### GET /health

Returns system health status.

Response:

```json
{
  "status": "healthy"
}
```

---

### GET /reports

Returns historical scan results.

Response:

```json
[
  {
    "scan_id": "123",
    "risk_score": 0.76,
    "severity": "Medium",
    "timestamp": "2026-01-15T10:21:00"
  }
]
```

---

## API Design Principles

* RESTful structure
* JSON communication
* Clear severity normalization
* Extensible schema
* Swagger documentation support

---
