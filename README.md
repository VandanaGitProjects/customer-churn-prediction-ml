# Customer Churn Prediction (Machine Learning Project)

## 📌 Overview
This project builds a machine learning system to predict customer churn based on historical customer data. The goal is to help businesses identify at‑risk customers and take proactive retention measures.

## 🎯 Problem Statement
Companies often struggle to identify which customers are likely to leave. Losing customers impacts revenue and growth. This project develops classification models to predict churn using customer demographics, service usage, and billing information.

## ⚙️ Project Workflow
1. **Data Exploration & Cleaning**
   - Handled missing values and duplicates.
   - Standardized data types and applied transformations.
2. **Feature Engineering**
   - Created new features (e.g., log transformation of charges).
   - Applied one‑hot encoding for categorical variables.
3. **Model Development**
   - Logistic Regression  
   - Random Forest Classifier  
   - XGBoost Classifier
4. **Model Evaluation**
   - Metrics: Accuracy, Precision, Recall, F1 Score
   - Confusion Matrix & Classification Report
   - Comparison bar chart for model performance

## 🛠️ Tech Stack
- **Languages & Libraries:** Python, Pandas, NumPy, Scikit‑Learn, XGBoost, Matplotlib, Seaborn
- **Tools:** Jupyter Notebook / Google Colab

## 📊 Results
- **Logistic Regression:** Accuracy = 80.56%, F1 Score = 59.23% (best balanced performance)  
- **Random Forest:** Accuracy = 79.28%, F1 Score = 54.38% (strong for non‑churners)  
- **XGBoost:** Accuracy = 78.49%, Recall = 54.28% (best for churn detection)  

## 📂 Repository Structure
