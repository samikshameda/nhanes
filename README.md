# NHANES Outcome Modeling (BMI & Blood Pressure Prediction)

## Overview

This project builds an end-to-end ML workflow using NHANES (National Health and Nutrition Examination Survey) data. The goal is to analyze demographic, examination, and survey data to predict key health-related outcomes.
---
## Dataset 

Data used in this project is publicly available through the National Health and Nutrition Examination Survey (NHANES), conducted by the Centers for Disease Control and Prevention (CDC).

NHANES Portal:
https://wwwn.cdc.gov/nchs/nhanes/

---
## Objectives

### Task 1 — BMI Prediction (Regression)
- Target Variable: `BMXBMI`
- Goal: Predict Body Mass Index using demographic and health examination variables

### Task 2 — Blood Pressure Indicator Prediction (Classification)
- Target Variable: `BPQ020`
- Goal: Predict blood pressure-related health indicators using structured survey data

---

## Methods

### Data Processing
- Automated ingestion of multiple XPT data files
- Feature filtering based on missing-value thresholds
- Missing value imputation
- Feature scaling and normalization
- Train-test splitting and cross-validation

---

### Models Implemented
- Linear Regression
- Random Forest
- XGBoost
- Generalized Additive Models (GAM)



## Key Skills Demonstrated
- Multi-source data ingestion
- Feature engineering for health datasets
- Regression and classification modeling
- Model evaluation and comparison
- Reproducible machine learning pipeline design


