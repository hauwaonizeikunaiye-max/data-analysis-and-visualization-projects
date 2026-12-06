# data-analysis-and-visualization-projects
A collection of two machine learning projects involving climate risk and health prediction, and financial stress prediction
Data Analysis and Visualization Projects Overview

Good day,

This repository contains two machine learning projects focused on applying data analysis, exploratory data analysis, data preprocessing, visualization and predictive modelling to real-world problems.

The projects cover:
1. Climate Risk and Health Prediction
2. Financial Stress Prediction

Both projects follow a structured machine learning workflow, from understanding the data to model evaluation and prediction.

Project 1: Climate Risk and Health Prediction
This is to investigate climate-related factors and develop a classification model for predicting climate sensitivity in the available records.

Workflow
- Problem understanding
- Data inspection and understanding
- Data cleaning
- Exploratory Data Analysis (EDA)
- Feature engineering
- Feature selection and splitting
- Data preprocessing
- Model training
- Model evaluation and selection

Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook


Project 2: Financial Stress Prediction
This is to develop a machine learning classification model that predicts whether a record indicates liquidity stress within the next 30 days.

Dataset Overview
- Training records: 40,000
- Features: 184 columns
- Target variable: "liquidity_stress_next_30d"
- Target distribution: 85% non-stress records and 15% stress records.

Workflow
- Data dictionary inspection
- Data understanding and quality checks
- Exploratory Data Analysis
- Feature selection and splitting
- Data preprocessing
- Model training
- Model evaluation

Models Developed
- Logistic Regression
- Random Forest Classifier

Model Evaluation
Metric| Logistic Regression| Random Forest
Accuracy| 0.8511| 0.6825
Precision| 0.5315| 0.9237
Recall| 0.0633| 0.0908
F1 Score| 0.1132| 0.1654
ROC-AUC| 0.7507| 0.7795
Log Loss| 0.2777| 0.3540

Random Forest achieved the higher ROC-AUC, while Logistic Regression achieved the lower Log Loss.

After threshold adjustment, Random Forest achieved an F1 score of 0.443 at a threshold of 0.2.
Due to time constraints, the analysis was halted at the model evaluation stage

Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook


Repository Structure

- Climate Risk and Health Prediction — Climate dataset and supporting files.
- Financial Stress — Financial dataset and supporting files.
-.gitignore
- Data Analysis and Visualization — Jupyter notebook containing the project analyses and models.
- Notebooks
- README.md — Project documentation.


These projects demonstrate the application of data analysis, visualization and machine learning techniques to investigate patterns and develop predictive models. Thank you

