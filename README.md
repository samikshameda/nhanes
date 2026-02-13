# NHANES Outcome Modeling (BMI & Blood Pressure Prediction)

## Overview

This project builds an end-to-end ML workflow using NHANES (National Health and Nutrition Examination Survey) data. The goal is to analyze demographic, examination, and survey datasets to predict key health-related outcomes using structured public health data.
---

## Dataset

Data used in this project is publicly available through the National Health and Nutrition Examination Survey (NHANES), conducted by the Centers for Disease Control and Prevention (CDC).

NHANES Portal:  
https://wwwn.cdc.gov/nchs/nhanes/

NHANES provides nationally representative health and nutrition data combining interviews, physical examinations, and laboratory results.

---

## Objectives

### Task 1 — BMI Prediction (Regression)
- Target Variable: `BMXBMI`
- Goal: Predict Body Mass Index using demographic and health examination features.

### Task 2 — Blood Pressure Indicator Prediction (Classification)
- Target Variable: `BPQ020`
- Goal: Predict blood pressure-related health indicators using structured survey and examination variables.

---

## Data Processing 

The project implements a reproducible workflow designed to handle multi-file NHANES datasets.

### Data Ingestion
- Automated loading of multiple `.XPT` SAS transport files
- Integration of demographic, questionnaire, and examination datasets

### Feature Engineering
- Selection of clinically relevant predictors
- Handling categorical variables using encoding methods
- Feature standardization using scaling techniques
- Filtering features based on missing value thresholds

### Data Preparation
- Missing value imputation
- Train-test split (80/20 ratio)
- Cross-validation for model evaluation

---

## Models Implemented

Several models were explored to evaluate predictive performance across different learning approaches:

- Linear Regression
- Random Forest Regressor
- Support Vector Machine (SVM)
- XGBoost
- Generalized Additive Models (GAM)
- Neural Network (Multi-layer architecture)

---

## Model Performance & Results

### Classical Models
- Linear Regression demonstrated limited ability to capture nonlinear relationships.
- Random Forest improved predictive performance by capturing feature interactions.
- Support Vector Machine achieved strong performance with improved variance explanation.

### Neural Network Model
A deep neural network architecture was developed to model nonlinear relationships across NHANES features.

Neural Network Structure:
- Input layer aligned with engineered feature set
- Multiple hidden dense layers using sigmoid and ReLU activation functions
- Adam optimizer with Mean Squared Error loss function
- Batch training with validation monitoring

### Final Model Performance
- Neural Network achieved an **R² score of 0.882**
- The model explains approximately **88.2% of variance** in the target outcome
- Performance exceeded the benchmark threshold for strong predictive models

