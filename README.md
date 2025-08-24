# PD Prediction using Logistic Regression

This project demonstrates the development and deployment of a machine learning model for predicting Probability of Default (PD) using Logistic Regression. The model is built and applied within the financial credit risk domain using structured borrower and loan data.

## Overview

The goal of the project is to estimate the likelihood of borrower default (binary outcome: default vs non-default) based on borrower and loan characteristics. The process—from preprocessing and Weight of Evidence (WoE) transformation to model training, evaluation, and deployment—is implemented within a single Jupyter Notebook.

## Key Steps in the Notebook

### 1. Data Preprocessing and Model Training

- **Target variable mapping** to convert credit scores into a binary default indicator  
- **Handling missing values** using consistent imputation (mode for categorical, mean for numerical)  
- **Weight of Evidence (WoE) transformation** to encode features in a way that improves interpretability and aligns with risk patterns  
- **Correlation and multicollinearity checks** to retain stable, predictive variables  
- **Training a Logistic Regression model** to predict default probabilities (PD)  
- **Evaluating model performance** using ROC AUC, Gini coefficient, Precision, Recall, and the Confusion Matrix  
- **Visualization** with ROC and Precision–Recall curves to assess discriminative power  

### 2. Univariate Gini and Refined Model

- **Univariate analysis of Gini** to measure the stand-alone predictive power of individual variables  
- **Refined model** built with the most stable and predictive features identified in the univariate analysis  

### 3. Prediction and Deployment

- **Deployment.1 — WoE-ready data:** Scoring new datasets that already contain WoE features by aligning columns with training schema and predicting PD directly  
- **Deployment.2 — Raw data (no target):** Handling missing values, binning variables with training cut-points, applying WoE mappings, and then scoring with the trained model  
- **Exporting the predictions** to an Excel file for further business use  

## Project Files

- `Logistic_Regression_PD_Prediction.ipynb`: Jupyter Notebook containing the full pipeline (data loading, preprocessing, training, evaluation, and deployment)  
- Example input data files (optional, if shareable)  

## Author

**Tahir Suleymanov**  
Data Scientist  
[LinkedIn](https://www.linkedin.com/in/tahirsuleymanov/)