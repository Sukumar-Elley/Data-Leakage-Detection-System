# LeakShield — ML data-leakage screening and pipeline audit prototype

LeakShield is a local-development portfolio application for identifying potential data leakage and suspicious preprocessing patterns before trusting a machine-learning model's evaluation. It is designed to help an analyst investigate risks, not to certify that data or a pipeline is leakage-free.

## Business use case

A classifier can look accurate when features contain information only available after the prediction event or when preprocessing inadvertently uses evaluation data. This project combines statistical warning signals, pipeline-configuration checks and an interactive dashboard to help prioritize investigation.

| Input | Investigation | Output |
| --- | --- | --- |
| CSV, XLSX, JSON or Parquet dataset | Target proxies, potential contamination, temporal and correlation signals | Risk flags, feature information and suggested remediation |
| JSON pipeline configuration | Known ordering and preprocessing anti-patterns | Structured warnings and suggested next steps |

## How to explore the code

- [Detection orchestration](backend/app/api/routes/detect.py) calls the detector modules and aggregates a report.
- [Target leakage detector](backend/app/detectors/target_leakage.py) combines statistical and Random Forest signals.
- [Pipeline auditor](backend/app/detectors/ml_pipeline_auditor.py) inspects declared step names and configuration.
- [Dataset loader](backend/app/utils/data_loader.py) parses files into pandas DataFrames.
- [Frontend API client](frontend/src/services/api.js) connects the dashboard to the FastAPI routes.

## Local demo checklist

1. Install Docker with Compose and follow the quick start below.
2. Open the dashboard and upload a small synthetic table containing a target, a legitimate feature and a deliberately target-derived feature.
3. Choose the explicit target column, run detection and review the flagged feature and remediation.
4. Try auditing a JSON configuration with preprocessing and an estimator; compare the suggested findings with the actual code and data lineage.
5. Capture screenshots only after the run succeeds. Do not use real customer data for a public demonstration.

## Status and limitations

- Prototype; no independent benchmark, production deployment or automated test suite was established during the documentation review.
- Statistical associations and high importance scores are **indicators**, not proof of leakage. Confirm feature availability, split boundaries and preprocessing fit scope with domain knowledge.
- The pipeline auditor examines supplied configuration; it does not execute or verify arbitrary training code.
- Uploaded datasets and reports are held in process memory; the development API has no authentication layer visible in the inspected routes. Use synthetic/non-sensitive data locally only until authentication, isolation, retention and deployment controls are implemented.
- Docker and pinned dependencies require an actual smoke test; the Compose CORS environment setting should be checked against the list-valued settings field. Legacy XLS parsing may need an additional Excel engine.
- No repository license was visible in the inspected tree. Confirm ownership and permissions before redistributing code or using it in client work.

## Technical reference
## ✨ What's In v2.1

### Dataset-Level Detection (6 Modules)
| Module | Core Algorithms |
|---|---|
| **TrainTestContamination** | Wasserstein distance, KS test, StandardScaler/MinMaxScaler fingerprinting, row deduplication |
| **TargetLeakage** | Random Forest importance, Mutual Information, ANOVA F-test, perfect-predictor detection |
| **TemporalLeakage** | Spearman rank vs time axis, monotonic trend, look-ahead patterns, rolling window audit |
| **StatisticalDistribution** | KS two-sample, chi-square contingency, Mann-Whitney U |
| **FeatureCorrelation** | Pairwise Pearson, surrogate pairs, target proxies, cluster analysis |
| **PreprocessingAudit** | StandardScaler/MinMaxScaler/SMOTE anti-patterns, LabelEncoder before split |

### ML Pipeline Auditor (NEW)
| Check | What It Detects |
|---|---|
| ScalerFittedOnFullData | Scaler fit_transform on full dataset before split |
| ResamplerWithoutEstimator | SMOTE/oversampling outside Pipeline (leaks into test) |
| TargetEncoderLeakage | TargetEncoder/LabelEncoder fitted globally |
| EstimatorNotLast | Model not at final step position |
| FeatureSelectionAfterEstimator | Data snooping via post-fit feature selection |
| ScalerBeforeImputer | Wrong step ordering causing NaN contamination |
| NoEstimatorInPipeline | Preprocessing-only pipeline run on full data |

### Framework Knowledge Base (NEW — 8 frameworks)
`sklearn` · `xgboost` · `lightgbm` · `catboost` · `keras` · `pytorch` · `mlflow` · `huggingface`

Each framework includes:
- All known leakage patterns
- Safe patterns and best practices
- Dangerous API calls to avoid
- Production-safe code template

---

## 🚀 Quick Start

```bash
git clone https://github.com/Sukumar-Elley/Data-Leakage-Detection-System.git
cd Data-Leakage-Detection-System
docker compose up --build

# Frontend:  http://localhost:5173
# API:       http://localhost:8000
# API Docs:  http://localhost:8000/docs
```

---

## 📡 REST API overview

### Dataset Detection
| Method | Endpoint |
|---|---|
| POST | `/api/upload/` |
| POST | `/api/detect/` |
| GET | `/api/detect/reports` |
| GET/DELETE | `/api/detect/reports/{id}` |

### Analytics, Report, Compare, Explain
| GET | `/api/analytics/{id}` · `/api/analytics/{id}/correlations` · `/api/analytics/{id}/feature-profiles` |
| GET | `/api/report/{id}/violations` · `/api/report/{id}/recommendations` |
| GET | `/api/compare/{a}/{b}` · `/api/compare/{a}/{b}/violations-diff` |
| GET | `/api/explain/{id}` · `/api/explain/{id}/{feature}` |

### ML Pipeline (NEW)
| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/pipeline/audit` | Audit a pipeline config JSON |
| GET | `/api/pipeline/audits` | List all pipeline audits |
| GET | `/api/pipeline/audits/{id}` | Get specific audit result |
| GET | `/api/pipeline/frameworks` | All 8 framework knowledge bases |
| GET | `/api/pipeline/frameworks/{name}` | Single framework info |
| GET | `/api/pipeline/frameworks/{name}/best-practice` | Code template + dangerous calls |
| POST | `/api/pipeline/validate-steps` | Quick step-list validation |

---

## 🖥️ Frontend — 6 Tabs in Analysis + Report

| Tab | Contents |
|---|---|
| **Violations** | Filterable cards + Feature Risk Bars view |
| **Report** | Animated gauge, charts, staggered recommendations |
| **Heatmap** | Feature correlation heatmap with cell animations |
| **Features** | Sortable column profile table |
| **Pipeline** | Visual pipeline builder + JSON paste + PipelineVisualizer |
| **ML Insights** | Framework knowledge browser with code templates |

---

## ⚙️ Tech Stack

**Backend:** Python 3.11 · FastAPI · pandas · scikit-learn · scipy · imbalanced-learn · xgboost · lightgbm  
**Frontend:** React 18 · Vite · Syne + IBM Plex Mono · Tailwind · Recharts  
**New components:** PipelineVisualizer · PipelineAuditPanel · MLInsights · FrameworkBadge  
**Deploy:** Docker · Docker Compose · Nginx  

---

*"A machine learning model is only as reliable as the integrity of the pipeline that created it."*
