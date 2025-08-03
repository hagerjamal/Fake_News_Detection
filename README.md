# 📰 Fake News Classification

## 📌 Description
This project aims to detect fake news articles by combining real and fake datasets, performing text analysis, and applying multiple machine learning classification models to identify misleading content accurately.

---

## 📁 Files Included

- `Fake.csv` — Dataset containing fake news articles  
- `True.csv` — Dataset containing real news articles  
- `fake_news_detection.ipynb` — Main notebook with data processing, analysis, and modeling

---

## 🧠 Notebook Sections

1. **Importing Libraries**  
   Load all necessary Python packages for data processing and modeling.

2. **Data Loading and Merging**  
   Read the `Fake.csv` and `True.csv` files and merge them into one dataset with labels.

3. **Data Cleaning and Preprocessing**  
   - Handle missing values  
   - Convert date columns  
   - Add binary labels (`0 = Fake`, `1 = Real`)  
   - Clean the text data

4. **Exploratory Data Analysis (EDA)**  
   - Plot number of articles over time  
   - Most common words in fake vs real news  
   - Compare text length and title length between classes

5. **Model Building and Training**  
   Train and evaluate multiple classifiers:  
   - Logistic Regression  
   - Random Forest  
   - XGBoost  
   - Naive Bayes

6. **Evaluation and Results**  
   Evaluate models using accuracy, precision, recall, F1-score, and confusion matrices.

---

## 🛠️ Technologies Used

- `pandas`, `numpy` — Data manipulation  
- `matplotlib`, `seaborn` — Data visualization  
- `sklearn` — Machine learning models and preprocessing  
- `xgboost` — Gradient boosting classifier

---

## 🎯 Goal
Build a reliable classifier that distinguishes fake news from real news using text content and machine learning models.

---

## ✅ Notes
- XGBoost and Logistic Regression gave the best results in accuracy.  

