# 🩺 Diabetes Prediction Using Support Vector Machine (SVM)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Numpy](https://img.shields.io/badge/Numpy-013243?style=flat-square&logo=numpy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![Healthcare](https://img.shields.io/badge/Healthcare-AI-red?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)

> A machine learning model to **predict whether a patient has diabetes** based on diagnostic health measurements — using Support Vector Machine (SVM) classification on the PIMA Indian Diabetes Dataset.

---

## 📌 Overview

Early detection of diabetes can significantly reduce long-term health complications. This project builds a **binary classification model** using SVM to predict diabetes risk based on patient health metrics.

This work is applicable to real-world **Healthcare AI** systems including:
- 🏥 Early disease detection pipelines
- 📋 Clinical decision support tools
- 🔬 Patient risk stratification systems
- 💊 Preventive care recommendation engines

---

## 🎯 Problem Statement

Given patient diagnostic data:

| Feature | Description |
|---------|-------------|
| `Pregnancies` | Number of pregnancies |
| `Glucose` | Plasma glucose concentration |
| `BloodPressure` | Diastolic blood pressure (mm Hg) |
| `SkinThickness` | Triceps skin fold thickness (mm) |
| `Insulin` | 2-Hour serum insulin (mu U/ml) |
| `BMI` | Body Mass Index |
| `DiabetesPedigreeFunction` | Diabetes pedigree function (genetic risk) |
| `Age` | Age of the patient |

**Predict:** `Outcome` — 1 (Diabetic) or 0 (Non-Diabetic)

---

## 🧠 Why SVM for Healthcare?

Support Vector Machine is well-suited for medical classification because:
- ✅ Works well on **small to medium datasets** (common in clinical settings)
- ✅ Effective in **high-dimensional feature spaces**
- ✅ Robust to **overfitting** with proper kernel selection
- ✅ Clear **decision boundary** — important for interpretability in healthcare

---

## 🔍 Workflow

```
1. Data Collection & Loading
        ↓
2. Exploratory Data Analysis (EDA)
        ↓
3. Data Preprocessing (Standardization)
        ↓
4. Train / Test Split
        ↓
5. SVM Model Training (Linear Kernel)
        ↓
6. Model Evaluation (Accuracy, Confusion Matrix)
        ↓
7. Predictive System on New Patient Data
```

---

## 📊 Model Performance

| Metric | Training Set | Test Set |
|--------|-------------|----------|
| **Accuracy** | ~78.6% | ~77.3% |
| Kernel Used | Linear | Linear |
| Dataset Split | 80% Train | 20% Test |

---

## 🛠️ Tech Stack

| Category | Tools |
|----------|-------|
| Language | Python |
| ML Model | Scikit-Learn SVM (SVC) |
| Data Processing | Pandas, NumPy |
| Preprocessing | StandardScaler |
| Visualization | Matplotlib, Seaborn |
| Environment | Jupyter Notebook |
| Dataset | PIMA Indian Diabetes Dataset (Kaggle) |

---

## 🚀 Getting Started

### Prerequisites
```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
```

### Run the Notebook
```bash
jupyter notebook "Diabetes prediction using SVM .ipynb"
```

### Dataset
The **PIMA Indian Diabetes Dataset** is available on Kaggle:
👉 https://www.kaggle.com/datasets/uciml/pima-indians-diabetes-database

---

## 💡 Key Steps in the Notebook

- ✅ Loading and exploring the PIMA diabetes dataset
- ✅ Handling zero values in medical features (Glucose, BMI, Blood Pressure)
- ✅ Feature standardization using **StandardScaler**
- ✅ Training **SVM classifier** with linear kernel
- ✅ Evaluating with **accuracy score** on train and test sets
- ✅ Building a **predictive system** for new patient input data

---

## 🔬 Connection to Real-World Healthcare AI

This project directly reflects the type of clinical ML work I built at **Capgemini**:
- **Binary classification** for patient risk screening — mirrors readmission risk models
- **Standardization pipelines** — foundational step in all production ML healthcare systems
- **Interpretable models** — SVM decision boundaries aid clinical adoption
- **Healthcare datasets** — hands-on experience with real diagnostic features like glucose, BMI, and insulin

---

## 🤝 Connect With Me

<p>
  <a href="https://www.linkedin.com/in/bharathi-d-72b78a1bb/">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin"/>
  </a>
  <a href="mailto:bharathidonku@gmail.com">
    <img src="https://img.shields.io/badge/Gmail-Say%20Hello-D14836?style=for-the-badge&logo=gmail&logoColor=white"/>
  </a>
  <a href="https://github.com/BharathiDonku7">
    <img src="https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white"/>
  </a>
</p>

---

<p align="center"><i>"Building AI that's not just powerful, but trustworthy."</i></p>
