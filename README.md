# Twitter-sentiment-analysis-
Twitter sentiment analysis class ML

# Twitter Sentiment Analysis using Machine Learning & Deep Learning

## README.md

# 🧠 Twitter Sentiment Analysis using ML & DL

## 📌 Project Overview

This project focuses on multi-class sentiment analysis on Twitter data using both Classical Machine Learning and Deep Learning approaches.

The goal is to classify tweets into four sentiment categories:

* Positive 😊
* Negative 😡
* Neutral 😐
* Irrelevant 🚫

The project includes data preprocessing, text vectorization using TF-IDF, multiple ML models, RNN/LSTM comparison, model evaluation, visualization, and hyperparameter tuning.

---

## 📊 Dataset

Dataset used:
**Twitter Entity Sentiment Analysis**

It contains the following columns:

* `id` → Unique tweet ID
* `topic` → Topic or brand mentioned
* `sentiment` → Target label
* `text` → Tweet content

### Sentiment Classes

* Positive
* Negative
* Neutral
* Irrelevant

---

## ⚙️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* NLTK
* Scikit-learn
* TensorFlow / Keras
* Jupyter Notebook

---

## 🧹 Text Preprocessing

The preprocessing pipeline includes:

* Lowercasing
* Removing URLs
* Removing mentions (@username)
* Removing hashtags
* Removing punctuation
* Removing numbers
* Tokenization
* Stopwords removal
 

This helps reduce noise and improve model performance.

---

## 🔢 Text Representation

### TF-IDF Vectorization

Used for classical ML models:

* max_features
* ngram_range
* feature tuning for better performance

---

## 🤖 Models Used

### Classical Machine Learning

* Logistic Regression
* Naive Bayes
* Random Forest
* Support Vector Machine (SVM)

## 🏆 Final Results

| Model               |      Accuracy |
| ------------------- | ------------: |
| Logistic Regression |           85% |
| Naive Bayes         |           82% |
| Random Forest       |           89% |
| SVM                 | **91.09% 🔥** |


### Best Model

# ✅ Optimized SVM

The SVM model achieved the best overall performance after Grid Search optimization.

Best Parameters:

* C = 2
* max_iter = 1000

Final Test Accuracy:

# **91.09%**

---

## 📈 Visualizations

The project includes:

* Sentiment distribution
* Tweet length distribution
* Top topics analysis
* Confusion Matrix
* Model accuracy comparison

---

## 💡 Key Insights

* SVM outperformed both ML and DL models
* TF-IDF + SVM is extremely strong for medium-sized text datasets
  
---

## 👨‍💻 Author

Moamen Hamed
AI Engineer Path | NLP | Machine Learning | Deep Learning

 
