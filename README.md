
# 🎓 Student Performance Predictor (Machine Learning Project)

## 📌 Project Overview

The **Student Performance Predictor** is a Machine Learning project designed to predict a student’s final academic performance based on various academic and personal factors. The goal is to help educational institutions identify students who may need additional support and improve learning outcomes.

---

## 🎯 Problem Statement

Educational institutions often struggle to identify students who are at risk of poor performance. By analyzing historical academic data, we can build a predictive system that estimates student performance and helps in early intervention.



## 📊 Dataset Information

The dataset includes the following features:

* Gender
* Race/Ethnicity
* Parental Level of Education
* Lunch Type
* Test Preparation Course
* Math Score
* Reading Score
* Writing Score

### 🏁 Target Variable:

* **Final Marks** (Average of Math, Reading, and Writing scores)



## ⚙️ Workflow / Steps Followed

### 1. Data Collection

* Imported dataset from CSV (Kaggle / provided dataset)

### 2. Data Preprocessing

* Handled missing values
* Encoded categorical variables using Label Encoding
* Created target variable (Final Marks)

### 3. Exploratory Data Analysis (EDA)

* Distribution of marks
* Relationship between scores and performance
* Correlation heatmap
* Visual insights using bar plots and scatter plots

### 4. Model Building

Implemented multiple regression models:

* Linear Regression
* Decision Tree Regressor
* Random Forest Regressor

### 5. Model Training

* Split dataset into training and testing sets
* Trained models on training data

### 6. Model Evaluation

Evaluated using:

* Mean Absolute Error (MAE)
* Mean Squared Error (MSE)
* R² Score



## 🧠 Best Model

Among all models, **Random Forest Regressor** performed best with higher accuracy and better prediction stability.



## 📈 Visualizations

* Distribution of student marks
* Correlation heatmap
* Feature importance graph
* Actual vs Predicted comparison



## 🛠️ Technologies Used

* Python 🐍
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn
* Google Colab



## 🚀 Key Insights

* Study habits and previous academic scores strongly influence final performance
* Test preparation significantly improves results
* Random Forest gives more accurate predictions compared to basic models



## 📌 Project Outcome

This project successfully demonstrates a complete Machine Learning pipeline including data preprocessing, visualization, model training, and evaluation. It helps in understanding how student performance can be predicted using AI techniques.



