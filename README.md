# 🚢 Titanic — Exploratory Data Analysis (EDA) Project

> AI-ML Internship Minor Project | By **Lavanya Rane**

---

## 📌 Project Overview

This project performs a comprehensive **Exploratory Data Analysis (EDA)** on the Titanic dataset.
The goal is to uncover hidden patterns, clean messy data, evaluate variable relationships,
and prepare the data for potential machine learning modeling — taking on the role of a Data Analyst.

---

## 📂 Dataset

| Detail | Info |
|--------|------|
| **Name** | Titanic — Machine Learning from Disaster |
| **Source** | [Kaggle Dataset](https://www.kaggle.com/datasets/yasserh/titanic-dataset) |
| **Rows** | 891 passengers |
| **Columns** | 12 features |
| **Mix** | Numerical + Categorical variables |

---

## 📁 Files in this Repository

| File | Description |
|------|-------------|
| `LavanyaRane_Project.ipynb` | Jupyter Notebook with full EDA code, charts, and analysis |
| `LavanyaRane_Report.pdf` | Formal technical report with findings and business conclusions |
| `README.md` | Project description (this file) |

---

## 🔍 Project Phases

### Phase 1 — Dataset Selection & Problem Definition
- Loaded Titanic dataset with 891 rows and 12 columns
- Defined 5 core business questions to investigate
- Created a data dictionary explaining each column

### Phase 2 — Data Cleaning & Integrity Checks
- Identified and handled missing values (Age, Cabin, Embarked)
- Removed duplicate rows
- Fixed incorrect data types

### Phase 3 — Outlier Analysis
- Checked skewness for all numerical columns
- Used IQR loop to detect outliers across continuous variables
- Applied Winsorization (capping) and Log Transformation on Fare

### Phase 4 — Bivariate & Multivariate Exploration
- Built a Correlation Heatmap for all numerical features
- Compared survival rates across Gender, Class, and Embarkation port
- Created Scatter Plots, Box Plots, and Bar Charts

### Phase 5 — Feature Engineering & Encoding
- Created new features: FamilySize, IsAlone, AgeGroup, Fare_log
- Applied Label Encoding to ordinal columns (AgeGroup)
- Applied One-Hot Encoding to nominal columns (Sex, Embarked)
- Dataset prepared and model-ready for classification

---

## 📊 Key Insights

- 🔵 **Gender** was the strongest survival predictor — females survived at 74% vs males at 19%
- 🔴 **Passenger Class** directly determined lifeboat access — 1st class had 63% survival vs 24% for 3rd class
- 🟢 **Small family groups** (2-4 members) survived better than solo travelers or large families

---

## 🛠️ Tools & Libraries Used

![Python](https://img.shields.io/badge/Python-3.13-blue)
![Pandas](https://img.shields.io/badge/Pandas-2.0-green)
![NumPy](https://img.shields.io/badge/NumPy-1.24-orange)
![Matplotlib](https://img.shields.io/badge/Matplotlib-3.7-red)
![Seaborn](https://img.shields.io/badge/Seaborn-0.12-purple)
![Scikit-learn](https://img.shields.io/badge/ScikitLearn-1.3-yellow)

---

## 🚀 How to Run

1. Clone this repository:
```bash
git clone https://github.com/YourUsername/Titanic-EDA-Project.git
```

2. Install required libraries:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

3. Open the notebook:
```bash
jupyter notebook LavanyaRane_Project.ipynb
```

---

## 👩‍💻 Author

**Lavanya Rane**
AI-ML Internship Project
