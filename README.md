# Fake News Detection Using Machine Learning

## Project Overview

This project aims to detect fake and real news articles using Machine Learning and Natural Language Processing (NLP).

The system uses TF-IDF vectorization and four machine learning algorithms to classify news articles. A Gradio-based web application allows users to enter news articles and receive predictions.

## Technologies Used

- Python
- Pandas and NumPy
- Scikit-learn
- Matplotlib and Seaborn
- TF-IDF Vectorizer
- Gradio
- Google Colab

## Machine Learning Models

1. Logistic Regression
2. Naive Bayes
3. Linear Support Vector Machine (SVM)
4. Random Forest

## Model Performance

| Model | Accuracy | F1 Score |
|---|---:|---:|
| Linear SVM | 99.31% | 0.9936 |
| Random Forest | 98.99% | 0.9907 |
| Logistic Regression | 98.73% | 0.9884 |
| Naive Bayes | 95.13% | 0.9550 |

Linear SVM achieved the highest F1 score among the evaluated models.

## Project Visualizations

### 1. Fake and Real News Distribution

![Fake and Real News Distribution](images/fake_real_distribution.png)

### 2. News Article Length Distribution

![Article Length Distribution](images/article_length_distribution.png)

### 3. Distribution of News Subjects

![News Subject Distribution](images/news_subject_distribution.png)

### 4. Confusion Matrices

![Confusion Matrices](images/confusion_matrices.png)

### 5. ROC Curve Comparison

![ROC Curve Comparison](images/roc_curve_comparison.png)

### 6. Gradio Web Application

![Gradio Application](images/gradio_app.png)

## Project Files

- `FAKE_NEWS_DETECTION_USING_MACHINE_LEARNING.ipynb` – Complete project implementation.
- `fake_news_model.pkl` – Trained machine learning model.
- `tfidf_vectorizer.pkl` – Saved TF-IDF vectorizer.
- `images/` – Project visualizations and application screenshot.

## How to Run

1. Download or clone this repository.
2. Install the required Python libraries.
3. Open the Jupyter Notebook in Google Colab.
4. Run the notebook cells.
5. Launch the Gradio application.
6. Enter a news article and click Submit to get a prediction.

## Conclusion

The project demonstrates how machine learning and NLP techniques can be used to classify news articles as fake or real. Among the tested models, Linear SVM achieved the best overall F1 score.

**Note:** Predictions are based on patterns learned from the training dataset and should not be treated as independent verification of news authenticity.

## Author
Name-Malaika Rahim
Project: Fake News Detection Using Machine Learning
