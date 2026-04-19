
# Customer Churn Prediction

A machine learning project that predicts customer churn for a telecom company using an Artificial Neural Network (ANN) and Decision Tree Classifier, with actionable retention strategies based on churn probability.


## 🧠 Overview

This project analyzes telecom customer data to identify churn patterns, build predictive models, and generate data-driven retention strategies. It combines deep learning (ANN via PyTorch) and classical ML (Decision Tree) to deliver robust, cross-validated predictions.



## 📊 Dataset

- **Source:** Telco Customer Churn dataset (`Telco-Customer-Churn.csv`)
- **Features:** Demographics, subscription services, contract type, payment method, monthly/total charges, tenure
- **Target:** `Churn` (Yes/No)



## 🔧 Tech Stack

- **Languages:** Python
- **Libraries:** PyTorch, Scikit-learn, Pandas, NumPy, Matplotlib, Seaborn, imbalanced-learn (SMOTEENN), ipywidgets



## 🔄 Project Pipeline

1. **Data Preprocessing** — Cleaned missing values, label encoded binary features, one-hot encoded multi-category columns
2. **EDA & Visualization** — Analyzed churn distribution by contract type, tenure, monthly charges, and service usage
3. **Class Balancing** — Applied SMOTEENN to handle class imbalance
4. **Model Training** — Trained ANN (PyTorch) and Decision Tree Classifier
5. **Evaluation** — Accuracy, precision, recall, confusion matrix, and 5-fold cross-validation
6. **Interactive Prediction** — Widget-based UI for real-time churn prediction
7. **Model Export** — Pickled final Decision Tree model for deployment


## 📈 Results

| Model | Initial Accuracy | Post-Resampling Accuracy |
|---|---|---|
| ANN | 75% | 89% |
| Decision Tree | 70% | **91%** ✅ |

> Decision Tree was selected as the final model based on higher accuracy.



## 🎯 Key Churn Insights

- **High churn:** Month-to-month contracts, no online security/tech support, fiber optics, first year of subscription
- **Low churn:** Two-year contracts, high tenure, no internet service
- **Neutral:** Gender, phone service, number of lines


## 💡 Retention Strategies

| Churn Probability | Strategy |
|---|---|
| > 75% | 20% discount on next bill |
| 50–75% | Free tech support for 3 months |
| < 50% | Loyalty rewards email |


