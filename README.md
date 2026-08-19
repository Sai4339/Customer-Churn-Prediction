# Customer Churn Prediction

## 📌 Problem Statement
Predict whether a customer will churn based on service usage and account information.

---

## 📊 Dataset
Telco Customer Churn Dataset (~7,000 records, 21 features)

---

## ⚙️ Workflow
- Data cleaning and preprocessing
- Handling missing values
- Exploratory data analysis
- One-hot encoding of categorical variables
- Stratified train-test split
- Model training and comparison
- Evaluation using accuracy, precision, recall, F1-score and confusion matrix

---

## 🤖 Models Used
- Logistic Regression
- Random Forest
- Gradient Boosting

**Final Model:** Logistic Regression

---

## 📈 Results

| Model | Accuracy | Churn Recall | Churn F1-score |
|---|---:|---:|---:|
| Logistic Regression | 80.31% | 57% | 61% |
| Gradient Boosting | 79.53% | 53% | 58% |
| Random Forest | 78.96% | 52% | 57% |

Logistic Regression achieved the best overall performance among the three models and was selected as the final model.

---

## 🧠 Key Insight
The project demonstrates how customer account and service-related information can be used to identify customers who are more likely to churn. Logistic Regression performed slightly better than the ensemble models on the test dataset.

---

## 🚀 Tech Stack
Python, Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn

---

## 📂 How to Run
1. Clone the repository
2. Open the Jupyter Notebook
3. Run all cells
