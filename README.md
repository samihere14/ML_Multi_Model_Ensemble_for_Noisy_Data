# 📊 Bank Marketing Analysis using Ensemble Machine Learning
📌 Project Overview

This project focuses on analyzing a real-world Bank Marketing Dataset to predict whether a customer will subscribe to a term deposit.
Because real datasets are often noisy, incomplete, and imbalanced, this project applies data preprocessing, multiple machine learning models, and ensemble techniques to build a robust classification system.

The project is developed as part of a Machine Learning assignment on Complex Computing Problems, emphasizing practical handling of noisy data and performance comparison of models. 

ComplexComputingProblem

## 🎯 Objectives

Handle missing and noisy data

Perform feature engineering and normalization

Train and compare multiple classification models

Apply ensemble learning techniques

Evaluate models using Accuracy, Precision, Recall, and F1-score

## 📂 Project Files
├── Bank_Marketing_Analysis_ML_Assignment.ipynb   # Jupyter Notebook (Main Code)
├── bank-full.csv                                # Dataset
├── Assignment Report.docx                       # Detailed Report
├── ComplexComputingProblem.pdf                  # Assignment Description
└── README.md                                    # Project Documentation

## 🛠️ Tools & Libraries Used

Python

Pandas & NumPy – Data handling

Matplotlib – Visualization

Scikit-learn – Machine Learning models & preprocessing

## 🧹 Data Preprocessing

Loaded dataset containing 41,188 records

Handled missing values labeled as "unknown" using mode imputation

Checked and removed duplicate entries

Applied Label Encoding to categorical features

Used StandardScaler for feature normalization

Removed duration feature to avoid data leakage

Created new feature:

balance_per_age = balance / (age + 1)

## 🤖 Machine Learning Models
Baseline Models

Decision Tree Classifier

Random Forest Classifier

Gaussian Naïve Bayes

Linear Support Vector Machine (SVM)

Ensemble Models

Bagging Classifier

AdaBoost Classifier

Voting Classifier (Hard Voting)

## 📈 Model Evaluation

Each model was evaluated using:

Accuracy

Precision

Recall

F1-score

📊 Comparative bar charts were generated to visualize model performance.

## 🏆 Results

Ensemble models outperformed individual classifiers

AdaBoost and Voting Classifier showed the highest accuracy

Feature engineering improved prediction results significantly

Ensemble methods provided better robustness against noisy data 

Assignment Report

## ✅ Conclusion

Real-world datasets require careful preprocessing

Ensemble learning improves stability and generalization

Removing irrelevant features prevents misleading results

The approach is effective for marketing campaign prediction

## 🚀 How to Run the Project

Clone this repository

git clone https://github.com/your-username/bank-marketing-ml.git


Open Jupyter Notebook

jupyter notebook


Run Bank_Marketing_Analysis_ML_Assignment.ipynb

## 👤 Author

Muhammad Sami
Roll No: 22F-BSAI-43
