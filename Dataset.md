## Dataset Overview
This project uses student data to predict dropout risk. The dataset contains **demographic, academic, and behavioral information** for each student.  

> **Note:** Replace the placeholders below with the actual dataset source and details once collected.

---

## Dataset Source
- Source: `To be collected / Specify source here (e.g., Kaggle, university records, surveys)`  
- Format: CSV  
- Size: `TBD` rows × `TBD` columns  

---

## Features
The dataset may include the following types of features:

| Feature Type       | Examples / Description                                  |
|-------------------|--------------------------------------------------------|
| Demographic       | Age, Gender, Socioeconomic Status, Family Background  |
| Academic          | Grades, Attendance, Exam Scores                        |
| Behavioral        | Participation in activities, Engagement metrics       |
| Enrollment        | Semester, Program, Credits Completed                  |

> **Note:** The exact feature list will be documented in `docs/feature_list.md` after data preprocessing.

---

## Target Variable
| Variable Name | Description                       | Values        |
|---------------|-----------------------------------|---------------|
| dropout_risk  | Whether a student is at risk      | 0 → No Risk, 1 → At Risk |

---

## Data Splits
Once collected, the data will be split into:  
- **Training set:** ~80%  
- **Validation set:** ~10%  
- **Test set:** ~10%  

> Splitting ensures proper evaluation and avoids data leakage.

---

## Notes
- Missing values, outliers, and categorical variables will be handled during **data preprocessing**.  
- Feature engineering will be applied to create numerical representations suitable for machine learning.  
- Final features and transformations will be recorded in `docs/feature_list.md`.
