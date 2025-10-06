# Dataset Overview & Data Collection

This document describes the dataset used for the **student dropout prediction project** and details the **data collection and versioning process**.

---

## Dataset Overview

The dataset contains **demographic, academic, behavioral, and socioeconomic information** for each student to predict **dropout risk**.

> **Note:** Dataset source, size, and final features will be updated once data collection and preprocessing are complete.

### Dataset Source
- **Source:** Kaggle / University Records / Surveys *(specify actual source once finalized)*  
- **Format:** CSV  
- **Size:** `TBD` rows × `TBD` columns  

### Features
The dataset contains a mix of **categorical and numerical features**:

| Feature Type       | Examples / Description                                  |
|-------------------|--------------------------------------------------------|
| Demographic       | Age at enrollment, Gender, Nationality, Family Background |
| Academic          | Grades, Attendance, Curricular Units, Exam Scores     |
| Behavioral        | Participation in activities, Debtor status, Scholarship holder |
| Enrollment        | Program/Course, Semester, Daytime/Evening Attendance  |
| Socioeconomic     | Mother's/Father's Qualification & Occupation, Unemployment Rate, GDP, Inflation Rate |

> **Note:** The exact feature list, types, and descriptions are documented in [`docs/feature_list.md`](docs/feature_list.md) after preprocessing.

### Target Variable
| Variable Name | Description                       | Values                  |
|---------------|-----------------------------------|------------------------|
| dropout_risk  | Whether a student is at risk of dropping out | 0 → No Risk, 1 → At Risk |

### Data Splits
Once collected, the dataset will be split into:  
- **Training set:** ~80% of data  
- **Validation set:** ~10% of data  
- **Test set:** ~10% of data  

> Proper splitting ensures robust model evaluation and avoids data leakage.

### Data Notes
- **Missing values** and **outliers** will be handled during preprocessing.  
- **Categorical variables** will be encoded for machine learning models.  
- **Feature engineering** may be applied to create additional predictive features.  
- All final features, transformations, and versions will be documented in [`docs/feature_list.md`](docs/feature_list.md).

---

## Phase 2: Data Collection & Versioning

This phase focuses on **collecting, storing, and versioning** the dataset. Proper tracking ensures reproducibility and prevents data loss.

### Goal
- Collect relevant student data from reliable sources.  
- Track dataset versions for reproducibility.  
- Ensure all features are correctly logged and stored.

### Data Sources
- **Open datasets:** e.g., UCI Student Performance Dataset, Kaggle datasets  
- **Synthetic data generation:** Optional if real data is insufficient  
- **Internal sources:** University records, surveys *(if available)*  

> All data sources, collection dates, and schemas will be logged in `data/schema.json`.

### Storage
- **Initial storage format:** CSV files  
- **Raw data location:** `data/raw/`  
- **Preprocessing scripts location:** `src/preprocessing/`  
- Store all dataset versions for tracking and reproducibility.

### Data Versioning
- **Tool:** [DVC (Data Version Control)](https://dvc.org/)  
- **Steps:**
  1. Add raw data to DVC:  
     ```bash
     dvc add data/raw/student_data.csv
     ```
  2. Track version in Git:  
     ```bash
     git add data/raw/student_data.csv.dvc .gitignore
     git commit -m "Add raw dataset version 1"
     ```
  3. Update DVC on new dataset versions or after preprocessing:  
     ```bash
     dvc add data/processed/processed_data.csv
     git add data/processed/processed_data.csv.dvc
     git commit -m "Update processed dataset v2"
     ```

### Success Tracking & Tools
| Goal | Tools & Notes |
|------|---------------|
| Track raw dataset | `data/schema.json`, DVC |
| Track processed dataset | `src/preprocessing/`, DVC |
| Document changes | Git commits, GitHub Wiki |
| Monitor feature versions | `feature_list.md`, CSV summaries |

### Notes
- **Schema Logging:** Always update `data/schema.json` with new columns, types, and sources.  
- **Reproducibility:** Each versioned dataset ensures experiments can be rerun with the exact same data.  
- **Preprocessing:** Only version **raw data** initially; processed versions can be separately tracked for experiments.
