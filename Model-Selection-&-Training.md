## Overview
In this phase, we train machine learning models to predict student dropout risk. Multiple models are evaluated, hyperparameters are tuned, and the best-performing model is selected based on validation metrics. All experiments are logged using MLflow for reproducibility. The final model is used to predict dropout risk and flag at-risk students.

## Goals
- Train multiple models on preprocessed student data
- Tune hyperparameters for optimal performance
- Track experiments (hyperparameters, metrics, training time) using MLflow
- Select the best-performing model based on ROC-AUC and F1-score
- Predict dropout risk and flag students based on a configurable threshold

## Models Used

| Model               | Reason for Selection                                           |
|--------------------|----------------------------------------------------------------|
| LightGBM Classifier | Fast training, good performance on structured/tabular data    |
| XGBoost Classifier  | Robust gradient boosting algorithm, handles missing values efficiently |

## Training Workflow

### Step 1: Load Preprocessed Data
- Load preprocessed datasets: `X_train.csv`, `y_train.csv`, `X_val.csv`, `y_val.csv`
- Ensure data is cleaned, missing values handled, and categorical variables encoded
- Validation split ensures unbiased evaluation

### Step 2: Load Hyperparameters from YAML
- `training.yml` contains model type, hyperparameters, metrics, risk thresholds, and logging options
- Allows configurable experiments without modifying code

### Step 3: Define Models & Hyperparameter Search
**LightGBM**
- Initialize `LGBMClassifier` with YAML defaults
- GridSearchCV / Optuna for tuning: `num_leaves`, `learning_rate`, `n_estimators`

**XGBoost**
- Initialize `XGBClassifier` with YAML defaults
- GridSearchCV / Optuna for tuning: `max_depth`, `learning_rate`, `n_estimators`

### Step 4: Initialize MLflow
- Set experiment name from `training.yml`
- Automatic logging of:
  - Model hyperparameters
  - Validation metrics (ROC-AUC, F1-score)
  - Training time
  - Model artifacts (trained model)

### Step 5: Train Models
- Train LightGBM and XGBoost using GridSearchCV
- Evaluate on validation set:
  - ROC-AUC (primary metric)
  - F1-score (secondary metric)
- Log all metrics, hyperparameters, and training duration to MLflow
- Save trained models as artifacts

### Step 6: Compare Models
- Compare LightGBM vs XGBoost using validation ROC-AUC
- Select the best model automatically
- Save the final model to `models/best_model.pkl` for deployment

### Step 7: Risk Prediction & Flagging
- Use `predict_proba` on validation/test data to get dropout probabilities
- Apply risk threshold from `training.yml` (e.g., 0.7)
- Flag students as at-risk if probability ≥ threshold
- Save predictions with probability and risk flag to CSV for reporting

**Example:**

| Student ID | Predicted Probability | Risk Flag | Actual Label |
|------------|---------------------|-----------|--------------|
| 123        | 0.85                | 1         | 0            |
| 456        | 0.40                | 0         | 0            |

## Phase 5 Workflow Diagram

Preprocessed Data
│
▼
Load Config (training.yml)
│
▼
Define Models & Hyperparameter Search
│
▼
Train Models (LightGBM & XGBoost) → GridSearchCV / Optuna
│
▼
Evaluate on Validation → ROC-AUC, F1
│
▼
Log Experiments in MLflow
│
▼
Compare Models → Select Best Model
│
▼
Risk Prediction & Flagging → Save CSV / Reporting

markdown
Copy code

## Tools & Scripts

| Tool / Script                 | Purpose                                                      |
|-------------------------------|--------------------------------------------------------------|
| `src/models/train_model.ipynb` | Trains LightGBM & XGBoost, logs experiments, selects best model, flags at-risk students |
| MLflow                         | Tracks experiments, hyperparameters, metrics, and trained models |
| Joblib / Pickle                | Save the best model for deployment                           |
| `training.yml`                 | Configuration for hyperparameters, metrics, and thresholds  |

## Notes
- Hyperparameters, metrics, and risk thresholds are config-driven via `training.yml`
- Validation metrics are used to avoid overfitting
- MLflow ensures reproducibility and experiment tracking
- Final model predictions include risk flags for actionable insights