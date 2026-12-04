# SMS Spam Detection Using Machine Learning

## Project Overview

This project uses Machine Learning and Natural Language Processing (NLP) to identify whether an SMS message is Spam or Ham (legitimate).

The model uses TF-IDF for text feature extraction and the Multinomial Naive Bayes algorithm for classification.

## Project Objectives

- Load and explore a labelled SMS spam dataset.
- Clean and preprocess text messages.
- Convert text into numerical features using TF-IDF.
- Train a Naive Bayes classification model.
- Evaluate model performance using accuracy, precision, recall, and F1-score.
- Save the trained machine learning pipeline for future predictions.

## Dataset

The project uses the SMS Spam Collection Dataset from the UCI Machine Learning Repository.

Dataset: https://archive.ics.uci.edu/dataset/228/sms+spam+collection

The dataset contains SMS messages labelled as:
- Ham: Legitimate messages.
- Spam: Unwanted or fraudulent messages.

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Regular Expressions (RE)
- Joblib

## Machine Learning Workflow

1. Dataset loading and exploration.
2. Text cleaning and preprocessing.
3. TF-IDF feature extraction.
4. Training and testing data splitting.
5. Multinomial Naive Bayes model training.
6. Model evaluation.
7. Pipeline creation and model serialization.
8. Testing with new SMS messages.

## Model Evaluation

The model is evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

Actual evaluation results can be added here after running the final pipeline.

## Project Files

- `Spam_Detection_Project.ipynb` — Complete project notebook.
- `spam_detection_model.pkl` — Saved machine learning pipeline.
- `requirements.txt` — Required Python libraries.

## How to Run the Project

1. Clone or download this repository.
2. Install the
