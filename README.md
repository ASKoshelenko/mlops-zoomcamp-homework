# MLOps Zoomcamp 2025 — homework

My solutions to the homework of the DataTalksClub MLOps Zoomcamp (cohort 2025), one executed notebook per module.

| Module | Topic | Notebook | Answers |
|---|---|---|---|
| 1 | Introduction | `01-intro/homework.ipynb` | 19 · 42.59 · 98% · 515 · 7.64 · 7.81 |
| 2 | Experiment tracking (MLflow) | `02-experiment-tracking/homework.ipynb` | MLflow · 4 · 2 · default-artifact-root · 5.335 · 5.567 |
| 3 | Orchestration (Prefect) | `03-orchestration/homework.ipynb` | Prefect · 3,403,766 · 3,316,216 · 24.77 · model size |
| 4 | Batch deployment | `04-deployment/homework.ipynb` | 6.24 · 66M · nbconvert · sklearn hash · 14.29 · 0.19 |
| 5 | Monitoring (Evidently) | `05-monitoring/homework.ipynb` | 57457 · ColumnQuantileMetric · 14.2 · dashboards |
| 6 | Best practices | `06-best-practices/homework.ipynb` | main guard · `tests/__init__.py` · 2 · --endpoint-url · 3620 · 36.28 |

## How to run
The notebooks were executed in Docker (`python:3.11-slim`) with the versions pinned in `Dockerfile.mlflow` and `Dockerfile.prefect`:

```bash
docker build -t hw-mlflow -f Dockerfile.mlflow .
docker run --rm -v "$PWD/02-experiment-tracking:/work" hw-mlflow \
  jupyter nbconvert --to notebook --execute --inplace homework.ipynb
```

Data is read straight from the NYC TLC trip-record files (`d37ci6vzurychx.cloudfront.net/trip-data/`). `model.bin` in modules 4 and 6 is the model shipped with the course.

## Screenshots
One screenshot per executed notebook is in `screenshots/` (warnings hidden, outputs as run).
