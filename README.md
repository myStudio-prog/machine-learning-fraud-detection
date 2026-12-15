# Machine Learning-Based Fraud Detection System

## 1. Project Overview

This project uses machine learning to identify potentially fraudulent financial transactions using the PaySim dataset.

Three machine learning models were developed and compared to detect suspicious transactions.

**Project at a glance**

📊 Transaction Data → ⚙️ Feature Engineering → 🤖 ML Models → 🎯 Fraud Prediction

**Models:** Logistic Regression | Decision Tree | Random Forest

## 2. Project Workflow

📥 Data Collection  
↓  
🔍 Data Analysis  
↓  
⚙️ Feature Engineering  
↓  
🤖 Model Training  
↓  
📊 Model Comparison  
↓  
🎯 Threshold Optimization  
↓  
✅ Final Model Evaluation  
↓  
💾 Model Export

## 3. Dataset

**PaySim – Synthetic Financial Transactions**

- Total transactions: 6.36 million
- Fraudulent transactions: 8,213
- Legitimate transactions: 6.35 million
- Fraud rate: 0.1291%

## 4. Models Developed

| Model | Purpose |
|---|---|
| Logistic Regression | Baseline model |
| Decision Tree | Identify fraud patterns |
| Random Forest | Final selected model |

🏆 **Random Forest** was selected based on the evaluation results.

## 5. Key Features

The model uses:

- Transaction amount
- Sender and receiver balances
- Transaction type
- Amount-to-sender-balance ratio
- Amount-to-receiver-balance ratio

## 6. Final Model Results

**Random Forest – Chronological Holdout Evaluation**

| Metric | Result |
|---|---:|
| Precision | 100% |
| Recall | 99.02% |
| F1 Score | 99.51% |
| ROC-AUC | 1.00 |
| PR-AUC | 1.00 |

**Holdout results**

- ✅ 4,525 fraudulent transactions detected
- ⚠️ 45 fraudulent transactions missed
- ✅ 0 legitimate transactions incorrectly flagged

*Note: These results are from a synthetic PaySim dataset. They do not guarantee similar performance on real-world transactions.*

## 7. Key Finding

📌 **Top Feature:** Amount-to-Sender-Balance Ratio

Contribution to model feature importance: **46.07%**

This was the most influential feature in the final Random Forest model.

## 8. Technology Stack

🐍 Python | 🐼 Pandas | 🔢 NumPy | 🤖 Scikit-learn | 📊 Matplotlib | 📈 Seaborn | ☁️ Google Colab

## 9. Project Files

| File | Description |
|---|---|
| `machine_learning_fraud_detection.ipynb` | Complete project code |
| `fraud_detection_random_forest.pkl` | Trained model |
| `feature_importance.csv` | Feature importance results |
| `final_holdout_metrics.csv` | Final evaluation metrics |
| `model_config.json` | Model configuration |

## 10. Future Improvements

🚀 Real-world data validation  
🚀 Anomaly detection  
🚀 Real-time fraud scoring  
🚀 Model monitoring and drift detection

## 11. Project Outcome

Built a machine learning workflow covering data analysis, feature engineering, model development, threshold optimization, and evaluation.

This project complements my rule-based fraud detection work and demonstrates the application of machine learning to fraud analytics.

---

📓 **Project Code:** [Open Google Colab Notebook](https://colab.research.google.com/drive/1mye_PMX4OH_8hSXQ3XEDyooi1xKelYlt#scrollTo=Ei7gJ6P1Arom)
