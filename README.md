# fake-job-posting-detection-ML-NLP
MSc Data Science Dissertation | Fake Job Posting Detection using NLP and Machine Learning

**Author:** Vinay Gawli  
**University:** University of Roehampton, London  
**Supervisor:** Dr. Hadis Rezaei

---

# Project Overview

Recruitment fraud has become an increasing concern as fraudulent job advertisements continue to target job seekers worldwide. Fake job postings often lead to financial scams, identity theft, and misuse of personal information.

This project presents a machine learning-based framework for detecting fake job advertisements using Natural Language Processing (NLP) techniques and supervised machine learning algorithms. The textual content of job advertisements is preprocessed and transformed into numerical representations using TF-IDF before being classified using multiple machine learning models.

The project compares the performance of Logistic Regression, Decision Tree, and Random Forest models to identify the most effective approach for fake job detection.

---

# Objectives

- Detect fake job advertisements automatically.
- Apply Natural Language Processing for text preprocessing.
- Transform textual information using TF-IDF.
- Train multiple supervised machine learning models.
- Compare model performance using multiple evaluation metrics.
- Improve recruitment security by assisting in fake job detection.

---

# Dataset

**Dataset Name**

Fake Job Posting Prediction Dataset (EMSCAD)

**Source**

https://www.kaggle.com/datasets/shivamb/real-or-fake-fake-jobposting-prediction

### Dataset Information

- Total Records: 17,880
- Genuine Job Posts: 17,014
- Fake Job Posts: 866

The dataset contains both textual and structured information, including:

- Job Title
- Company Profile
- Description
- Requirements
- Benefits
- Employment Type
- Required Experience
- Required Education
- Industry
- Function
- Salary Range
- Company Logo
- Screening Questions
- Fraudulent (Target Variable)

---

# Project Workflow

Dataset

↓

Data Cleaning

↓

Text Preprocessing

↓

TF-IDF Feature Extraction

↓

Train / Validation / Test Split

↓

Machine Learning Models

↓

Model Evaluation

↓

Performance Comparison

---

# Methodology

## 1. Data Preprocessing

The dataset was cleaned by:

- Removing missing values
- Lowercase conversion
- Removing punctuation
- Removing special characters
- Removing unnecessary white spaces
- Stop-word removal
- Text normalization

---

## 2. Feature Extraction

Textual features were converted into numerical vectors using:

**TF-IDF (Term Frequency – Inverse Document Frequency)**

TF-IDF assigns greater importance to informative words while reducing the influence of frequently occurring words.

---

## 3. Machine Learning Models

The following supervised machine learning algorithms were implemented:

- Logistic Regression
- Decision Tree
- Random Forest

---

## 4. Model Evaluation

Each model was evaluated using:

- Accuracy
- Balanced Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- PR-AUC
- Classification Report
- Confusion Matrix

Performance was analysed on:

- Training Dataset
- Validation Dataset
- Test Dataset

to identify overfitting, underfitting, and generalisation performance.

---

# Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn
- NLTK
- Matplotlib
- Seaborn

---

# Repository Structure

```
fake-job-posting-detection/

│
├── data/
│   └── fake_job_postings.csv
│
├── notebooks/
│   └── Fake_Job_Posting_Detection.ipynb
│
├── reports/
│   ├── MSc_Dissertation.pdf
│   └── Presentation.pdf
│
├── images/
│
├── results/
│
├── requirements.txt
│
├── LICENSE
│
└── README.md
```

---

# Installation

Clone the repository

```bash
git clone https://github.com/yourusername/fake-job-posting-detection.git
```

Navigate to the project directory

```bash
cd fake-job-posting-detection
```

Install dependencies

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook

```bash
jupyter notebook
```

Run

```
Fake_Job_Posting_Detection.ipynb
```

---

# Results

The implemented models were compared using multiple evaluation metrics.

Among the evaluated classifiers, **Logistic Regression** achieved the best overall performance for fake job posting detection due to its effectiveness with sparse TF-IDF feature vectors and strong generalisation capability.

---

# Future Work

Future improvements include:

- Hybrid NLP framework combining textual and structured features.
- Transformer-based models such as DistilBERT.
- Explainable AI (SHAP/LIME).
- Deep Learning models.
- Real-time fake job detection web application.
- Integration with online recruitment platforms.

---

# Dissertation

This repository accompanies my MSc Data Science dissertation submitted to the **University of Roehampton**.

**Project Title**

> Fake Job Posting Detection using Natural Language Processing and Machine Learning

---

# License

This project is developed for academic purposes as part of the MSc Data Science programme at the University of Roehampton.

---

# Contact

**Vinay Gawli**

MSc Data Science

University of Roehampton

LinkedIn:
https://www.linkedin.com/in/vinaygawli/

Email:
(Vinayukgawli@gmail.com)

---
