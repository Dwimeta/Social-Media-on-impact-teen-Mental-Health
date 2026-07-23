# 🧠 Predicting Teen Depression Using Machine Learning

An end-to-end **Data Science** project that predicts the likelihood of depression among teenagers using behavioral, psychological, and lifestyle-related features.

This project follows the complete Data Science workflow, from business understanding and exploratory data analysis (EDA) to machine learning model development, evaluation, and business recommendations.

---

## 📌 Project Overview

Teen depression has become an increasingly important mental health issue, influenced by various factors such as sleep habits, stress, anxiety, and social media usage.

The objective of this project is to build a machine learning model that can identify patterns associated with depression and provide actionable insights for early screening.

---

## 🎯 Objectives

- Explore behavioral and psychological factors associated with teen depression.
- Perform comprehensive Exploratory Data Analysis (EDA).
- Handle imbalanced data using SMOTE.
- Build and compare multiple Machine Learning models.
- Interpret model results using Feature Importance.
- Translate findings into business insights and recommendations.

---

## 📊 Dataset

**Dataset:** Social Media Impact on Teen Mental Health

The dataset contains demographic, behavioral, and psychological information, including:

- Age
- Gender
- Daily Social Media Hours
- Platform Usage
- Sleep Hours
- Screen Time Before Sleep
- Academic Performance
- Physical Activity
- Social Interaction Level
- Stress Level
- Anxiety Level
- Addiction Level
- Depression Label (Target)

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Sweetviz
- Scikit-learn
- Imbalanced-learn (SMOTE)
- XGBoost
- Jupyter Notebook / Google Colab

---

## 📈 Data Science Workflow

```text
Business Understanding
        ↓
Data Understanding
        ↓
Data Cleaning
        ↓
Exploratory Data Analysis (EDA)
        ↓
Feature Engineering
        ↓
Encoding
        ↓
Train-Test Split
        ↓
SMOTE
        ↓
Machine Learning Modeling
        ↓
Model Evaluation
        ↓
Feature Importance
        ↓
Business Insights
```

---

## 📊 Exploratory Data Analysis

The project includes:

- Automated EDA using Sweetviz
- Target Distribution
- Sleep Hours vs Depression
- Daily Social Media Hours vs Depression
- Stress Level vs Depression
- Anxiety Level vs Depression
- Correlation Heatmap

Example insights:

- Teenagers with shorter sleep duration tend to have a higher probability of depression.
- Higher stress and anxiety levels are strong predictors identified by the models.
- Longer daily social media usage is associated with a higher probability of depression.

---

## 🤖 Machine Learning Models

The following algorithms were implemented and compared:

- Logistic Regression
- Decision Tree
- Random Forest
- XGBoost

Evaluation Metrics:

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix

---

## 🏆 Feature Importance

The model identified the following variables as the most influential predictors:

- 🛌 Sleep Hours
- 😟 Stress Level
- 📱 Daily Social Media Hours
- 🧠 Anxiety Level
- 👤 Gender

> **Note:** These variables are influential predictors identified by the machine learning model and should **not** be interpreted as direct causes of depression.

---

## 💡 Business Insights

The analysis suggests that behavioral and psychological indicators can support early identification of teenagers who may be at higher risk of depression.

Potential applications include:

- Early screening tools
- School counseling support
- Mental health awareness programs
- Digital wellbeing initiatives

---

## 📂 Repository Structure

```
📦 Social-Media-on-impact-teen-Mental-Health
│
├── notebook/
│   └── Teen_Depression_Prediction.ipynb
│
├── presentation/
│   └── Teen_Depression_Portfolio.pdf
│
├── images/
│
├── README.md
│
└── requirements.txt
```

---

## 🚀 Future Improvements

- Hyperparameter Tuning
- Cross Validation
- LightGBM
- CatBoost
- Model Deployment using Streamlit
- Interactive Dashboard
- Real-time Prediction API

---

## 📬 Contact

**Dwimeta Liana Putri**

LinkedIn:
(Your LinkedIn URL)

GitHub:
https://github.com/Dwimeta

---

⭐ If you found this project interesting, feel free to give it a star and share your feedback!
