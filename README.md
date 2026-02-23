# 🎓 Student Performance Analysis — Machine Learning Project

## 📌 Project Overview

**Student Performance Analysis** is a Machine Learning project designed to understand how academic behaviour, lifestyle habits, family background, and school environment influence student exam performance.

The project uses data analysis, visualization, and predictive modelling techniques to identify important factors affecting academic success and to predict student exam scores.

This project demonstrates practical Data Science skills including:

* Data Cleaning and Preprocessing
* Exploratory Data Analysis (EDA)
* Feature Engineering
* Machine Learning Modelling
* Model Evaluation
* Explainable AI (SHAP)

---

## 📊 Dataset Description

The dataset contains multiple attributes describing student behaviour and background factors.

### Features

* Hours_Studied
* Attendance
* Parental_Involvement
* Access_to_Resources
* Extracurricular_Activities
* Sleep_Hours
* Previous_Scores
* Motivation_Level
* Internet_Access
* Tutoring_Sessions
* Family_Income
* Teacher_Quality
* School_Type
* Peer_Influence
* Physical_Activity
* Learning_Disabilities
* Parental_Education_Level
* Distance_from_Home
* Gender

### Target Variable

* **Exam_Score** → Predicts student academic performance.

---

## 🎯 Project Objectives

* Identify key factors affecting student performance.
* Perform exploratory data analysis to discover patterns.
* Build Machine Learning models to predict exam scores.
* Compare different algorithms.
* Interpret model decisions using explainable AI techniques.

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* XGBoost
* SHAP (Explainable AI)

---

## 🔎 Exploratory Data Analysis (EDA)

EDA was performed to understand relationships between features and student performance.

Key analysis included:

* Distribution of exam scores.
* Correlation analysis between academic and lifestyle factors.
* Attendance vs Exam Score trends.
* Previous Scores impact on performance.
* Feature relationship heatmaps.

Visualizations used:

* Line plots
* Bar charts
* Heatmaps
* Box plots
* Scatter plots

---

## ⚙️ Data Preprocessing

Steps performed:

* Handling missing values.
* Encoding categorical variables.
* Feature engineering using interaction features.
* Train-test split.
* Optional scaling experiments.

Examples of engineered features:

* Study_Attendance interaction.
* Previous_Score × Study Hours.

---

## 🤖 Machine Learning Models

The following regression models were trained:

### Random Forest Regressor

* Ensemble learning method using multiple decision trees.

### XGBoost Regressor

* Gradient boosting algorithm capable of learning complex feature interactions.

---

## 📈 Model Evaluation

Models were evaluated using:

* R² Score
* Mean Absolute Error (MAE)
* Root Mean Square Error (RMSE)

### Example Results

| Model         | R² Score | MAE  | RMSE |
| ------------- | -------- | ---- | ---- |
| XGBoost       | 0.70+    | <1   | ~2   |
| Random Forest | ~0.65    | ~1.1 | ~2.2 |

XGBoost performed better due to improved handling of nonlinear relationships.

---

## 🧠 Model Explainability (SHAP)

SHAP was used to understand feature contributions toward predictions.

Insights included:

* Attendance strongly influences performance.
* Previous Scores significantly impact future results.
* Study hours and motivation levels contribute positively.

Explainability helps understand **why predictions were made**, not just what was predicted.

---

## 🚀 Project Workflow

1. Data Loading
2. Data Cleaning
3. Exploratory Data Analysis
4. Feature Engineering
5. Model Training
6. Model Evaluation
7. Explainability Analysis



## 💡 Key Insights

* Attendance and previous academic performance are strong predictors.
* Lifestyle factors such as sleep hours and physical activity influence outcomes.
* Family and school support contribute significantly to academic success.

---

## 🔮 Future Improvements

* Build a web application for score prediction.
* Deploy model using FastAPI or Flask.
* Add dashboard visualization using Streamlit.
* Perform hyperparameter optimization.

---

## ▶️ How to Run

Install dependencies:

```
pip install pandas numpy matplotlib seaborn scikit-learn xgboost shap
```

Run notebook or training script:

```
jupyter notebook
```

or

```
python student_perform_analysis.ipynb
```

---

## 👨‍💻 Author

Student Performance Analysis — Machine Learning Project
Built as a portfolio project demonstrating Data Science and Machine Learning skills.
Kathera Karthik.
---
