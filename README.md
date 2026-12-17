# 🔐 Production Fraud Detection ML Pipeline

> Feature-engineered XGBoost pipeline that surfaces high-risk financing accounts.

**ML and MLOps** · **Highlight:** 80+ engineered features in production

`Python` · `XGBoost` · `Feature engineering`

## Overview

| | |
|---|---|
| **Problem** | Financing teams needed to identify high-risk accounts proactively and not only through reactive review. |
| **Solution** | A production pipeline that builds 80+ features, scores accounts with XGBoost and prioritizes them for analyst review. |
| **Users** | Fraud and risk analysts, and financing operations teams |

## Impact

- 80+ engineered features
- Proactive identification of high-risk financing accounts

## Architecture

```mermaid
flowchart TB
  D[(Financing account data)]:::data --> F[🛠️ Feature pipeline<br/>80+ features]:::app
  F --> M[🧠 XGBoost classifier]:::ai
  M --> S[Account risk scores]:::app
  S --> Q[Prioritized review queue]:::app
  Q --> A{{👤 Risk analyst review}}:::guard
  classDef io fill:#E3F2FD,stroke:#1565C0,color:#0D2B45,stroke-width:2px
  classDef app fill:#E0F7FA,stroke:#00838F,color:#0D2B45
  classDef ai fill:#EDE7F6,stroke:#5E35B1,color:#0D2B45,stroke-width:2px
  classDef data fill:#FFF3E0,stroke:#EF6C00,color:#0D2B45
  classDef guard fill:#FFEBEE,stroke:#C62828,color:#0D2B45,stroke-width:2px
```

## End-to-end call flow

```mermaid
sequenceDiagram
  autonumber
  participant D as Account data
  participant F as Feature pipeline
  participant M as XGBoost model
  participant Q as Review queue
  actor A as Risk analyst
  D->>F: Financing account records
  F->>F: Validate and engineer features
  F->>M: Feature vectors
  M->>Q: Risk scores
  Q->>A: Higher-risk accounts first
  A->>A: Review under established process
```

## AI and engineering concepts

| Concept | How it applies |
|---|---|
| **Feature engineering** | Raw account data becomes 80+ model signals. |
| **Supervised classification** | XGBoost predicts account-level risk. |
| **Human in the loop** | Scores prioritize work, and analysts decide. |

### Step by step

1. Load approved financing-account records.
2. Check required inputs before feature processing.
3. Run the feature pipeline for eligible accounts.
4. Create the engineered feature representation.
5. Apply the trained XGBoost model to each record.
6. Generate model predictions for operational use.
7. Identify higher-risk accounts for review.
8. Risk team reviews prioritized records and follows process.

## Tech stack

| Layer | Technology |
|---|---|
| ML | XGBoost |
| Features | 80+ engineered features |
| Language | Python |

## Techniques used

- Feature engineering
- Supervised classification
- Risk scoring and prioritization
- Analyst review

## Evals (proposed)

PR-AUC, recall at fixed review capacity, precision, false-positive burden, calibration, temporal holdout validation, and segment-level monitoring.

| Metric | What it measures |
|---|---|
| PR-AUC | Quality on rare positives |
| Recall at review capacity | Cases caught within analyst bandwidth |
| False-positive rate | Wasted review effort |

## Observability (proposed)

Track feature freshness, missingness, score distributions, model version, scoring failures, and analyst outcomes.

| Stage | Signals to capture |
|---|---|
| Features | Freshness, missing values |
| Model | Version, score distribution |
| Outcomes | Analyst decisions |

## Safety and guardrails (recommended)

Keep model scores as decision support and follow approved review processes.

## Production hardening (next steps)

- Monitor feature freshness and missing values
- Add per-score explanations

---
*Sanitized case study. No proprietary code, data or internal identifiers are included.*

[← Back to portfolio](../../README.md)
