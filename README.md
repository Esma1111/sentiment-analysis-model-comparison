Movie Review Sentiment Analysis & Model Comparison
Project Overview

This project focuses on binary sentiment classification of movie reviews using the Rotten Tomatoes dataset.

Text data is transformed into numerical sentence embeddings using the all-MiniLM-L6-v2 model from Sentence Transformers. Three different machine learning algorithms are then trained and compared to evaluate their performance in classifying reviews as positive or negative.

Dataset

    Source: Rotten Tomatoes Dataset
    Task: Binary Sentiment Classification
    Classes:
        0: Negative Review
        1: Positive Review



Embedding Model

The all-MiniLM-L6-v2 model is used to convert text reviews into dense numerical embeddings.

These embeddings are used as input features for the machine learning classifiers.
Machine Learning Models

Three classification algorithms are implemented:

    Logistic Regression
    Support Vector Machine (SVM)
    K-Nearest Neighbors (KNN)

Hyperparameter Optimization

GridSearchCV with 5-fold cross-validation is used to find suitable hyperparameters for each model.

The optimization process explores different configurations, including:

    Regularization strength (C)
    Kernel types and gamma values
    Number of neighbors (K)
    Distance metrics
    Class weights


Model Evaluation

Models are evaluated on the test dataset using the following metrics:

    Precision: How many predicted positive/negative classifications are correct.
    Recall: How many actual positive/negative samples are correctly identified.
    F1-Score: Harmonic mean of precision and recall.
    Support: Number of actual samples in each class.

The classification_report function from Scikit-learn is used to generate evaluation reports for both sentiment classes.



Technologies Used:

    Python
    Hugging Face Datasets
    Sentence Transformers
    Scikit-learn
    NumPy
    Joblib



Project Structure


sentiment-analysis-model-comparison/
│
├── models/
│   ├── best_logreg_model.pkl
│   ├── best_svc_model.pkl
│   └── best_knn_model.pkl
│
├── notebooks/
│   └── sentiment_analysis.ipynb
│
├── README.md
└── requirements.txt

