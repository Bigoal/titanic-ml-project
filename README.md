# Titanic Survival Prediction 🚢

## 📌 Overview

This project applies data preprocessing, feature engineering, and machine learning techniques to predict passenger survival on the Titanic dataset.

The workflow is structured into clear stages, starting from raw data cleaning to training and evaluating multiple classification models.

---

## 📂 Project Structure

```
titanic-ml-project/
│
├── notebooks/
│   ├── 01_data_preprocessing.ipynb   # Data cleaning & feature engineering
│   └── 02_modeling.ipynb             # Model training & evaluation
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## 🔍 Data Preprocessing

The preprocessing notebook includes:

* Handling missing values (Age, Fare, Embarked)
* Feature engineering:

  * Title extraction from names
  * Cabin and Ticket feature processing
* Encoding categorical variables
* Feature scaling

---

## 🤖 Models Used

The following machine learning models were applied and compared:

* Logistic Regression
* Decision Tree
* Random Forest
* Support Vector Machine (SVM)
* K-Nearest Neighbors (KNN)
* Naive Bayes
* XGBoost
* LightGBM

---

## 📊 Evaluation

* Metric used: **Accuracy**
* Models were compared to identify the best-performing approach.

---

## 🏆 Final Results

* **Best cross‑validation Accuracy:** 84.37% (XGBoost)
* **Public leaderboard score :** 79% (Random Forest)

---

## 💡 Key Insights

* Feature engineering (e.g., extracting titles) improved model performance.
* Proper handling of missing values was critical for reliable predictions.
* Ensemble methods like Random Forest achieved the best results.

---

## 📌 Future Improvements

* Add more evaluation metrics (ROC-AUC, F1-score)
* Perform hyperparameter tuning
* Build a deployment app (e.g., Streamlit)

---

## 👤 Author

**Bigoal Shereen**

---

## ⭐ Acknowledgment

Dataset provided by the Titanic competition.
