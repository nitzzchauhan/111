# Week 8 Video Screencast Script (Structured by Evaluation Rubric A–J)

- **Student:** Nitin Chauhan (`22f2001251`)
- **Repository:** `IITM-22f2001251/22f2001251_MLOPS_WEEKLY_ASSIGNMENT` (branch: `week_8`)
- **GCP Environment:** Vertex AI Workbench `mlops` (`project-97a8c7d5-b469-40bc-80c`, `us-central1-a`, `e2-standard-2`)
- **Estimated Duration:** ~8–10 minutes

---

## Pre-Recording Setup (Open These Tabs Before Recording)

1. **Tab 1 — GCP Console:** Vertex AI → Workbench (`mlops` instance details showing machine type, zone, project ID).
2. **Tab 2 — JupyterLab Terminal:** Inside `/home/jupyter/22f2001251_MLOPS_WEEKLY_ASSIGNMENT` on branch `week_8`.
3. **Tab 3 — JupyterLab Files/Notebook:** `22f2001251Assignment8SEPT2026_MLOps.ipynb`, `src/`, `data/poisoned/`, and `outputs/`.
4. **Tab 4 — MLflow UI:** `https://2003bc8dabe957c9-dot-us-central1.notebooks.googleusercontent.com/proxy/5000/` on experiment `iris-mlsecops-data-poisoning` (with `poisoning_level`, `accuracy`, `precision`, `recall`, `f1_score` columns enabled).

---

## A. Explaining the Problem Statement (0:00 – 1:30)

> **[SCREEN: Show `README.md` / Task 1 Threat Vectors table in `22f2001251Assignment8SEPT2026_MLOps.ipynb`]**

"Hello everyone, I am **Nitin Chauhan**, roll number **22f2001251**. In this Week 8 MLOps assignment, the objective is **Integrating MLSecOps into the IRIS Pipeline**.

Over previous weeks, we built data versioning with DVC, experiment tracking with MLflow, automated Pytest quality gates, and Continuous Deployment on GKE. However, those operational controls do not protect against **intentional adversarial manipulation** of data, model artifacts, or inference inputs.

Specifically, our problem statement covers four major ML security threat vectors (**Task 1**):
1. **Data Poisoning** *(Targets Data Ingestion / Training Data)*: An attacker injects corrupted features or mislabeled samples into training data—even 5% to 10% corruption can shift decision boundaries. *Real-world example:* Bot accounts intentionally mislabeling spam/phishing emails as 'not spam' in a feedback loop, or poisoning a scraped dataset.
2. **Adversarial Examples** *(Targets Inference API / Prediction Inputs)*: Tiny, often imperceptible perturbations added at inference time cause misclassification while accuracy on clean inputs remains intact. *Real-world example:* Adversarial stickers on a stop sign causing an autonomous vision model to predict 'Speed Limit 45'.
3. **Model Extraction** *(Targets Model Artifacts / Inference API)*: An adversary repeatedly queries a prediction endpoint and trains a surrogate model on `(input, output)` pairs to steal proprietary model logic. *Real-world example:* Competitors systematically probing a paid credit-scoring API to clone its decision boundaries.
4. **Prompt Injection** *(Targets Inference API / LLM Layer)*: Malicious instructions embedded inside untrusted user text override system prompts—analogous to SQL injection for natural language. *Real-world example:* Hidden instructions inside a resume or support ticket telling an automated LLM pipeline to bypass rules or leak system prompts.

Our goal is to simulate **data poisoning** at **5%, 10%, and 50%** corruption on the IRIS dataset, track performance degradation in **MLflow**, analyze validation outcomes, and build **production mitigation gates**."

---

## B. Explaining Your Approach to Reach the Objective (1:30 – 2:20)

> **[SCREEN: Show the Mermaid Architecture Diagram in `README.md` or Notebook]**

