## 🔍 Logistic Regression for Customer Churn Prediction

This project uses Logistic Regression to predict customer churn for a telecom dataset. The model was trained using Scikit-Learn and optimized using GridSearchCV for hyperparameter tuning.

---

### 📊 Dataset Summary:
- Binary classification: **Churn (Yes/No)**
- Features include demographics, services, charges, tenure, and more
- Preprocessing steps:
  - Label encoding for categorical features
  - Outlier removal using IQR method
  - Train-test split (80-20)
  - class_weight to handle class imbalance
  - Hyperperameter tuning

---

### 🧪 Final Model: Logistic Regression (Tuned)
- `penalty='l1'` (Lasso)
- `C=0.01` (strong regularization)
- `solver='liblinear'`
- `class_weight='balanced'`

---

### ✅ Performance Metrics (Test Set)

| Metric       | Value     |
|--------------|-----------|
| **Accuracy** | 71.546%    |
| **Precision**| 48.2%     |
| **Recall**   | 66.4%     |
| **F1 Score** | 55.7%     |

---

**Confusion Matrix:**

[[727, 189],

[ 89, 176]]

---

### 📈 Key Takeaways:
- High recall ensures most churners are caught
- L1 penalty helps in automatic feature selection
- Balanced approach to handle imbalanced labels
- GridSearchCV helped optimize performance

---
