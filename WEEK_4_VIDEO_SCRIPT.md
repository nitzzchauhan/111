# Screencast Video Recording Script (IITM BS MLOps Rubric A–J)
## Week 5: Integrating MLflow into the IRIS Pipeline

**Student Name:** Nitin Chauhan  
**Roll Number:** `22f2001251`  
**Email:** `22f2001251@ds.study.iitm.ac.in`  
**Course:** Machine Learning Operations (MLOps) — IIT Madras BS Degree  
**Assignment:** Week 5 — Integrating MLflow into the IRIS Pipeline  
**Repository:** `https://github.com/IITM-22f2001251/22f2001251_MLOPS_WEEKLY_ASSIGNMENT`  
**Active Branch:** `week_5`  
**Pull Request:** `https://github.com/IITM-22f2001251/22f2001251_MLOPS_WEEKLY_ASSIGNMENT/pull/5`  
**Target Duration:** 3 to 5 minutes  
**Target Submission File Name:** `22f2001251Assignment5SEPT2026_MLOps.mp4`

---

## Rubric Breakdown Checklist (A through J)

- [x] **A. Explaining the Problem Statement**
- [x] **B. Explaining your approach to reach the objective**
- [x] **C. Explaining and demonstrating the configuration of cloud compute setup**
- [x] **D. Explaining Input files/data**
- [x] **E. Explaining and demonstrating sequence of actions performed**
- [x] **F. Exhaustive explanation of scripts/code and its objective**
- [x] **G. Errors encountered in the process and how they were overcome**
- [x] **H. Working demonstration of your pipeline in GCP / GitHub Actions Environment**
- [x] **I. Explaining output files/data**
- [x] **J. Learnings from this Assignment**

---

## Detailed Word-by-Word Script with Visual Cues

### [0:00 - 0:30] A. Explaining the Problem Statement
* **🖥️ Screen Action:** Display the GitHub repository homepage and README.md header showing student details: Nitin Chauhan (`22f2001251`).
* **🎙️ Spoken Dialogue:**
> "Hello everyone, my name is Nitin Chauhan, Roll Number 22f2001251, enrolled in the IIT Madras BS Degree in Data Science and Applications. This is my video screencast for the Week 5 MLOps graded assignment: Integrating MLflow into the IRIS Pipeline.  
>  
> In our previous assignments, we versioned our data and models using DVC and established automated CI quality gates. However, when we tune hyperparameters or experiment with different algorithms, DVC cannot track metric comparisons or maintain a governed lifecycle for model deployment. MLflow fills this gap by introducing experiment tracking to record hyperparameters, evaluation metrics, and diagnostic artifacts for every run, alongside a central Model Registry to version and promote champion models for downstream evaluation."

---

### [0:30 - 0:55] B. Explaining Your Approach to Reach the Objective
* **🖥️ Screen Action:** Display the Mermaid architecture diagram in `README.md`.
* **🎙️ Spoken Dialogue:**
> "My approach structures the workflow into three decoupled tiers:  
> 1. **DVC for Versioned Data Only:** We decouple models completely from DVC by removing `models/model.joblib.dvc` and retaining DVC exclusively for `data/iris.csv`.  
> 2. **MLflow Experiment Tracking:** In `src/train.py`, we execute a multi-run grid sweep varying four hyperparameters—`max_depth`, `criterion`, `min_samples_split`, and `min_samples_leaf`—logging metrics, confusion matrix plots, and classification reports.  
> 3. **MLflow Central Model Registry:** Every candidate model is registered under `iris-classifier`, and the top-performing configuration is automatically tagged as the Champion. Downstream evaluation in `src/inference.py` loads the model directly from the registry using `models:/iris-classifier@champion`."

---

