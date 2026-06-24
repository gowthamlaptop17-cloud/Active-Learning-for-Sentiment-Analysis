# Active Learning for Sentiment Analysis

## Overview

This project presents a comparative study of Active Learning strategies for binary sentiment classification using the IMDB Large Movie Review Dataset. The goal is to minimize labeling effort while maintaining high predictive performance by intelligently selecting the most informative samples for annotation.

The project leverages Sentence-BERT (SBERT) embeddings for semantic feature extraction and Logistic Regression as the classification model. Multiple Active Learning query strategies are implemented and evaluated.

---

## Features

- Pool-Based Active Learning Framework
- SBERT Embedding Generation (all-MiniLM-L6-v2)
- Logistic Regression Classifier
- Entropy Sampling
- Margin Sampling
- Least Confidence Sampling
- K-Center Greedy Diversity Sampling
- Hybrid Uncertainty + Diversity Sampling
- Performance Evaluation using:
  - Accuracy
  - F1 Score
  - AUC-ROC
- Comparative Visualization of Learning Curves

---

## Dataset

**IMDB Large Movie Review Dataset**

- 50,000 Movie Reviews
- Balanced Sentiment Classes
- Binary Classification
- Positive vs Negative Reviews

Dataset Link:
[Kaggle Dataset Link]

---

## Methodology

### Feature Extraction

- Sentence-BERT (SBERT)
- Model: `all-MiniLM-L6-v2`
- 384-dimensional dense embeddings

### Classification Model

- Logistic Regression
- Probabilistic predictions used for uncertainty estimation

### Active Learning Pipeline

1. Initialize small labeled dataset
2. Train classifier
3. Predict on unlabeled pool
4. Select informative samples
5. Query labels
6. Update labeled pool
7. Retrain model
8. Repeat for multiple rounds

---

## Query Strategies Implemented

### 1. Entropy Sampling
Selects samples with maximum prediction entropy.

### 2. Margin Sampling
Selects samples with the smallest difference between class probabilities.

### 3. Least Confidence Sampling
Selects samples where the classifier is least confident.

### 4. K-Center Greedy
Diversity-based strategy that maximizes feature-space coverage.

### 5. Hybrid Strategy
Combines uncertainty sampling with diversity sampling.

---

## Results

| Strategy | Accuracy | F1 Score | AUC |
|-----------|-----------|-----------|-----------|
| Entropy | 0.7974 | 0.7966 | 0.8810 |
| Margin | 0.7974 | 0.7966 | 0.8810 |
| Least Confidence | 0.7974 | 0.7966 | 0.8810 |
| Hybrid | 0.7919 | 0.7863 | 0.8760 |
| Random | 0.7928 | 0.7939 | 0.8753 |
| K-Center | 0.7667 | 0.7748 | 0.8496 |

### Key Findings

- Uncertainty Sampling achieved the highest performance.
- Entropy Sampling reached an AUC of 0.881.
- Diversity-only methods suffered from outlier selection in high-dimensional embedding spaces.
- SBERT embeddings significantly improved cold-start performance.

---

## Technologies Used

- Python
- Scikit-Learn
- Sentence Transformers
- NumPy
- Pandas
- Matplotlib
- Kaggle
- Google Colab

---

## Repository Structure

```text
├── Active_Learning.ipynb
├── Project_Report.pdf
├── requirements.txt
├── README.md
└── results/
    ├── accuracy_curve.png
    ├── f1_curve.png
    └── auc_curve.png
```

## Installation

```bash
git clone https://github.com/your-username/Active-Learning-for-Sentiment-Analysis.git

cd Active-Learning-for-Sentiment-Analysis

pip install -r requirements.txt
```

## Running the Project

Open the notebook:

```bash
jupyter notebook Active_Learning.ipynb
```

or run directly on Google Colab.

---

## Project Report

Detailed theoretical analysis and experimental results are available in:

```text
Project_Report.pdf
```

---

## Colab Notebook

Google Colab Notebook:

```text
[Paste Colab Link Here]
```

---

## Future Improvements

- Deep Active Learning with Transformers
- Bayesian Active Learning
- Query-by-Committee Approaches
- Multi-Class Sentiment Classification
- Human-in-the-Loop Annotation Pipeline

---

## Author

**Metla Gowtham Venkata Mahesh**

B.Tech in Artificial Intelligence  
Indian Institute of Technology Kharagpur
