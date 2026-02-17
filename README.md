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
Converted text into numerical vectors.

5️⃣ Train-Test Split

90% Training Data

10% Testing Data

Random state = 0

6️⃣ Model Training

Used:

RandomForestClassifier(n_estimators=200)

7️⃣ Model Evaluation

Classification Report

Confusion Matrix

Accuracy Score

8️⃣ Model Saving

Saved:

Trained model (trained_model.sav)

TF-IDF vectorizer (vectorizer.sav)

Using pickle

9️⃣ Model Deployment Testing

Loaded saved model and predicted sentiment for new Tamil text:

Example:

"அருமையாக படம் எடுத்திருக்காங்க"

📊 Example Prediction
X_new = "அருமையாக படம் எடுத்திருக்காங்க"
prediction = loaded_model.predict(X_vect)
print(prediction)

⚙️ Installation

Install required packages:

pip install numpy pandas nltk scikit-learn matplotlib seaborn vaaniNLP

▶️ How to Run

Open in Google Colab

Upload dataset

Run cells sequentially

Model will train and evaluate

Saved .sav files will be generated

📈 Model Performance

Performance metrics printed:

Accuracy Score

Precision

Recall

F1 Score

Confusion Matrix

🚀 Future Improvements

Use Deep Learning (LSTM / BiLSTM)

Use BERT for Tamil

Deploy using Flask or FastAPI

Create Web UI

Add real-time API integration
