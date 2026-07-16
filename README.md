# 📧 Spam Detection using Machine Learning

A Machine Learning project that classifies SMS messages as **Spam** or **Ham (Not Spam)** using **Natural Language Processing (NLP)** and supervised learning algorithms. The project preprocesses raw text messages, converts them into numerical features using **CountVectorizer**, and trains multiple machine learning models to accurately identify spam messages.

---

## 🚀 Features

- 📩 Classifies SMS messages into **Spam** or **Ham**
- 🧹 Text preprocessing and cleaning
- 🔤 Feature extraction using **CountVectorizer**
- 🤖 Model training using:
  - Multinomial Naive Bayes
  - Logistic Regression
- 🔍 Hyperparameter tuning using **GridSearchCV**
- 📊 Performance evaluation using multiple metrics
- ⚡ Easy to understand implementation for NLP beginners

---

## 📂 Dataset

The project uses the **SMS Spam Collection Dataset**, containing thousands of labeled SMS messages.

| Column | Description |
|---------|-------------|
| **v1** | Label (`ham` / `spam`) |
| **v2** | SMS Message |

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Regular Expressions (re)
- Jupyter Notebook

---

## ⚙️ Project Workflow

```
Load Dataset
      │
      ▼
Data Cleaning
      │
      ▼
Label Encoding
      │
      ▼
Train-Test Split
      │
      ▼
CountVectorizer
      │
      ▼
Model Training
      │
      ▼
Hyperparameter Tuning
      │
      ▼
Prediction
      │
      ▼
Model Evaluation
```

---

# 🔤 CountVectorizer vs One-Hot Encoding

Before training a machine learning model, text data must be converted into numerical features.

There are multiple techniques for doing this, but this project uses **CountVectorizer** because it retains more useful information for text classification.

| Feature | One-Hot Encoding | CountVectorizer |
|---------|------------------|-----------------|
| Representation | Presence (0 or 1) | Frequency of words |
| Captures Word Frequency | ❌ No | ✅ Yes |
| Information Retained | Only whether a word exists | Presence + Count |
| Best Used For | Categorical Features | NLP/Text Classification |
| Used in this Project | ❌ No | ✅ Yes |

### Example

Suppose we have two SMS messages:

```
Message 1:
Win money now

Message 2:
Win win money
```

Vocabulary:

```
["money", "now", "win"]
```

### One-Hot Encoding

| Message | money | now | win |
|---------|------:|----:|----:|
| Win money now | 1 | 1 | 1 |
| Win win money | 1 | 0 | 1 |

The model only knows whether a word is present.

---

### CountVectorizer

| Message | money | now | win |
|---------|------:|----:|----:|
| Win money now | 1 | 1 | 1 |
| Win win money | 1 | 0 | 2 |

The model also knows **how many times** each word appears.

For spam detection, repeated words like **FREE**, **WIN**, **OFFER**, **PRIZE**, **URGENT** often indicate spam messages. CountVectorizer preserves this information, making it a better choice for this project.

---

## 🤖 Machine Learning Models

### 1️⃣ Multinomial Naive Bayes

- Designed specifically for text classification.
- Fast and computationally efficient.
- Works exceptionally well with CountVectorizer.
- Uses Laplace Smoothing (`alpha = 0.1`).

---

### 2️⃣ Logistic Regression

- Linear classification algorithm.
- Uses L2 Regularization.
- Hyperparameters optimized using **GridSearchCV**.
- Performance compared with Naive Bayes.

---

## 📊 Evaluation Metrics

The models are evaluated using:

- ✅ Accuracy
- ✅ Precision
- ✅ Recall
- ✅ F1 Score
- ✅ Classification Report
- ✅ Confusion Matrix

---

## 📁 Project Structure

```
Spam-Detection/
│
├── spam.csv
├── spam_detection.ipynb
├── Spam_detection_Model_prac1.ipynb
├── README.md
└── requirements.txt
```

---

## ▶️ Installation

Clone the repository

```bash
git clone https://github.com/your-username/spam-detection.git
```

Move into the project directory

```bash
cd spam-detection
```

Install dependencies

```bash
pip install pandas numpy scikit-learn
```

Launch Jupyter Notebook

```bash
jupyter notebook
```

Open

```
spam_detection.ipynb
```

Run all cells.

---

## 📈 Results

The trained models successfully classify SMS messages into **Spam** and **Ham** with high accuracy.

Performance is evaluated using:

- Classification Report
- Confusion Matrix
- Accuracy Score
- Precision
- Recall
- F1 Score

---

## 💡 Future Improvements

- TF-IDF Vectorization
- Word Embeddings (Word2Vec / GloVe)
- Deep Learning using LSTM
- Transformer Models (BERT)
- Streamlit Web Application
- REST API Deployment using Flask/FastAPI

---

## 🎯 Learning Outcomes

This project demonstrates:

- Natural Language Processing (NLP)
- Text Cleaning
- Feature Engineering
- CountVectorizer
- Machine Learning Classification
- Hyperparameter Tuning
- Model Comparison
- Performance Evaluation

---

## 👨‍💻 Author

**Akshat Gupta**

Computer Engineering Student | Machine Learning & AI Enthusiast

---

⭐ If you found this project useful, don't forget to **Star** the repository!