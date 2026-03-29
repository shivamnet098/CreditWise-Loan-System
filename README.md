# 💳 CreditWise Loan Approval System

## 📌 Overview

The **CreditWise Loan Approval System** is a Machine Learning project that predicts whether a loan application will be **approved or not** based on applicant details such as income, credit score, loan amount, and other financial attributes.

This project demonstrates a complete ML pipeline:

* Data preprocessing
* Exploratory Data Analysis (EDA)
* Feature engineering
* Model training & evaluation

---

## 📂 Dataset Information

The dataset contains **1000 records** with **20 features**, including:

* Applicant Income & Coapplicant Income
* Employment Status
* Age, Marital Status, Dependents
* Credit Score
* Existing Loans & DTI Ratio
* Savings & Collateral Value
* Loan Amount & Term
* Property Area, Education, Gender
* Employer Category
* 🎯 Target: `Loan_Approved`

---

## ⚙️ Tech Stack

* **Python**
* **Pandas, NumPy**
* **Matplotlib, Seaborn**
* **Scikit-learn**

---

## 🔧 Data Preprocessing

### ✔️ Handling Missing Values

* Numerical columns → filled using **mean**
* Categorical columns → filled using **most frequent**

### ✔️ Encoding

* Label Encoding → `Education_Level`, `Loan_Approved`
* One-Hot Encoding → categorical features like:

  * Employment Status
  * Marital Status
  * Loan Purpose
  * Property Area
  * Gender
  * Employer Category

### ✔️ Feature Scaling

* Used **StandardScaler** for normalization

---

## 📊 Exploratory Data Analysis (EDA)

* Class distribution (Loan Approved vs Not Approved)
* Income distribution analysis
* Boxplots for outlier detection
* Credit Score vs Loan Approval insights
* Correlation heatmap

### 🔍 Key Insights

* **Credit Score** has strong positive impact on loan approval
* **DTI Ratio** has strong negative correlation
* Higher income slightly increases approval chances

---

## 🧠 Models Used

### 1️⃣ Logistic Regression

* Accuracy: **86.5%**
* Balanced performance

### 2️⃣ K-Nearest Neighbors (KNN)

* Accuracy: **76%**
* Lower recall and F1 score

### 3️⃣ Naive Bayes

* Accuracy: **86.5%**
* Best precision initially

---

## 🚀 Feature Engineering

New features created:

* `DTI_Ratio_sq` → captures non-linear effect
* `Credit_Score_sq` → enhances importance of credit score

---

## 📈 Final Model Performance

| Model               | Accuracy | Precision | Recall   | F1 Score |
| ------------------- | -------- | --------- | -------- | -------- |
| Logistic Regression | **88%**  | 0.78      | **0.83** | **0.80** |
| KNN                 | 78.5%    | 0.67      | 0.57     | 0.61     |
| Naive Bayes         | 86%      | **0.81**  | 0.70     | 0.75     |

---

## 🏆 Best Model

👉 **Naive Bayes** selected based on highest **Precision**

---

## 📌 How to Run

```bash
# Clone repository
git clone https://github.com/shivamnet098/CreditWise-Loan-System.git

# Install dependencies
pip install pandas numpy matplotlib seaborn scikit-learn

# Run the script / notebook
```

---

## 🎯 Future Improvements

* Hyperparameter tuning (GridSearchCV)
* Try advanced models:

  * Random Forest
  * XGBoost
* Deploy as a web app (Streamlit / Flask)
* Add real-time loan prediction UI

---

## 👨‍💻 Author

**Shivam Kumar**
B.Tech CSE (AI & DS)
LNCT Bhopal

---

## ⭐ Project Highlights

* End-to-end ML pipeline
* Strong EDA & feature engineering
* Real-world financial use case
* Clean and structured workflow

---

💡 *This project can be used in resumes, internships, and ML portfolios.*