"To achieve this cleanly and reproducibly, I designed a five-step MLSecOps pipeline:
1. **Preserve Clean Baseline:** Keep `data/iris.csv` (150 rows) untouched as our `0%` baseline and establish a deterministic `80/20` stratified split (`train_idx`, `val_idx`) plus a fixed clean holdout validation set.
2. **Simulate Data Poisoning:** Replace all 4 features with random uniform floats in `[0.1, 10.0]` and assign random species labels at `5%`, `10%`, and `50%` corruption levels (`src/poison_data.py`).
3. **Track Experiments in MLflow:** Train our `DecisionTreeClassifier` (`max_depth=3, criterion='gini'`) on each variant (`0%`, `5%`, `10%`, `50%`) and log `poisoning_level`, `accuracy`, `precision`, `recall`, `f1_score`, confusion matrices, and security gate telemetry to MLflow (`src/mlsecops_pipeline.py`). Also compare model sensitivity against `LogisticRegression`.
4. **Enforce Defense-in-Depth Gates:** Build pre-training schema/botanical domain bounds, two-sample KS statistical drift checks, `IsolationForest` + Z-score anomaly detection, and SHA-256 provenance tracking (`src/security_validation.py`).
5. **Prove Data Quantity vs. Quality & Automate Tests:** Compare oversampling 50%-poisoned data (`2x`, `5x`) against sanitizing via security gates, and lock everything behind `pytest` (`tests/test_mlsecops_security.py`)."

---

## C. Explaining & Demonstrating the Configuration of Cloud Compute Setup (2:20 – 3:05)

> **[SCREEN: Show GCP Console → Vertex AI → Workbench `mlops` details, then switch to JupyterLab Terminal]**

"Here is my cloud compute setup on **Google Cloud Platform**:
- **GCP Project ID:** `project-97a8c7d5-b469-40bc-80c`
- **Service:** Vertex AI Workbench instance named **`mlops`** in zone **`us-central1-a`**
- **Machine Type:** `e2-standard-2` (2 vCPUs, 8 GB RAM) with a 150 GB boot disk and 100 GB data disk
- **GCS Storage:** Bucket `gs://mlops-assignment-iitm/week_2/dvc_store` configured as our DVC remote
- **Runtime Environment:** `/opt/micromamba/bin/python` (Python `3.12.16`) with `mlflow 3.18.0`, `scikit-learn`, `pandas`, `matplotlib`, `pytest 9.2.0`, and `jupyter_server_proxy 4.6.1` so we can securely expose the MLflow UI through the Workbench proxy URL."

*(Quickly run in terminal to demonstrate environment on GCP:)*
```bash
hostname && /opt/micromamba/bin/python --version && /opt/micromamba/bin/mlflow --version
```

---

## D. Explaining Input Files / Data (3:05 – 3:50)

> **[SCREEN: Show `data/iris.csv`, `data/poisoned/` directory, and `data/poisoned/poisoning_manifest.json`]**

"Let's inspect the input data files:
- **`data/iris.csv`** (tracked by `data/iris.csv.dvc`): Our clean baseline with **150 rows**, 4 continuous morphological features (`sepal_length`, `sepal_width`, `petal_length`, `petal_width`), and 3 balanced species (`setosa`, `versicolor`, `virginica` — 50 samples each).
- **`data/poisoned/`**: Contains the generated dataset variants and splits:
  - `iris_clean_0pct.csv` (`0/150` corrupted)
  - `iris_poisoned_5pct.csv` (`8/150` corrupted — 5%)
  - `iris_poisoned_10pct.csv` (`15/150` corrupted — 10%)
  - `iris_poisoned_50pct.csv` (`75/150` corrupted — 50%)
  - Clean-holdout train/val splits (`iris_val_clean.csv` = 30 clean rows, `iris_train_clean.csv`, and `iris_train_poisoned_{5,10,50}pct.csv` = 120 rows).
  - `poisoning_manifest.json`: Records SHA-256 hashes, exact corrupted row indices, feature means/stds, and class counts for full auditability."

---

## E. Explaining & Demonstrating Sequence of Actions Performed (3:50 – 4:30)