### [0:55 - 1:20] C. Configuration of Cloud Compute Setup
* **🖥️ Screen Action:** Show Google Cloud Console Vertex AI Workbench instance details (`instance-20261011-192557`).
* **🎙️ Spoken Dialogue:**
> "Our cloud infrastructure and development environment are configured on Google Cloud Platform:  
> - **Compute Environment:** Vertex AI User-Managed Workbench instance `instance-20261011-192557` in zone `us-central1-a` under GCP project `project-97a8c7d5-b469-40bc-80c`.  
> - **Machine Configuration:** `e2-standard-4` machine with 4 vCPUs and 16 GB of memory.  
> - **Cloud Storage:** Bucket `gs://mlops-assignment-iitm` hosting our DVC remote data store.  
> - **MLflow Store:** SQLite backend store at `sqlite:///mlflow.db` with localized artifact directories under `./mlruns`."

---

### [1:20 - 1:45] D. Explaining Input Files & Data
* **🖥️ Screen Action:** Open terminal, run `dvc status`, and show `data/iris.csv.dvc`.
* **🎙️ Spoken Dialogue:**
> "For inputs, we have strictly decoupled data from models:  
> - **Dataset (`data/iris.csv`):** 150 biological Iris flower samples with four numerical features and the species label. It is tracked by `data/iris.csv.dvc` with MD5 hash `843050135e5a83df3b24e72160180706`.  
> - **Model Decoupling (Task 4):** As you can see from `git status` and `dvc status`, `models/model.joblib.dvc` has been permanently deleted. DVC does not manage any model artifacts anymore; models are managed strictly through the MLflow Model Registry."

---

### [1:45 - 2:15] E. Explaining Sequence of Actions Performed
* **🖥️ Screen Action:** Show git log showing commits on `week_5`.
* **🎙️ Spoken Dialogue:**
> "The sequence of engineering steps performed was:  
> 1. Created branch `week_5` from `main`.  
> 2. Implemented hyperparameter tuning in `src/train.py`, evaluating 4 configurations.  
> 3. Instrumented logging of parameters, validation metrics, confusion matrix figures, and cloudpickle models to MLflow.  
> 4. Promoted the champion model version in the MLflow Model Registry.  
> 5. Updated `src/inference.py` and `generate_cml_report.py` to dynamically fetch the champion model from MLflow.  
> 6. Executed 17 Pytest quality gates and submitted Pull Request #5 into `main`."

---

### [2:15 - 2:45] F. Exhaustive Explanation of Scripts & Code
* **🖥️ Screen Action:** Highlight code in `src/train.py` and `src/inference.py`.
* **🎙️ Spoken Dialogue:**
> "Reviewing our key scripts:  
> - **`src/train.py`:** Contains `run_hyperparameter_tuning()` which runs stratified 80/20 train/validation splits, fits Decision Tree models, logs metrics, artifacts, and calls `mlflow.sklearn.log_model(..., registered_model_name='iris-classifier')`. It also sets the `stage=Champion` and alias `champion`.  
> - **`src/inference.py`:** Implements `load_model_from_registry()`, querying the MLflow tracking client to resolve the champion version and evaluate predictions.  
> - **`tests/test_model_evaluation.py`:** Contains 9 quality gate unit tests verifying model provenance, sklearn contracts, output dimension matching, and asserting that accuracy, precision, recall, and F1 exceed the 90% benchmark."

---

### [2:45 - 3:15] G. Errors Encountered & How Overcome
* **🖥️ Screen Action:** Show code in `src/inference.py` and `src/train.py` addressing cross-platform paths and lock handling.
* **🎙️ Spoken Dialogue:**
> "During implementation, we encountered and solved several key engineering challenges:  
> 1. **Cross-Platform MLflow SQLite Path Resolution:** On Windows, MLflow recorded absolute Windows paths in `mlflow.db`. In Linux CI, this failed. We sanitized `artifact_location` and `storage_location` into portable relative paths (`mlruns/1/...`) with fallback resolution in `src/inference.py`.  
> 2. **SQLite Concurrent Locks in Workbench:** Running consecutive tuning sweeps occasionally left stale `-journal` or read-only file locks. We implemented `ensure_sqlite_writable()` in `src/train.py` to auto-clean journal locks and ensure read-write permissions before transactions.  
> 3. **Model Version Integer Formatting:** In MLflow 3.x, `model_version.version` is returned as an integer, causing string format errors in tabular displays. We resolved this by coercing versions to explicit string representations."

