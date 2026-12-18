# Credit Card Fraud Detection

## Project Overview
This project focuses on detecting fraudulent credit card transactions using basic machine learning models. The main goal is to understand how different machine learning algorithms work, compare their performance, and identify which model is more suitable for detecting fraudulent transactions.

Rather than focusing on complex algorithms, this project emphasizes learning the fundamentals of machine learning, model training, evaluation, and performance comparison.

## Project Objectives
- Understand the fundamentals of machine learning models.
- Analyze credit card transaction data.
- Perform data preprocessing and handle missing values.
- Apply feature scaling and prepare data for model training.
- Train and compare basic machine learning models.
- Evaluate model performance using appropriate evaluation metrics.
- Identify which model performs better in detecting fraudulent transactions.

## Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Streamlit

## Machine Learning Models
- Linear Support Vector Machine (Linear SVM)
- Linear Regression (used for comparison)

## Project Workflow
1. Data collection and loading
2. Exploratory Data Analysis (EDA)
3. Data preprocessing
4. Feature scaling
5. Basic machine learning model implementation
6. Model training and testing
7. Performance evaluation and comparison
8. Fraud detection using the Streamlit application

## Model Evaluation
The models are evaluated using:
- Accuracy
- Balanced Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

The focus is on understanding how each evaluation metric helps assess model performance, especially when dealing with imbalanced datasets.

## Project Files
- `credit_card_fraud.ipynb` – Notebook containing data analysis, preprocessing, model training, and evaluation.
- `app.py` – Streamlit application for fraud prediction.
- `fraud_detection_model.pkl` – Saved trained model.
- `requirements.txt` – Required Python libraries.

## How to Run the Project

Install the required libraries:

```bash
pip install -r requirements.txt
```

Run the Streamlit application:

```bash
streamlit run app.py
```

## Learning Focus
The primary learning objective of this project is to gain practical experience with basic machine learning algorithms, understand how they perform on an imbalanced dataset, and compare their results to determine which model is more effective for this fraud detection task.

## Disclaimer
This project is developed for educational and academic purposes. Predictions are based on the trained machine learning model and should not be treated as a guarantee of fraud detection.