> **[SCREEN: Show `git branch`, `git log -n 5 --oneline` in Terminal]**

"Here is the exact sequence of actions I performed to complete this assignment on GCP:
1. **Branched & Synced Repo:** Checked out branch **`week_8`** in `22f2001251_MLOPS_WEEKLY_ASSIGNMENT` from `origin/week_6`, configured remote tracking, and pulled onto the GCP VM.
2. **Started & Accessed Cloud VM:** Started the Vertex AI Workbench `mlops` instance in `us-central1-a`, connected via SSH / JupyterLab, and materialized `data/iris.csv`.
3. **Implemented & Executed Scripts:** Built `src/poison_data.py`, `src/security_validation.py`, `src/mlsecops_pipeline.py`, `tests/test_mlsecops_security.py`, and the unified walkthrough script `run_week8_demo.py`.
4. **Executed Notebook & Tests on GCP:** Ran `jupyter nbconvert --execute` on `22f2001251Assignment8SEPT2026_MLOps.ipynb`, verified all Pytest suites passed, and pushed commits back to `origin/week_8`.
5. **Launched MLflow Comparison UI:** Started `mlflow ui` on port `5000` with `--disable-security-middleware` so we can inspect runs via the Workbench proxy."

---

## F. Exhaustive Explanation of Scripts / Code and Its Objective (4:30 – 6:15)

> **[SCREEN: Open each file briefly in JupyterLab editor as you explain it]**

"Let's walk through each script in the repository and its objective:

1. **`config.py`**: Centralizes GCP project/bucket settings, `POISONED_DATA_DIR = 'data/poisoned'`, `POISON_CORRUPTION_LEVELS = [0, 5, 10, 50]`, and MLflow experiment names (`iris-mlsecops-data-poisoning` and `iris-mlsecops-model-sensitivity`).

2. **`src/poison_data.py` (Task 2)**:
   - `load_clean_iris()` loads and sanitizes `data/iris.csv`.
   - `poison_dataframe()` uses `np.random.default_rng(seed)` so lower corruption subsets (`5%`) are deterministically nested inside higher ones (`10%`, `50%`). For each selected row, it overwrites all 4 features with uniform random floats in `[0.1, 10.0]` and assigns a random class from `['setosa', 'versicolor', 'virginica']`.
   - `generate_poisoned_datasets()` creates the full 150-row variants, the 80/20 clean-holdout splits, SHA-256 checksums via `compute_file_sha256()`, and writes `poisoning_manifest.json`.

3. **`src/security_validation.py` (Task 5)**:
   - `validate_schema_and_domain()` enforces columns, zero nulls, valid labels, and botanical bounds (`sepal_length [4.0, 8.2]`, `sepal_width [1.8, 4.6]`, `petal_length [0.8, 7.2]`, `petal_width [0.05, 2.8]`).
   - `check_statistical_drift()` implements a dependency-free `two_sample_ks_statistic()` and std-ratio / Z-shift check against clean baseline statistics.
   - `detect_poisoned_samples()` combines domain bounds, Z-score (`|z| > 3.0`), and an `IsolationForest` fit exclusively on clean data.
   - `run_quantity_vs_quality_experiment()` tests `1x`, `2x`, and `5x` oversampled 50%-poisoned training sets against a dataset filtered through our security gates.

4. **`src/mlsecops_pipeline.py` (Tasks 3 & 4)**:
   - `run_mlsecops_pipeline()` evaluates all 4 dataset variants using fixed stratified indices (`train_idx`, `val_idx`) so comparisons aren't distorted by re-shuffling.
   - It logs parameters (`poisoning_level`, `corrupted_samples`, `data_sha256`), metrics (`accuracy`, `precision`, `recall`, `f1_score`, `clean_holdout_*`, `anomaly_flagged_pct`), confusion matrices, and serialized `sklearn` models to MLflow, plus runs `LogisticRegression` vs. `DecisionTreeClassifier` sensitivity and exports charts/CSVs to `outputs/`.
   - `normalize_sqlite_artifact_paths()` converts absolute `file://` URIs in `mlflow.db` to portable relative `mlruns/` paths.

