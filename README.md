# Flu Shot Learning: Predicting H1N1 and Seasonal Flu Vaccine Uptake

## Project Overview

This project uses machine learning to predict whether individuals received the H1N1 vaccine and the seasonal flu vaccine based on their demographic characteristics, opinions, and health-related behaviors.

The project is based on the Flu Shot Learning competition hosted by DrivenData.

## Problem Statement

Vaccination uptake is influenced by several factors, including public awareness, healthcare accessibility, personal opinions, and behavioral patterns.

The objective is to develop predictive models that identify individuals who are more likely to receive:

- H1N1 influenza vaccine
- Seasonal influenza vaccine

## Dataset

The dataset contains survey information from 26,707 respondents and 36 input features.

Four CSV files are used:

- Training features
- Training labels
- Test features
- Submission format

## Machine Learning Workflow

1. Data loading and exploration
2. Missing-value analysis and preprocessing
3. Categorical feature encoding
4. Feature scaling
5. Model development
6. Hyperparameter optimization
7. ROC-AUC evaluation
8. Prediction and submission generation

## Algorithms

### Traditional Machine Learning
- Logistic Regression
- Random Forest
- Support Vector Machine (RBF Kernel)

### Artificial Neural Networks
- Adam optimizer
- SGD optimizer
- RMSprop optimizer

## Hyperparameter Optimization

GridSearchCV is used to identify suitable hyperparameters for the RBF-based Support Vector Machine.

Neural network performance is compared using different optimization algorithms.

## Evaluation Metric

The primary evaluation metric is ROC-AUC (Receiver Operating Characteristic - Area Under the Curve).

The final competition score is calculated using the mean ROC-AUC across both vaccine prediction targets.

## Repository Structure

```text
flu-shot-learning/
│
├── notebooks/
│   ├── 01_data_understanding.ipynb
│   └── 02_model_training_and_evaluation.ipynb
│
├── README.md
├── LICENSE
└── .gitignore
```

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- TensorFlow / Keras
- Matplotlib
- Seaborn
- Google Colab

## Project Status

Model development and evaluation are in progress.

Final model performance and competition results will be added after successful experimentation.

## Acknowledgement

Dataset and problem statement: [DrivenData - Flu Shot Learning](https://www.drivendata.org/competitions/66/flu-shot-learning/)

