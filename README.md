# MLflow Playground

This project is a sandbox for building a model registry with mlflow based on a house pricing prediction project.

### The objective includes:
- Performing basic hyperparameter tuning and training model with mlflow
- Logging metrics and hyperparameters into mlflow UI
- Selecting the best model and register it in the mlflow model registry

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## MLflow Tracking UI

This project setups your mlflow tracking locally in the jupyter script. 

To launch the MLflow UI locally:

```bash
mlflow ui
```

## Remarks
As this is a sample project to build and fine-tune a Random Forest Regressor using MLFlow to track the different models. We are not setting up the experiment names or performing any extensive EDA for this project. 

You may wish to use the project to understand how MLFlow can work for you for model tracking purposes.