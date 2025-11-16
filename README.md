# Offensive Language Detection

Comparative evaluation of machine learning models for offensive language detection using the OLID (Offensive Language Identification Dataset).

## Overview

This solution implements and compares traditional machine learning approaches for binary classification of offensive language in social media posts (OFF vs NOT).

## Models

- Support Vector Machine (SVM)
- Random Forest
- Logistic Regression

## Feature Representations

- TF-IDF
- Word2Vec
- GloVe embeddings

## Dataset

Uses the OLID training dataset (Level A task) from SemEval 2019 Task 6.

## Requirements

Install dependencies:
```bash
pip install numpy pandas nltk sklearn gensim matplotlib seaborn imblearn scipy
```

## Usage

Open and run `offensive-language-detection-machine-learning.ipynb` in Jupyter Notebook.

