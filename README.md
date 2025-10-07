# AIML-PROJECT

Mental Health in the Tech Workplace: A Predictive Analysis

Project Overview
This project analyzes data from a survey on mental health in the tech industry. The primary goal is to preprocess the survey data and build machine learning models to predict whether an employee will seek treatment for a mental health condition. The analysis involves extensive data cleaning, exploratory data analysis (EDA), feature engineering, and the implementation and evaluation of several classification models.

Dataset
The analysis is based on the survey.csv dataset, which contains responses from individuals working in the tech industry regarding their attitudes toward mental health and the frequency of mental health issues in their workplaces.

Methodology
The project follows a standard machine learning workflow:

1. Data Loading and Initial Exploration
The survey.csv dataset is loaded into a pandas DataFrame.

Initial shape, data types, and descriptive statistics are examined to get a first look at the data.

2. Data Cleaning and Preprocessing
Handling Missing Values: Columns with a high percentage of missing data (comments, state) were dropped. Other columns with fewer missing values (work_interfere, self_employed) were handled through imputation.

Data Correction:

The Age column contained invalid entries (e.g., negative values, extremely large numbers). These were corrected by replacing them with the median age.

The Gender column had numerous non-standard entries. These were consolidated into three main categories: 'male', 'female', and 'trans'.

Feature Engineering: A new categorical feature, age_range, was created by binning the cleaned Age data.

Dropping Irrelevant Features: The Timestamp and Country columns were removed as they were not considered relevant for the prediction task.

Encoding: All categorical features were converted into numerical format using LabelEncoder to make them suitable for machine learning models.

Feature Scaling: The Age feature was scaled to a range between 0 and 1 using MinMaxScaler.

3. Exploratory Data Analysis (EDA)
A correlation heatmap was generated to visualize the relationships between different features.

Distribution plots for Age were created to understand its distribution and how it differs for individuals who have and have not sought treatment.

Bar plots were used to analyze the probability of seeking treatment based on family_history and age_range, segmented by Gender.

4. Feature Importance
An ExtraTreesClassifier was used to compute and plot the importance of each feature in predicting the target variable (treatment). The most significant features identified were work_interfere and family_history.

5. Model Building & Evaluation
The data was split into training (70%) and testing (30%) sets. Two classification models were built and evaluated:

Logistic Regression: A baseline model to predict the likelihood of seeking treatment.

Decision Tree Classifier: A tree-based model. Hyperparameters were tuned using RandomizedSearchCV to find the optimal configuration.

A custom evaluation function was created to assess model performance using the following metrics:

Accuracy & Classification Error

Confusion Matrix

AUC-ROC Score & Curve

Precision & False Positive Rate

Cross-Validated AUC

Results Summary
Logistic Regression: Achieved an accuracy of approximately 79.6%.

Decision Tree Classifier: After hyperparameter tuning, this model achieved a slightly better accuracy of approximately 80.7%.

The analysis indicates that factors like how much mental health interferes with work and family history are strong predictors of whether an individual will seek treatment.

How to Run This Project
Prerequisites: Ensure you have Python 3 and the following libraries installed:

numpy

pandas

matplotlib

seaborn

scikit-learn

You can install them using pip:

Bash

pip install numpy pandas matplotlib seaborn scikit-learn
Dataset: Place the survey.csv file in the same directory as the Jupyter Notebook (destop.ipynb).

Execution: Open and run the destop.ipynb notebook in a Jupyter environment. The cells are organized sequentially, from data loading to model evaluation.