---

### [3:15 - 4:10] H. Working Demonstration of Pipeline (CORE DEMO)
* **🖥️ Screen Action:**
  1. Terminal: Run `python run_pipeline.py` (show 4 runs, champion selection, and evaluation).
  2. Terminal: Run `pytest tests/ -v --tb=short` (show 17 passed).
  3. Browser: Open MLflow UI (`http://localhost:5000`), show Experiment Comparison table and Model Registry Champion.
  4. Browser: Open GitHub Pull Request #5 showing passing CI and CML comment.
* **🎙️ Spoken Dialogue:**
> "Now let's demonstrate the live pipeline:  
> First, in the terminal, we run `python run_pipeline.py`:  
> You can see MLflow running all 4 hyperparameter experiments, logging parameters and metrics, selecting `exp_depth3_gini_baseline` as Champion with 96.67% validation accuracy, and dynamically loading it from the registry for batch evaluation at 98.00% accuracy!  
>  
> Next, we run `pytest tests/ -v`: All 17 automated tests pass in under 2 seconds!  
>  
> Now in the MLflow UI at `localhost:5000`:  
> Under Experiments, we see all 4 tuning runs. Clicking 'Compare' brings up the side-by-side metric table and parameter visualization. Under 'Models', `iris-classifier` has version 26 tagged as Champion with alias 'champion'.  
>  
> Finally, on GitHub, here is Pull Request #5: All CI checks have passed green, and CML has automatically commented the complete diagnostic report with our 98% accuracy and confusion matrix."

---

### [4:10 - 4:35] I. Explaining Output Files & Data
* **🖥️ Screen Action:** Show `outputs/eval_metrics.json`, `cml_report.md`, and the submission notebook `22f2001251Assignment5SEPT2026_MLOps.ipynb`.
* **🎙️ Spoken Dialogue:**
> "The pipeline produces the following verified artifacts:  
> 1. **`mlflow.db` & `mlruns/`:** Persistent experiment tracking store and serialized model artifacts.  
> 2. **`outputs/eval_metrics.json`:** Comprehensive JSON metrics summary for batch evaluation.  
> 3. **`cml_report.md`:** Formatted markdown report posted directly to PR #5.  
> 4. **`22f2001251Assignment5SEPT2026_MLOps.ipynb`:** Fully executed submission notebook containing all cell outputs and markdown analysis."

---

### [4:35 - 5:00] J. Learnings from this Assignment
* **🖥️ Screen Action:** Return to GitHub repository main page.
* **🎙️ Spoken Dialogue:**
> "In conclusion, this assignment demonstrated:  
> 1. Why experiment tracking with MLflow is indispensable when tuning hyperparameters across multiple runs.  
> 2. How separating data versioning in DVC from model lifecycle management in MLflow creates a cleaner, decoupled architecture.  
> 3. How central model registries allow downstream evaluation and CI pipelines to dynamically resolve the best model without hardcoded paths.  
>  
> Thank you!"

---

## Submission Summary Checklist
- **Student ID:** `22f2001251`
- **Video File Name:** `22f2001251Assignment5SEPT2026_MLOps.mp4`
- **Notebook File Name:** `22f2001251Assignment5SEPT2026_MLOps.ipynb`
- **Branch:** `week_5`
- **Pull Request:** PR #5 (merged into `main` or active for review)
- **Collaborator:** `IITMBSMLOps` (`da5014_1@study.iitm.ac.in`)
