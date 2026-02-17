# 🧠 Tamil Sentiment Analysis using Machine Learning

## 📌 Project Overview

This project implements a **Tamil Sentiment Analysis System** using Machine Learning.  
It classifies insurance-related Tamil comments into predefined sentiment tags.

The model is trained using TF-IDF feature extraction and a Random Forest classifier.

This project was developed and executed in **Google Colab**.

---

## 🎯 Problem Statement

Insurance companies receive large volumes of customer comments and feedback in Tamil.  
Manually classifying these comments into sentiment categories is time-consuming.

This project automates the process using NLP and Machine Learning.

---

## 🛠️ Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- NLTK
- VaaniNLP (Tamil NLP processing)
- Scikit-learn
- Matplotlib
- Seaborn
- Pickle (Model Serialization)

---

## 📂 Dataset

The dataset used:

`Insurance comments - Sheet1.csv`

It contains:
- Tamil comments
- Sentiment tag column

---

## 🔎 Project Workflow

### 1️⃣ Data Loading
- Loaded CSV dataset using Pandas
- Filled missing values using forward fill method

### 2️⃣ Exploratory Data Analysis (EDA)
- Data description
- Grouping by tag
- Comment length analysis
- Histogram visualization
- Distribution comparison by sentiment

### 3️⃣ Text Preprocessing
- Converted tags to lowercase
- Removed extra spaces
- Tokenized Tamil text using **VaaniNLP**
- Removed Tamil stopwords

### 4️⃣ Feature Engineering
Used:

```python
TfidfVectorizer(max_features=2500, min_df=2, max_df=0.8)
##  Feature Engineering

Converted Tamil text data into numerical vectors using:

`TfidfVectorizer(max_features=2500, min_df=2, max_df=0.8)`

This transforms textual data into machine-readable numerical format.

---

##  Train-Test Split

- 90% Training Data  
- 10% Testing Data  
- `random_state = 0` (for reproducibility)

---

##  Model Training

Used:

`RandomForestClassifier(n_estimators=200)`

The model was trained on TF-IDF features extracted from Tamil comments.

---

## Model Evaluation

The following metrics were used to evaluate performance:

- Classification Report
- Confusion Matrix
- Accuracy Score

These metrics measure precision, recall, F1-score, and overall classification accuracy.

---

##  Model Saving

Saved trained components using `pickle`:

- Trained model → `trained_model.sav`
- TF-IDF vectorizer → `vectorizer.sav`

This allows the model to be reused without retraining.

---

##  Model Deployment Testing

Loaded the saved model and vectorizer to predict sentiment for new Tamil text.

### Example Input:
"அருமையாக படம் எடுத்திருக்காங்க"


### Example Prediction Code:

```python
X_new = "அருமையாக படம் எடுத்திருக்காங்க"
X_vect = vectorizer_model.transform([X_new])
prediction = loaded_model.predict(X_vect)
print(prediction)



###⚙️ Installation

Install required packages:

pip install numpy pandas nltk scikit-learn matplotlib seaborn vaaniNLP
