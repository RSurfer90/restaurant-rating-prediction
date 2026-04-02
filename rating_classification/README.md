# 🍽️ Restaurant Rating Classification System
![Python](https://img.shields.io/badge/Python-3.13-blue)
![Machine Learning](https://img.shields.io/badge/Machine-Learning-green)
![Status](https://img.shields.io/badge/Project-Completed-brightgreen)

## 📌 Project Overview

This project focuses on building a machine learning model to classify restaurant ratings into categories such as **Excellent, Good, and Average** based on various features like cost, location, votes, and cuisine.

The goal is to transform a regression problem into a classification problem to make predictions more interpretable and useful for decision-making.

---

## 🎯 Objectives

* Convert continuous ratings into categorical classes
* Train and evaluate classification models
* Compare performance of multiple algorithms
* Identify key factors influencing restaurant ratings

---

## 📊 Dataset

* Cleaned dataset from previous project (Restaurant Rating Prediction)
* No missing values or duplicates
* Features include:

  * Votes
  * Location (Latitude & Longitude)
  * Cost-related features
  * Cuisine (encoded)

---

## 🧠 Methodology

### 1. Data Preparation

* Verified cleaned dataset
* Removed extreme class imbalance (“Poor” category with very few samples)

### 2. Feature Engineering

* Converted ratings into:

  * Excellent (≥ 4.0)
  * Good (3.0 – 3.9)
  * Average (2.0 – 2.9)

### 3. Model Building

#### 🔹 Logistic Regression

* Used as baseline model
* Applied feature scaling using StandardScaler
* Accuracy: ~69.6%

#### 🔹 Random Forest Classifier

* Used for capturing non-linear relationships
* Accuracy: ~72.3%

#### 🔹 Hyperparameter Tuning

* Applied GridSearchCV
* Tuned parameters like:

  * n_estimators
  * max_depth
  * min_samples_split
* Final Accuracy: ~73%

---

## 📈 Evaluation Metrics

* Accuracy Score
* Classification Report (Precision, Recall, F1-score)
* Confusion Matrix

---

## 🔍 Key Insights

* Votes are the most influential feature
* Location (latitude & longitude) significantly impacts ratings
* Cost and price range affect customer perception
* Certain cuisines contribute to higher ratings
* Some overlap exists between adjacent rating classes

---

## 🧩 Challenges

* Class imbalance in original dataset
* Overlapping features between rating categories
* Limited improvement through hyperparameter tuning

---

## 🚀 Conclusion

Random Forest outperformed Logistic Regression by capturing complex patterns in the data. However, classification accuracy is limited by overlapping features between rating categories. Further improvements can be achieved through better feature engineering and more diverse data.

---

## 🛠️ Tech Stack

* Python
* Pandas, NumPy
* Scikit-learn
* Matplotlib, Seaborn

---

## 📌 Future Improvements

* Deploy model using Streamlit
* Add more features (reviews, sentiment analysis)
* Try advanced models (XGBoost, LightGBM)

---
