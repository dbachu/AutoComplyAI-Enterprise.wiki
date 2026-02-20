

# Detection Engine Technical Design

## Overview

AutoComplyAI implements a multi-layer, hybrid detection architecture to maximize detection coverage and reduce false positives.

---

## Detection Layers

### 1. Rule-Based Engine

Deterministic logic including:

* Suspicious keywords
* Domain pattern analysis
* URL anomaly detection
* Header inconsistencies

Advantages:

* Fast execution
* Transparent logic
* Low compute overhead

Limitations:

* Static rules
* Limited contextual reasoning

---

### 2. Machine Learning Engine

Supervised classifier trained on phishing datasets.

Capabilities:

* Pattern recognition
* Behavioral anomaly detection
* Probability-based scoring

Output:

* Risk probability score
* Model confidence level

---

### 3. LLM-Based Contextual Engine

Uses semantic reasoning to detect:

* Social engineering tone
* Impersonation attempts
* Urgency manipulation
* Contextual deception

Advantages:

* Context awareness
* Language nuance detection
* Adaptive intelligence

---

## Hybrid Risk Model

Composite risk calculation:

```
Final Risk Score =
  (Rule Weight × Rule Score)
+ (ML Weight × ML Probability)
+ (LLM Weight × Context Score)
```

Benefits:

* Defense-in-depth
* Reduced blind spots
* Increased detection confidence

---

## Extensibility Model

New engines can be added by:

1. Implementing a standardized detection interface
2. Registering the engine with the orchestrator
3. Defining score normalization logic

Future possibilities:

* Graph-based threat modeling
* External threat intelligence APIs
* Behavioral analytics engines
* Federated AI models

---

# 📄 Page 3: API Reference Overview

# API Reference Overview

## Base URL

```
http://localhost:8000
```
