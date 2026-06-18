Accident Severity Level Prediction
Project Overview

Accident Severity Level Prediction is an end-to-end Data Science and Machine Learning project designed to analyze road accident data, identify the factors that contribute to accident severity, and build predictive models capable of classifying accident severity levels.

The project combines data cleaning, exploratory data analysis (EDA), machine learning modeling, and interactive business intelligence reporting using Power BI to transform raw accident records into actionable insights for decision-makers and transportation safety stakeholders.

Road accident severity prediction is an important application of machine learning in transportation analytics, helping organizations understand risk factors and support data-driven safety improvements. Research has shown that machine learning techniques can effectively model accident severity using environmental, driver, vehicle, and road-related factors.

Objectives
Clean and preprocess accident datasets.
Handle missing values and inconsistent records.
Perform exploratory data analysis to discover key patterns.
Identify factors influencing accident severity.
Build and evaluate machine learning classification models.
Compare model performance using appropriate evaluation metrics.
Create an interactive Power BI dashboard for business analysis and visualization.
Generate insights that can support road safety improvements.
Dataset

The dataset contains accident-related information such as:

Driver characteristics
Vehicle information
Road conditions
Environmental factors
Collision details
Casualty information
Accident severity levels

The target variable is Accident Severity, which classifies accidents into different severity categories.

Project Workflow
1. Data Cleaning & Preprocessing

The dataset underwent extensive preprocessing, including:

Handling missing values
Removing duplicates
Data type corrections
Feature selection
Encoding categorical variables
Data quality validation

Data Cleaning Notebook:

Kaggle – Accident Dataset Cleaning Project

2. Exploratory Data Analysis (EDA)

Key analyses performed:

Accident severity distribution
Driver demographics analysis
Weather condition impact
Road surface and lighting condition analysis
Vehicle type analysis
Casualty and collision investigation
Correlation and feature importance exploration
3. Machine Learning Modeling

Several classification techniques were explored to predict accident severity levels.

Typical workflow included:

Train/Test split
Feature engineering
Model training
Hyperparameter optimization
Performance evaluation

Evaluation metrics:

Accuracy
Precision
Recall
F1-Score
Confusion Matrix

Machine Learning Notebook:

Kaggle – Accident Severity Level Prediction Model

Power BI Dashboard

To support business users and non-technical stakeholders, the cleaned dataset was integrated into Power BI for interactive reporting and visualization.

Dashboard Features
Accident severity overview
Severity trends and distributions
Driver demographic analysis
Road and weather condition impact
Casualty analysis
Interactive filtering and drill-down capabilities
KPI monitoring for accident risk factors

The dashboard transforms machine learning and analytical findings into an accessible decision-support tool.

Technologies Used
Data Processing
Python
Pandas
NumPy
Data Visualization
Matplotlib
Seaborn
Power BI
Machine Learning
Scikit-Learn
Classification Algorithms
Feature Engineering Techniques
Development Environment
Jupyter Notebook
Kaggle Notebooks
Git & GitHub
Project Structure
Accidents-Severity-Level-Prediction/
│
├── data/
├── notebooks/
│   ├── cleaning-accident-dataset.ipynb
│   └── accidents-severity-level-prediction.ipynb
│
├── powerbi/
│   └── Accident_Severity_Dashboard.pbix
│
├── images/
├── README.md
└── requirements.txt
Key Outcomes
Built a complete accident severity prediction pipeline.
Identified major factors contributing to accident severity.

Project Links
https://www.kaggle.com/code/marwaashraf5814/cleaning-accident-dataset
https://www.kaggle.com/code/marwaashraf5814/accidents-severity-level-prediction
