# Kubeflow + Ray Tune Training Pipeline

## Overview

This project provides a **single-step Kubeflow Pipeline** for:

- reading data from the dataset folder
- running hyperparameter tuning with **Ray Tune**
- training / validation / testing through `run.py`
- saving metrics, logs, and model artifacts into the results folder

The pipeline is designed for a **Kubernetes / Kubeflow** environment where runtime paths are injected through **environment variables** and model/training settings are stored in a **YAML config file**.

---

## Project Structure

```text
kubeflow_ray_pipeline/
├── Data_Sets/
├── Results/
├── Model/
│   └── model.py
├── Scripts/
│   └── run.py
├── YAML/
│   └── config.yaml
├── env/
│   └── default.env
├── pipeline.py
├── compile_pipeline.py
├── requirements.txt
└── README.md
```

### Folder Purpose

| Folder / File | Purpose |
|---|---|
| `Data_Sets/` | Input datasets |
| `Results/` | Run outputs, logs, metrics, model artifacts |
| `Model/` | Model definition code |
| `Scripts/` | Main execution script |
| `YAML/` | Model/training/search-space config |
| `env/` | Default environment variable template |
| `pipeline.py` | Kubeflow pipeline definition |
| `compile_pipeline.py` | Compiles pipeline YAML |

---

## Configuration Design

### Environment Variables
Used for runtime paths and execution settings.

Supported variables:

- `DATASETS_DIR`
- `RESULTS_DIR`
- `MODEL_DIR`
- `SCRIPTS_DIR`
- `CONFIG_PATH`
- `RUN_NAME`
- `LOG_LEVEL`

Example:

```bash
DATASETS_DIR=/app/Data_Sets
RESULTS_DIR=/app/Results
MODEL_DIR=/app/Model
SCRIPTS_DIR=/app/Scripts
CONFIG_PATH=/app/YAML/config.yaml
RUN_NAME=default_run
LOG_LEVEL=INFO
```

### YAML Config
Used for model and training parameters.

Typical contents include:

- dataset file name
- target column
- split settings
- Ray Tune search space
- model parameters
- logging file names

---

## Execution Flow

The current implementation keeps the full workflow in **one connected pipeline step**.

### Flow

```text
Load dataset
→ Split dataset
→ Run Ray Tune
→ Select best parameters
→ Train final model
→ Validate / Test
→ Save logs, metrics, and artifacts
```

This matches the current requirement to keep the pipeline simple and connected rather than splitting it into multiple Kubeflow components.

---

## Logging and Outputs

Each run writes outputs into:

```text
Results/<run_name>/
```

### Main Artifacts

| File | Description |
|---|---|
| `pipeline_run.log` | Runtime log file |
| `step_results.json` | Step-level execution summary |
| `metrics.json` | Validation and test metrics |
| `resolved_config.yaml` | Runtime + config snapshot |
| `best_model.joblib` | Saved best model |
| `ray_runs/` | Ray Tune outputs |

### Logged Information

The pipeline records:

- runtime input/output paths
- dataset profile
- split sizes
- tuning search space
- best parameters
- saved model path
- validation/test metrics
- final output location

---

## Running Locally

Install dependencies:

```bash
pip install -r requirements.txt
```

Run with defaults:

```bash
python Scripts/run.py --config YAML/config.yaml
```

Run with overrides:

```bash
DATASETS_DIR=/mnt/data/my_datasets \
RESULTS_DIR=/mnt/data/my_results \
MODEL_DIR=/mnt/code/Model \
RUN_NAME=exp_001 \
python Scripts/run.py --config YAML/config.yaml
```

---

## Running in Kubeflow

Compile the pipeline:

```bash
python compile_pipeline.py
```

This generates:

```text
training_pipeline.yaml
```

### Pipeline Parameters

- `config_path`
- `datasets_dir`
- `results_dir`
- `model_dir`
- `scripts_dir`
- `run_name`
- `log_level`

These values are passed into the runtime as environment variables.

---

## Deployment Notes

### Runtime Model
This project assumes execution inside an existing **Kubernetes / Kubeflow** environment.

### Dockerfile
No Dockerfile is included in this version because container/runtime management is handled by the platform.

### `default.env`
`env/default.env` should be treated as a **template** for local testing or Kubernetes configuration reference.

In production, actual values should be injected through:

- pod environment variables
- ConfigMaps
- Secrets

---

## What to Customize

Before using this project in your environment, update:

### Dataset
Replace the sample dataset in `Data_Sets/`.

### Model
Replace `Model/model.py` with your real model implementation.

### YAML Config
Update `YAML/config.yaml` with:

- your file name
- target column
- split settings
- search space
- model parameters
- logging settings

### Script Logic
Adjust `Scripts/run.py` if your actual training workflow or argument naming differs.

---

## Current Scope

This version includes:

- single-step Kubeflow pipeline
- environment-variable-based path configuration
- YAML-based model/training configuration
- Ray Tune hyperparameter tuning
- file-based run logging and metrics output

This version does **not yet** include:

- multiple pipeline components
- CI/CD
- test suite
- model registry integration
- advanced observability / alerting

---

## Troubleshooting

### Dataset not found
Check:
- `DATASETS_DIR`
- dataset file name in `config.yaml`

### Results not written
Check:
- `RESULTS_DIR`
- mounted volume or write permissions

### Model import error
Check:
- `MODEL_DIR`
- `model.py`
- `build_model()` definition

### Wrong config used
Check:
- `CONFIG_PATH`
- `--config`
- `resolved_config.yaml` in the run output

---

## Summary

This project provides a practical template for running a **single-step training pipeline in Kubeflow** with:

- configurable runtime paths
- YAML-based model parameters
- Ray Tune hyperparameter search
- per-run logs, metrics, and artifacts

It is intentionally simple and designed to fit into an existing Kubernetes / Kubeflow workflow.
