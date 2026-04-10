📊 Decision Tree Classifier – Bank Marketing Prediction
🚀 Project Overview

This project implements a Decision Tree Classifier to predict whether a customer will subscribe to a term deposit based on demographic and behavioral data.

The model is trained on the Bank Marketing Dataset and demonstrates how machine learning can be used for real-world classification problems.

📁 Dataset
Source: UCI Machine Learning Repository
Dataset Name: Bank Marketing Dataset
Target Variable: y (Yes/No – whether the client subscribed)
⚙️ Technologies Used
Python 🐍
Pandas
NumPy
Matplotlib
Seaborn
Scikit-learn
🔄 Project Workflow
1. Data Loading
Loaded dataset using Pandas
2. Data Preprocessing
Converted categorical data using Label Encoding
Checked for missing values
3. Feature Selection
Separated features (X) and target (y)
4. Train-Test Split
Split data into training (80%) and testing (20%)
5. Model Training
Used DecisionTreeClassifier
Criterion: entropy
Controlled tree depth to avoid overfitting
6. Model Evaluation
Accuracy Score
Classification Report
Confusion Matrix
7. Visualization
Confusion Matrix Heatmap
Feature Importance Graph
Decision Tree Plot
📊 Results
Achieved good accuracy on test data
Identified most important features influencing predictions
Visualized decision-making of the model
📌 Key Learnings
Understanding how decision trees work (entropy & information gain)
Importance of preprocessing and encoding
Avoiding overfitting using hyperparameters
Model interpretability using feature importance
