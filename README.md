# Diabetes-Risk-Prediction
# Diabetes Risk Prediction App

A simple machine learning web application that predicts the likelihood of diabetes using medical and diagnostic information.
The project is built with **Python**, **Streamlit**, and **Scikit-learn**, and is based on a comparative study of different Naive Bayes classifiers.
## Project Overview

This application allows users to enter basic health-related information such as glucose level, BMI, blood pressure, and age to estimate diabetes risk.
The goal of this project is to:

* Build a user-friendly diabetes prediction system
* Compare multiple Naive Bayes algorithms
* Select the best-performing model
* Deploy the final model as a web application

The final application uses **Gaussian Naive Bayes**, which achieved the highest accuracy on the dataset.

---

## Live Demo

Open the deployed Streamlit application here:

[https://diabetes-risk-prediction-ssrpdgzgynevqwdsgrrywm.streamlit.app/](https://diabetes-risk-prediction-ssrpdgzgynevqwdsgrrywm.streamlit.app/)

---

# Features

* Simple and interactive web interface
* Real-time diabetes risk prediction
* Machine learning-based classification
* Comparative analysis of Naive Bayes models
* Fast and lightweight deployment using Streamlit

---

# Machine Learning Methodology

This project compares three variants of the Naive Bayes algorithm:

| Model                   | Description                        | Accuracy   |
| ----------------------- | ---------------------------------- | ---------- |
| Gaussian Naive Bayes    | Best for continuous numerical data | **90.48%** |
| Bernoulli Naive Bayes   | Best for binary features           | ~88%       |
| Multinomial Naive Bayes | Best for count-based data          | ~76%       |

---

## Selected Model — Gaussian Naive Bayes

Gaussian Naive Bayes was selected because the dataset mainly contains continuous numerical features such as:

* Glucose
* BMI
* Blood Pressure
* Age
* Insulin Level

The model performed best overall with an accuracy of **90.48%**.

---

# Dataset Information

The dataset contains medical diagnostic measurements used to predict diabetes risk.

### Example Features

* Glucose Level
* BMI (Body Mass Index)
* Blood Pressure
* Insulin
* Skin Thickness
* Age
* Pregnancies

### Target Variable

| Value | Meaning     |
| ----- | ----------- |
| 0     | No Diabetes |
| 1     | Diabetes    |

---

# Project Workflow

```text id="l6q7x3"
Data Collection
      ↓
Data Cleaning & Preprocessing
      ↓
Exploratory Data Analysis (EDA)
      ↓
Model Training
      ↓
Model Comparison
      ↓
Best Model Selection
      ↓
Streamlit Web App Deployment
```

---

# Technologies Used

| Technology           | Purpose                   |
| -------------------- | ------------------------- |
| Python               | Core programming language |
| Streamlit            | Web application framework |
| Scikit-learn         | Machine learning models   |
| Pandas               | Data processing           |
| NumPy                | Numerical computation     |
| Matplotlib / Seaborn | Data visualisation        |
| Pickle               | Model saving and loading  |

---




## 3. Run the Streamlit Application

```bash id="9gcr07"
streamlit run app.py
```

---

# Project Structure

```bash id="p9eb5v"
Diabetes-Risk-Prediction/
│
├── app.py
├── train_model.py
├── analysis.ipynb
├── diabetes_model.pkl
├── diabetes_prediction_dataset.csv
├── requirements.txt
└── README.md
```

---

# File Description

| File                              | Purpose                                   |
| --------------------------------- | ----------------------------------------- |
| `app.py`                          | Main Streamlit web application            |
| `train_model.py`                  | Script for training the ML model          |
| `analysis.ipynb`                  | Exploratory data analysis and experiments |
| `diabetes_model.pkl`              | Saved GaussianNB trained model            |
| `diabetes_prediction_dataset.csv` | Dataset used for training                 |
| `requirements.txt`                | Required Python libraries                 |

---

# Model Evaluation

The model was evaluated using standard machine learning metrics:

* Accuracy
* Precision
* Recall
* F1-score

### Best Result

| Metric   | Score      |
| -------- | ---------- |
| Accuracy | **90.48%** |

---


# Future Improvements

Possible future enhancements include:

* Adding more machine learning models
* Using deep learning techniques
* Improving UI design
* Adding patient history tracking
* Deploying with cloud databases
* Creating a mobile-friendly interface

---

# Educational Purpose

This project is useful for learning:

* Machine learning basics
* Classification algorithms
* Naive Bayes models
* Streamlit deployment
* Data preprocessing
* Model evaluation

It is suitable for:

* Beginner ML projects
* University assignments
* Portfolio projects
* Healthcare AI demonstrations

---


# Acknowledgements

* Scikit-learn Documentation
* Streamlit Documentation
* Open-source machine learning community

---

# Final Note

This project demonstrates how machine learning can be used to build simple healthcare support systems that assist in early disease prediction using medical data.

