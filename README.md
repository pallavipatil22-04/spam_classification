 
# Spam Classification using NLP and BERT

##  Project Overview

This project aims to classify text messages as **Spam** or **Not Spam (Ham)** using Natural Language Processing (NLP) techniques.
Both traditional Machine Learning and advanced Deep Learning approaches are implemented and compared.

---

## Technologies Used

* Python
* NLTK (for text preprocessing)
* Scikit-learn (Naive Bayes model)
* Hugging Face Transformers (BERT)
* PyTorch

---

##  Methodology

### 1️. Data Preprocessing

* Converted text to lowercase
* Removed special characters
* Tokenization using NLTK
* Stopword removal
* Stemming

---

### 2️. Models Implemented

#### Naive Bayes (Baseline Model)

* Used TF-IDF for feature extraction
* Fast and simple model

#### BERT (Advanced Model)

* Used pretrained **bert-base-uncased**
* Fine-tuned for spam classification
* Captures contextual meaning of text

---

## Results

| Model       | Accuracy | Spam Recall |
| ----------- | -------- | ----------- |
| Naive Bayes | 96.8%    | 0.77        |
| BERT        | 99.28%   | 0.97        |

BERT significantly improved spam detection compared to Naive Bayes.

---

## Key Insights

* Traditional models rely on word frequency
* BERT understands context and sentence meaning
* Higher recall means fewer spam messages are missed

---

## How to Run

1. Open the notebook
2. Run all cells step by step
3. For faster execution, use **Google Colab with GPU**

---

## Note

* The trained BERT model is not uploaded due to large size
* You can train the model using the provided notebook

---

