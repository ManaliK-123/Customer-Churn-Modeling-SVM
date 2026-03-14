# Telco Customer Churn Modeling (SVM)

## 📌 Project Overview
This project focuses on predicting customer churn for a telecommunications company using a Linear Support Vector Machine (SVM). The model identifies customers at high risk of leaving, allowing the business to take proactive retention measures. 

## 🚀 Tech Stack
*   **Language:** Python
*   **Libraries:** Pandas, NumPy, Scikit-Learn, Matplotlib, Seaborn
*   **Techniques Used:** Data Preprocessing, One-Hot Encoding, Feature Scaling, Principal Component Analysis (PCA) for 2D visualization, Hyperparameter Tuning.

## 📊 Key Insights & Model Performance
The Linear SVM was tested across multiple regularization parameters (`C = 0.1, 1, 10`). 
*   **Best Generalization:** The model with `C = 0.1` achieved the highest F1-Score (0.5706) and ROC-AUC (0.8262) on the held-out test set. 
*   **Reasoning:** A higher regularization (lower C) allowed for a wider margin, permitting some misclassifications but ultimately providing the best bias-variance trade-off to generalize unseen data.

## 📂 Repository Structure
*   `Telco_Customer_Churn.ipynb`: The main Jupyter Notebook containing the end-to-step EDA, preprocessing, and model training.
*   `svmlinearresults.csv`: Evaluation metrics across different C-values.
*   `testpredictions.csv`: The final model output and churn probabilities.
