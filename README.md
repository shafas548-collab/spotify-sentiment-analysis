# 🎵 Spotify User Review Sentiment Analysis

## 📌 Overview

This project analyzes Indonesian user reviews of the Spotify application to understand customer sentiment and compare the performance of multiple machine learning models for sentiment classification.

The objective is to transform unstructured customer feedback into actionable insights that can support product improvement and user experience optimization.

---

## 🎯 Business Problem

Spotify receives thousands of user reviews containing valuable feedback about application performance, premium features, advertisements, playback quality, and user experience. Manual analysis is inefficient and difficult to scale.

This project aims to automatically classify user reviews into **Positive**, **Negative**, and **Neutral** sentiments to help stakeholders understand customer perception and identify improvement opportunities.

---

## 📊 Dataset

- Indonesian Spotify user reviews
- Three sentiment classes:
  - Positive
  - Negative
  - Neutral

---

## ⚙️ Methodology

### Data Preprocessing

- Text Cleaning
- Case Folding
- Tokenization
- Stopword Removal
- Stemming (Sastrawi)

### Feature Extraction

- Word2Vec
- Transformer Embedding (IndoBERT)

### Machine Learning Models

- Support Vector Machine (SVM)
- K-Nearest Neighbor (KNN)
- Naïve Bayes
- XGBoost
- IndoBERT

---

## 📈 Model Performance

| Model | Accuracy |
|--------|---------:|
| SVM | 73.86% |
| KNN | 75.82% |
| Naïve Bayes | 49.02% |
| XGBoost | 80.39% |
| **IndoBERT** | **84.31%** |

IndoBERT achieved the highest overall accuracy, outperforming traditional machine learning models in capturing contextual meaning from Indonesian text. :contentReference[oaicite:0]{index=0}

---

## 💡 Key Insights

- IndoBERT produced the best overall performance with **84.31% accuracy**. :contentReference[oaicite:1]{index=1}
- XGBoost was the strongest traditional machine learning model with **80.39% accuracy**. :contentReference[oaicite:2]{index=2}
- Most models classified **positive sentiment** effectively.
- **Neutral sentiment** remained challenging due to class imbalance across the dataset, leading to lower precision and recall for that class. :contentReference[oaicite:3]{index=3}

---

## 🛠️ Technologies

- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Hugging Face Transformers
- IndoBERT
- Sastrawi
- Matplotlib

---

## 📂 Repository Structure

```
spotify-sentiment-analysis/
│
├── notebook/
│   └── spotify_sentiment_analysis.ipynb
│
├── data/
│   └── dataset_sample.csv
│
├── images/
│   ├── workflow.png
│   ├── confusion_matrix_indobert.png
│   └── model_comparison.png
│
├── requirements.txt
└── README.md
```

---

## 🚀 Future Improvements

- Address class imbalance using resampling techniques or weighted loss functions.
- Experiment with additional transformer architectures.
- Deploy the model as an API or interactive web application.
- Build a real-time sentiment monitoring dashboard.

---

## 👤 Author

**Shafa Salsabila**

- LinkedIn: *(https://www.linkedin.com/in/shafa-salsa/)*
- Portfolio: *(https://shafasalsa.my.canva.site/portofolio-data-scientist)*