5. **`tests/test_mlsecops_security.py`**: Automated Pytest suite asserting manifest counts (`0, 8, 15, 75`), clean data passing security gates, poisoned variants failing domain/drift gates with `>= 80%` detection recall at 50%, MLflow run presence, and exported reports.

6. **`run_week8_demo.py`**: Unified runner that executes Tasks 1–5 cleanly in sequence, runs Pytest, and optionally starts the MLflow UI."

---

## G. Errors Encountered in the Process and How We Overcame Them (6:15 – 7:05)

> **[SCREEN: Briefly highlight `run_week8_demo.py` flags and `src/mlsecops_pipeline.py` fixed split indices]**

"During implementation and GCP execution, I encountered and resolved four concrete issues:
1. **Virtualenv NumPy/SciPy Incompatibility on VM:** The legacy `.venv` on the VM failed importing `scikit-learn` with `AttributeError: module 'numpy' has no attribute 'long'`. *Resolution:* Verified and switched to the Workbench `/opt/micromamba/bin/python` environment (`Python 3.12.16`, `mlflow 3.18.0`), where all libraries work cleanly.
2. **MLflow 3.18 Host Validation & Proxy `500` Error on GCP Workbench:** Accessing MLflow via the Workbench `/proxy/5000/` URL initially returned `Invalid Host header - possible DNS rebinding attack detected`, and hitting `/proxy/5000/` before Uvicorn's 4 workers finished booting (~20s) returned `500 Internal Server Error`. *Resolution:* Passed `--disable-security-middleware` in `run_week8_demo.py` and waited for `Application startup complete` before opening the proxy URL.
3. **Stratified Re-Shuffling Artifact at 5% Poisoning:** Initially, calling `train_test_split(..., stratify=full_df['species'])` independently on each poisoned CSV reshuffled which borderline clean rows fell into validation, making `5%` briefly jump to `1.0000`. *Resolution:* Derived deterministic `train_idx` and `val_idx` once from the clean baseline so every corruption level is evaluated fairly on the exact same partition.
4. **Expired GitHub PAT & Absolute SQLite Artifact URIs:** Git operations failed with invalid credentials until updating the remote PAT, and MLflow paths were normalized via `normalize_sqlite_artifact_paths()` so `mlflow ui` works across local and GCP environments."

---

## H. Working Demonstration of Your Pipeline in GCP Environment (7:05 – 8:35)

> **[SCREEN: Run `/opt/micromamba/bin/python run_week8_demo.py` in GCP Terminal, then switch to Browser Tab 4 (MLflow UI)]**

```bash
/opt/micromamba/bin/python run_week8_demo.py
```

"Let's run our unified pipeline live here on the GCP `mlops` VM:
- Here is **Task 1** output summarizing the 4 threat vectors.
- **Task 2** confirms all 4 datasets (`0/150`, `8/150`, `15/150`, `75/150` corrupted) and prints clean vs. poisoned rows.
- **Task 3** logs all runs into MLflow experiment `iris-mlsecops-data-poisoning`:
  - `0%` Clean Baseline: `Accuracy = 0.9667, Precision = 0.9697, Recall = 0.9667, F1 = 0.9666`
  - `5%` Poisoned: `Accuracy = 0.9333, Precision = 0.9394, Recall = 0.9394, F1 = 0.9333`
  - `10%` Poisoned: `Accuracy = 0.9000, Precision = 0.9028, Recall = 0.8956, F1 = 0.8977`
  - `50%` Poisoned: `Accuracy = 0.6667, Precision = 0.6774, Recall = 0.6707, F1 = 0.6672`
- **Task 5** confirms security gate detection (**100% recall** at 5% & 10%, **98.67% recall / 92.50% precision** at 50%), the Data Quantity vs. Quality table, and **25/25 Pytest tests passing**.

