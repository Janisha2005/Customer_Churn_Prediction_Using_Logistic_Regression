# Telecom Customer Churn Prediction with Logistic Regression

A binary-classification project that predicts whether a telecom customer is likely to churn. The workflow uses Scikit-learn preprocessing and Logistic Regression, with GridSearchCV for hyperparameter selection.

## Workflow

- Prepare demographic, service, tenure, and billing features.
- Encode categorical variables.
- Apply the documented IQR-based outlier handling.
- Split the data into training and test sets.
- Use class weighting to address class imbalance.
- Tune Logistic Regression with GridSearchCV.

## Selected model configuration

- Penalty: L1
- Regularisation strength: `C=0.01`
- Solver: `liblinear`
- Class weights: `balanced`

## Reported test-set metrics

| Metric | Result |
|---|---:|
| Accuracy | 71.546% |
| Precision | 48.2% |
| Recall | 66.4% |
| F1 score | 55.7% |

Reported confusion matrix:

```text
[[727, 189],
 [ 89, 176]]
```

These results are retained from the repository's original documentation. Verify that the notebook reproduces the same split, class order, and metrics before citing them externally.

## Interpretation

The recall score indicates that the model identifies a portion of customers who churn, while precision shows that some customers flagged as churners do not churn. The operating threshold should be selected with business costs in mind rather than accuracy alone.

## Technology

Python, Pandas, NumPy, Scikit-learn, and Jupyter Notebook.

## Limitations

Model performance depends on dataset quality, preprocessing, class balance, and the train/test split. This project is an educational prototype, not a deployed retention decision system.

## Author

Janisha S · [GitHub](https://github.com/Janisha2005) · [LinkedIn](https://www.linkedin.com/in/s-janisha) · [Portfolio](https://janisha2005.github.io/Janisha-S-Portfolio/)
