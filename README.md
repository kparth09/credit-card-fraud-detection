# Credit Card Fraud Detection (Imbalanced Classification)

**Day 7** of my December Data Science Challenge: detecting fraudulent transactions in a heavily imbalanced dataset (~1.5% fraud rate) using Python, Pandas, Matplotlib, Seaborn, and `scikit-learn`.

## Key Concepts Demonstrated
- **Handling Class Imbalance:** Used stratified splitting and `class_weight="balanced"` in Logistic Regression and Random Forest.
- **Beyond Accuracy:** Evaluated models using **Precision**, **Recall**, **F1-Score**, **ROC-AUC**, and **Precision-Recall AUC** (since a naive model predicting all "Legit" would still get ~98.5% accuracy).
- **Visual Diagnostics:** Plotted class imbalance, transaction distance distributions, Confusion Matrix, ROC Curve, and Precision-Recall Curve.

## How to Run
1. Open `credit_card_fraud_detection.ipynb` in **Google Colab** or **Jupyter Notebook**.
2. Click **Runtime → Run all** (no external CSV upload required).