Now let's switch to the **MLflow Comparison UI** running live on GCP (`.../proxy/5000/`). Selecting all four runs and clicking the **Chart Comparison view**, we can visually analyze **Task 4**:
1. **Where does degradation start?** It starts immediately at **5%** (`0.9667 -> 0.9333`) and breaches our `0.90` CI quality gate at **10%**.
2. **Which metrics are affected first?** **Macro Recall (`0.8956`)** and **Macro F1 (`0.8977`)** fall below `0.90` at 10% before aggregate `Accuracy` (`0.9000`) drops below `0.90`.
3. **Does it still learn meaningful patterns at 50% corruption?** Yes—a 3-class random classifier expects **33.3%**, whereas at 50% corruption our tree still reaches **66.67%** (and **83.33%** on the untouched clean holdout set) because the surviving 50% clean cluster stays tightly grouped in 4D space."

---

## I. Explaining Output Files / Data (8:35 – 9:15)

> **[SCREEN: Open `outputs/mlsecops_degradation_chart.png`, `outputs/mlsecops_feature_distribution_shift.png`, and list `outputs/`]**

"Let's review all generated output artifacts:
- **`outputs/mlsecops_poisoning_comparison.csv` & `outputs/mlsecops_model_sensitivity.csv`**: Tabular metrics across `0%`, `5%`, `10%`, `50%` and `DecisionTree` vs. `LogisticRegression` clean-holdout comparisons.
- **`outputs/mlsecops_degradation_chart.png`**: Visually plots both the monotonic dataset validation drop (`0.9667 -> 0.6667`) and clean-holdout sensitivity where `LogisticRegression` drops sharply (`0.7333`) even at 5% corruption.
- **`outputs/mlsecops_feature_distribution_shift.png`**: Shows clean IRIS distributions vs. the flattened `[0.1, 10.0]` uniform shift introduced at 50% corruption.
- **`outputs/mlsecops_security_audit.json` & `outputs/mlsecops_quantity_vs_quality.csv`**: Full KS drift statistics, flagged anomaly indices, and Quality-vs-Quantity benchmarks.
- **`mlflow.db` & `mlruns/2/`**: Portable SQLite tracking store and run artifacts (confusion matrices, classification reports, security audit JSONs, and models).
- **`22f2001251Assignment8SEPT2026_MLOps.ipynb`**: Fully executed submission notebook with embedded GCP outputs."

---

## J. Learnings from This Assignment (9:15 – 10:00)

> **[SCREEN: Show `outputs/mlsecops_quantity_vs_quality.csv` or Notebook conclusion cell]**

"To wrap up, here are my key learnings from this Week 8 MLSecOps assignment:
1. **Operational MLOps ≠ Security:** Versioning, CI, and GKE deployment alone cannot stop an attacker from poisoning training inputs—MLSecOps quality gates must validate data *before* training begins.
2. **Small Poisoning Ratios Matter:** Even **5%–10%** corruption measurably shifts decision boundaries and breaks Macro Recall/F1 quality gates before overall accuracy collapses, and linear models (`LogisticRegression`) are even more vulnerable to extreme outliers than axis-aligned trees.
3. **50% Corruption Doesn't Always Mean 33% Randomness:** When uniform noise spreads thinly across a 4D box, a tree can still extract partial structure (`66.67%` / `83.33%` clean holdout) from dense clean clusters—which makes subtle poisoning harder to spot without statistical drift and anomaly checks.
4. **Data Quality Beats Data Quantity:** As proven by our experiment, scaling 50%-poisoned data `2x` (`240` rows) or `5x` (`600` rows) keeps clean-holdout accuracy stuck at **83.33%**. Filtering contaminated samples with MLSecOps gates—even down to just **58 clean rows**—restores accuracy to **93.33%**. In production, you must sanitize first and ensure $N \ge N_{\text{min}} / r$ where $r$ is the clean data ratio.

Everything is verified on GCP and pushed to branch `week_8`. Thank you!"
