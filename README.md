Toxicity Classification using Machine Learning
Project Overview
This project focuses on building a machine learning model to classify samples as Toxic or Non Toxic using a supervised learning approach in Python.
The workflow follows a standard data science pipeline that includes:
Exploratory Data Analysis (EDA)
Data preprocessing
Feature selection
Model training using Random Forest
Model evaluation using cross validation
The target variable in the dataset is Class, where the model predicts whether an observation is Toxic or Non Toxic.
The objective of the project is to identify the most informative features and build a robust classification model capable of generalizing well to unseen data.
Dataset
The dataset contains multiple numerical features representing chemical or molecular characteristics of samples.
Target variable
Class
Possible values
Toxic
Non Toxic
The dataset is loaded using pandas and analyzed to understand its structure, missing values, and class distribution.

Project Workflow
1. Exploratory Data Analysis
EDA was performed to understand the dataset and identify potential issues.
Key steps
• Inspection of dataset shape and structure
• Checking data types and feature information
• Detection of missing values
• Visualization of class distribution using seaborn
• Understanding the balance between Toxic and Non Toxic samples
This step helps determine preprocessing strategies and model design.

2. Data Preprocessing
Several preprocessing techniques were applied to prepare the data for modeling.
Steps performed
• Separation of features and target variable
• Encoding of the target variable using LabelEncoder
• Handling low variance features using VarianceThreshold
Low variance features contribute little information to prediction, so removing them improves model efficiency.

3. Feature Selection
Feature selection was applied to identify the most relevant predictors.
Method used
Random Forest Feature Importance
Process
• A Random Forest model was trained on the dataset
• Feature importance scores were extracted
• Only the most informative features were selected for the final model
This reduces dimensionality and helps prevent overfitting.

4. Model Training
The base model used in this project is Random Forest Classifier, an ensemble learning method that combines multiple decision trees to improve predictive performance.
Reasons for choosing Random Forest
• Handles high dimensional data well
• Reduces overfitting compared to single decision trees
• Provides feature importance for selection
• Works well for classification problems
Model parameters
Number of trees
200 estimators
Random state
42

5. Model Evaluation
To ensure robust evaluation, Stratified K Fold Cross Validation was used.
Configuration
Number of folds
5
Why Stratified Cross Validation
• Maintains class distribution across folds
• Provides more reliable performance estimates
• Reduces evaluation bias
Metrics evaluated
• Accuracy
• Precision
• Recall
• F1 Score
• Classification report

Technologies Used
Programming language
Python
Libraries
• pandas
• numpy
• matplotlib
• seaborn
• scikit learn
Machine learning techniques
• Variance threshold feature filtering
• Random Forest classification
• Stratified cross validation
