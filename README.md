# 🐞 Software Defect Prediction using Machine Learning

## 📌 Overview
This project predicts whether a software module is likely to contain defects using **classical machine learning models**.  
It is part of the **M.Tech (AIML) Machine Learning Assignment** at BITS Pilani.

We use the `defect_dataset-ant-1.3.csv` dataset containing software metrics, preprocess it, build models, and evaluate their performance.

---

## 📂 Dataset
- **Source**: Provided as part of assignment (`defect_dataset-ant-1.3.csv`)
- **Target**: `bug` — Binary classification (1: Defective, 0: Non-defective)

---

## 🔍 Steps Performed

### 1. Data Exploration & Visualization
- Sanity check with first few rows
- Distribution plots, histograms
- Correlation matrix and heatmap
- Discussion on correlation impact on feature selection

### 2. Data Preprocessing
- Handled missing values
- Removed outliers
- Handled skewness in numerical features
- Feature scaling: **Standardization** & **Normalization**
- Feature importance analysis

### 3. Model Building
Implemented and tuned:
- Logistic Regression
- Decision Tree
- K-Nearest Neighbour (KNN)
- Ensemble Method (Random Forest)

### 4. Model Evaluation
Metrics:
- Precision
- Recall
- F1-Score
- AUC-ROC

Comparison chart plotted for all models.

---

## 📊 Results
- **Best Model**: Random Forest (highest balanced Precision, Recall, and AUC-ROC)
- Demonstrated how classical ML models can effectively predict software defects with interpretable results.

---

## ⚙️ Tech Stack
- **Language**: Python 3
- **Libraries**:
  - pandas, numpy
  - matplotlib, seaborn
  - scikit-learn

---
