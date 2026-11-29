# Integrating MLSecOps into the IRIS Pipeline (MLOps Week 8)

**Student Name:** Nitin Chauhan  
**Roll Number:** `22f2001251`  
**Course:** Machine Learning Operations (MLOps) — Graded Assignment Week 8  
**Degree:** IIT Madras BS Degree in Data Science and Applications  
**Official Repository:** [`IITM-22f2001251/22f2001251_MLOPS_WEEKLY_ASSIGNMENT`](https://github.com/IITM-22f2001251/22f2001251_MLOPS_WEEKLY_ASSIGNMENT)  
**Branch:** `week_8`  
**Assigned Evaluator:** `IITMBSMLOps` (`da5014_1@study.iitm.ac.in`)  
**GCP Project / Workbench:** `project-97a8c7d5-b469-40bc-80c` (`mlops`, `us-central1-a`)  
**Term & Year:** SEPT 2026

---

## 1. Overview: MLSecOps Across the IRIS Lifecycle

While DVC, MLflow, Pytest CI, Docker, and GKE protect operational reliability and deployment repeatability, they do not defend against adversarial manipulation of training data, model artifacts, or inference inputs. In Week 8, we integrate **MLSecOps** into the IRIS pipeline:

```mermaid
flowchart LR
    A["Data Ingestion<br/>data/iris.csv (Clean Baseline)"] --> B["Pre-Training Security Gates<br/>Schema, Domain Bounds, KS Drift, IsolationForest"]
    B -->|"Clean Data Passed"| C["Model Training<br/>DecisionTreeClassifier"]
    B -->|"5% / 10% / 50% Poisoned Flagged"| D["Quarantine & Audit Report<br/>outputs/mlsecops_security_audit.json"]
    C --> E["MLflow Tracking & UI Comparison<br/>iris-mlsecops-data-poisoning"]
    E --> F["Data Quantity vs. Quality Audit<br/>Sanitization Restores Performance"]
```

---

## 2. Task Breakdown & Results

### Task 1: ML Security Threat Vectors

| Threat Vector | Target Stage | How It Works | Real-World Example |
| :--- | :--- | :--- | :--- |
| **Data Poisoning** | Data Ingestion / Training Data | Adversary corrupts features or labels (even 5%–10% can shift boundaries or degrade accuracy). | Coordinated spam/fraud mislabeling in user feedback pipelines or compromised open training datasets. |
| **Adversarial Examples** | Inference API / Input | Imperceptible $\epsilon$-perturbations added at inference time cause misclassification while clean accuracy stays intact. | Adversarial patches on physical traffic signs causing autonomous perception models to misclassify speed limits. |
| **Model Extraction** | Model Artifacts / Inference API | Attacker queries a deployed API repeatedly to train a surrogate clone or steal model behavior. | Competitors probing a proprietary pricing/risk API to reconstruct decision logic without weight access. |
| **Prompt Injection** | Inference API / LLM Layer | Untrusted natural-language input embeds malicious instructions that override system behavior. | Hidden instructions inside a document/resume tricking an LLM pipeline into bypassing rules or leaking context. |

### Task 2: Poisoning the IRIS Dataset (`src/poison_data.py`)

Generated deterministic baseline (`0%`) and poisoned (`5%`, `10%`, `50%`) IRIS variants in `data/poisoned/` by replacing all four morphological features (`sepal_length`, `sepal_width`, `petal_length`, `petal_width`) of corrupted rows with random values in `[0.1, 10.0]` and assigning random species labels:

- `data/poisoned/iris_clean_0pct.csv` (`0/150` corrupted)
- `data/poisoned/iris_poisoned_5pct.csv` (`8/150` corrupted)
- `data/poisoned/iris_poisoned_10pct.csv` (`15/150` corrupted)
- `data/poisoned/iris_poisoned_50pct.csv` (`75/150` corrupted)
- `data/poisoned/poisoning_manifest.json` (SHA-256 checksums, exact corrupted indices, and distribution summaries)

### Task 3 & 4: MLflow Experiment Tracking & Validation Analysis (`src/mlsecops_pipeline.py`)

Logged all four runs into MLflow experiment `iris-mlsecops-data-poisoning` (`sqlite:///mlflow.db`) with `poisoning_level` as a parameter and `accuracy`, `precision`, `recall`, `f1_score` as metrics:

| MLflow Run Name | `poisoning_level` | `accuracy` | `precision` | `recall` | `f1_score` | `clean_holdout_accuracy` | Security Gate Passed |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `poison_0pct_clean_baseline` | `0%` | `0.9667` | `0.9697` | `0.9667` | `0.9666` | `0.9667` | `True` |
| `poison_5pct` | `5%` | `0.9333` | `0.9394` | `0.9394` | `0.9333` | `0.9667` | `False` |
| `poison_10pct` | `10%` | `0.9000` | `0.9028` | `0.8956` | `0.8977` | `0.9667` | `False` |
| `poison_50pct` | `50%` | `0.6667` | `0.6774` | `0.6707` | `0.6672` | `0.8333` | `False` |

**Key Insights:**
1. **Degradation Onset:** Measurable drop starts at **5%** (`0.9667 -> 0.9333`); **10%** breaches the `0.90` production quality gate (`Recall=0.8956`, `F1=0.8977`). On linear models (`LogisticRegression`), clean-holdout accuracy already drops to `0.7333` at 5% poisoning.
2. **Metrics Affected First:** Macro **Recall** and **F1-score** fall below `0.90` at 10% before aggregate Accuracy drops below `0.90`.
3. **Behavior at 50% Corruption:** Compared to a 3-class random baseline (`33.3%`), the tree still achieves **66.67%** (dataset val) and **83.33%** (clean holdout) because the surviving 50% clean cluster remains tightly grouped in 4D space while uniform noise is dispersed sparsely.

### Task 5: Mitigation Strategies & Data Quantity vs. Quality (`src/security_validation.py`)

Implemented pre-training defense gates achieving **100% poisoning detection recall** at `5%` & `10%` and **98.67% recall (`74/75` rows, precision `92.50%`)** at `50%` corruption:
- **Schema & Botanical Domain Bounds** (`validate_schema_and_domain`)
- **Two-Sample KS Drift & Std-Ratio Gate** (`check_statistical_drift`)
- **IsolationForest + Z-Score Multivariate Anomaly Gate** (`detect_poisoned_samples`)
- **SHA-256 Data Provenance** (`poisoning_manifest.json`)

| Scenario | Train Samples | Clean Val Accuracy | Clean Val F1 |
| :--- | :---: | :---: | :---: |
| Clean Baseline (`1x`) | `120` | `0.9667` | `0.9666` |
| `50%` Poisoned (`1x`) | `120` | `0.8333` | `0.8222` |
| `50%` Poisoned Oversampled (`2x`) | `240` | `0.8333` | `0.8222` |
| `50%` Poisoned Oversampled (`5x`) | `600` | `0.8333` | `0.8222` |
| **Sanitized via MLSecOps Gates** | **`58`** | **`0.9333`** | **`0.9333`** |

Increasing quantity (`120 -> 600` poisoned rows) yields **zero improvement**, whereas filtering contaminated rows via security gates restores accuracy from **83.33% to 93.33%**.

---

## 3. Reproduction Guide

```bash
git checkout week_8
pip install -r requirements-dev.txt

# 1. Generate poisoned datasets (0%, 5%, 10%, 50%)
python -m src.poison_data

# 2. Run MLflow poisoning experiments & security audit
python -m src.mlsecops_pipeline

# 3. Launch MLflow Comparison UI
mlflow ui --backend-store-uri sqlite:///mlflow.db --port 5000

# 4. Run automated MLSecOps & quality gate test suite
python -m pytest tests/test_mlsecops_security.py tests/test_data_validation.py tests/test_model_evaluation.py -v --tb=short
```
