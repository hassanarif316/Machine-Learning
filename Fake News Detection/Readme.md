# Fake News Detection using LSTM and BERT

## Overview
This project implements a Fake News Detection system using both traditional deep learning and transformer-based approaches. It compares the performance of an LSTM model with a fine-tuned BERT model on real-world news datasets.

---

## Features
- Binary classification of news articles (Fake vs Real)
- Implementation of **LSTM (Deep Learning)** and **BERT (Transformer)**
- End-to-end NLP pipeline: preprocessing → training → evaluation
- Performance comparison using multiple metrics

---

## Dataset
- Dataset 1A (provided separately)
  - `True.csv` → Real news articles
  - `Fake.csv` → Fake news articles

### Data Preparation:
- Added labels:
  - Real → `1`
  - Fake → `0`
- Combined and shuffled dataset
- Performed stratified train-test split (80-20)

---

## Preprocessing
- Lowercasing text
- Removing URLs and special characters
- Stopword removal (for LSTM)
- No stemming or lemmatization (to preserve semantics)

> Note: Minimal preprocessing was applied for BERT as it uses contextual embeddings.

---

## 🧠 Models Used

### 🔹 LSTM Model
- Tokenization with vocabulary size = 20,000
- Sequence padding (max length = 300)
- Architecture:
  - Embedding Layer
  - LSTM Layer (128 units)
  - Dropout (0.5)
  - Dense Output (Sigmoid)

---

### 🔹 BERT Model
- Pretrained: `bert-base-uncased`
- Fine-tuned on dataset
- HuggingFace Trainer API used
- Minimal preprocessing applied

---

## 📊 Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

---

## 📈 Results

| Model | Accuracy |
|------|---------|
| LSTM | ~97.7% |
| BERT | ~99.9% |

> BERT outperformed LSTM due to better contextual understanding.

---

## ⏱️ Training Details
- Train-test split: 80-20
- Stratified sampling used
- BERT training optimized for available compute resources

---

## Technologies Used
- Python
- TensorFlow / Keras (LSTM)
- PyTorch (BERT)
- HuggingFace Transformers
- Scikit-learn
- NLTK

---

## Key Learnings
- Importance of preprocessing in NLP tasks
- Difference between sequential models (LSTM) and transformer models (BERT)
- Impact of contextual embeddings on classification performance
- Handling large datasets and training constraints

---

## 📌 Conclusion
The project demonstrates that transformer-based models like BERT significantly outperform traditional deep learning approaches like LSTM in NLP tasks due to their ability to capture contextual relationships in text.

---

## 👨‍💻 Author
**Hassan Arif**
