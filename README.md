# Multi-Binary Employee Classification

This notebook builds and compares several classification models on a large, synthetic employee dataset to predict multiple binary outcomes from HR and performance-related features.

## Dataset

The dataset contains **100,000 employee records** with demographic, employment, and performance features. [file:18]  
Example columns include:

- Employee_ID, Department, Gender, Age, Job_Title, Hire_Date  
- Years_At_Company, Education_Level, Performance_Score, Monthly_Salary  
- Work_Hours_Per_Week, Projects_Handled, Overtime_Hours, Sick_Days  
- Remote_Work_Frequency, Team_Size, Training_Hours, Promotions  
- Employee_Satisfaction_Score, Resigned (binary target)  

The notebook also constructs multiple binary targets/questions to evaluate different classification strategies. [file:18]

## Goal

The main goal is to perform **multi-binary classification** on employee-related questions (e.g., promotion, resignation, satisfaction thresholds) using different machine learning algorithms, and then compare their performance. [file:18]

## Models Used

The notebook imports and trains several classical classifiers:

- Logistic Regression  
- Decision Tree Classifier  
- Random Forest Classifier  
- Support Vector Classifier (SVC, with `class_weight='balanced'`)  
- Gaussian Naive Bayes  
- K-Nearest Neighbors (KNN)  

Model performance is evaluated using accuracy and detailed classification metrics. [file:18]

## Key Features of the Notebook

- Data loading, cleaning, and basic exploration (head, describe, distributions).  
- Encoding of categorical variables and feature scaling where needed.  
- Train–test split for robust evaluation.  
- Training multiple classifiers on the same feature set.  
- Building a **comparison table** that reports:
  - Model name  
  - Overall accuracy (ACC)  
  - Example “question” feature vector  
  - Actual vs predicted labels for several target questions  

In the final table, models such as Decision Tree, Random Forest, SVM, Naive Bayes, KNN, and a custom multi-binary approach are compared side by side on accuracy and predictions. [file:18]

## Requirements

Core Python libraries used:

- pandas  
- numpy  
- seaborn  
- matplotlib  
- scikit-learn  
- jupyter  

Install them (for example via `requirements.txt`) and run the notebook in Jupyter or any compatible environment.

## Usage

1. Place the employee dataset file in the same directory as the notebook and confirm the path in the data loading cell.  
2. Run the notebook cells in order:
   - Data loading and preprocessing  
   - Model training for each classifier  
   - Generation and display of the comparison table  

This notebook can be adapted to other HR analytics problems where you need to evaluate multiple classification models on several binary targets at once.
