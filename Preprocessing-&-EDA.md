# Phase 3: Preprocessing & EDA

This phase focuses on **data cleaning, preprocessing, and exploratory data analysis (EDA)** to prepare the dataset for machine learning.

---

## Goals
- Handle **missing values** and **outliers**  
- Encode **categorical variables** for model compatibility  
- Perform **EDA** to understand feature distributions, correlations, and relationships  
- Prepare **cleaned datasets** for training, validation, and testing  

---

## Preprocessing Steps

1. **Load Data**
   - Read raw dataset from `data/raw/student_data.csv`  

2. **Handle Missing Values**
   - Identify missing values in each column  
   - Impute numerical features using **mean/median**  
   - Impute categorical features using **mode** or create a **special category** for missing values  

3. **Detect and Handle Outliers**
   - Use **boxplots** to visualize outliers  
   - Consider **capping**, **removing**, or **transforming** extreme values  

4. **Categorical Encoding**
   - Convert categorical features to numerical form:  
     - **Label Encoding** for ordinal features  
     - **One-Hot Encoding** for nominal features  

5. **Feature Engineering**
   - Derive new features if needed (e.g., total credits, GPA ratios)  
   - Normalize or scale features if required  

6. **Data Splitting**
   - Split dataset into **training (~80%)**, **validation (~10%)**, and **test (~10%)** sets  
   - Ensure splits are **stratified** based on the target variable to maintain class balance  

---

## Exploratory Data Analysis (EDA)

1. **Summary Statistics**
   - Compute **mean, median, min, max, std** for numerical features  
   - Check **value counts** for categorical features  

2. **Visualizations**

   **Numerical Features**
   - Histograms to observe distributions  
   - Boxplots to detect outliers  
   - Pairplots or scatterplots for relationships between numerical features  

   **Categorical Features**
   - Countplots for each category  
   - Bar plots for categorical vs target variable  

3. **Correlation Analysis**
   - Compute **correlation matrix** for numerical features  
   - Plot **heatmap** to visualize correlations  
   - Identify multicollinearity and feature relationships  

4. **Target Variable Analysis**
   - Distribution of `dropout_risk`  
   - Compare target variable across key categorical features  

---

## Tools & Scripts
- **Scripts Location:** `src/preprocessing/`  
- **Main Scripts:**  
  - `preprocess_data.py` → Data cleaning, encoding, scaling  
  - `eda_student_data.ipynb` → EDA visualizations and correlation analysis  
- **Output Data:**  
  - Cleaned datasets saved in `data/processed/`  

---

## Notes
- All preprocessing transformations and feature engineering steps should be **documented** for reproducibility.  
- Preprocessed data and EDA outputs should be **versioned with DVC**.  
- Maintain **consistent naming conventions** for processed files (`train.csv`, `val.csv`, `test.csv`).
