# 📧 Email Spam Classifier

![Python](https://img.shields.io/badge/Python-3.x-blue.svg)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)
![Scikit-Learn](https://img.shields.io/badge/scikit--learn-Machine%20Learning-orange)

## 📝 Project Description
In the age of digital communication, spam emails pose a serious threat by flooding inboxes with irrelevant or malicious content. This project is a Machine Learning-based Email Spam Classifier that automatically distinguishes between spam and non-spam (ham) messages using Natural Language Processing (NLP).

The system is trained on a labeled dataset of texts using supervised learning algorithms. It successfully recognizes common patterns in spam messages—such as specific keywords, urgency markers, and formatting styles—enabling highly accurate predictions for new, unseen messages.

## ✨ Features
* **High-Precision Classification:** Detects whether a message is spam or legitimate (ham) with a ~96% overall accuracy and 100% precision for spam detection.
* **NLP Pipeline:** Uses `NLTK` for robust text preprocessing (tokenization, stop-word removal, and stemming).
* **TF-IDF Vectorization:** Extracts meaningful numerical features from text data.
* **Interactive Batch Testing:** Includes a built-in script to test custom messages instantly.
* **Data Visualization:** Automatically generates a Word Cloud highlighting the most common spam-indicating keywords.

## 🛠️ Technologies Used
* **Language:** Python
* **Environment:** Jupyter Notebook / VS Code
* **Libraries:** * `scikit-learn` – Model training (Naive Bayes) and evaluation metrics
  * `pandas`, `NumPy` – Data manipulation and handling
  * `NLTK` – Natural Language Processing and text cleaning
  * `Matplotlib`, `WordCloud` – Data visualization
* **Dataset:** [Kaggle SMS Spam Collection Dataset](https://www.kaggle.com/datasets/uciml/sms-spam-collection-dataset)

## 📊 Results
The model was trained using a **Multinomial Naive Bayes** algorithm and evaluated on a 20% test split. 
* **Overall Accuracy:** 96.59%
* **Spam Precision:** 1.00 (Zero False Positives)
* **Spam Recall:** 0.75

## 🚀 How to Run the Project

**1. Clone the repository**
```bash
git clone [https://github.com/abi-shek-dev/Email-Spam-Classifier.git](https://github.com/YourUsername/Email-Spam-Classifier.git)
cd Email-Spam-Classifier