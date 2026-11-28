Fake News Detection Using Machine Learning
A machine-learning project that classifies a submitted news article as Fake News or Real News using Natural Language Processing (NLP) and trained classification models.
Project Overview
The project processes news text, converts it into numerical features using TF-IDF, and uses machine-learning classifiers to predict the news category. A Gradio interface allows a user to paste a news article and view the model's prediction.
Objectives
- Classify news articles as fake or real.
- Explore the dataset through visualizations.
- Apply TF-IDF text vectorization.
- Train and compare multiple machine-learning algorithms.
- Evaluate models using accuracy, precision, recall, F1-score, confusion matrices, and ROC curves.
- Provide an interactive interface for testing news articles.
Technologies Used
- Python
- Google Colab / Jupyter Notebook
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Natural Language Processing (NLP)
- TF-IDF Vectorizer
- Gradio
Dataset Exploration
Fake and Real News Distribution
The chart compares the number of fake and real articles in the dataset.

News Article Length Distribution
This chart shows the distribution of article lengths, measured by number of characters, for the two label groups.

Distribution of News Subjects
This chart displays the number of articles across the subject categories present in the dataset.

Machine Learning Models
The notebook compares these classifiers:
1. Logistic Regression
2. Naive Bayes
3. Linear Support Vector Machine (Linear SVM)
4. Random Forest
Model Performance
The following values are copied from the model-comparison output in the notebook.
Model	Accuracy	Precision	Recall	F1 Score	Training Time (seconds)
Linear SVM	0.993095	0.990852	0.996461	0.993649	1.312705
Random Forest	0.989898	0.983946	0.997641	0.990746	25.300958
Logistic Regression	0.987340	0.983871	0.992923	0.988376	3.852991
Naive Bayes	0.951279	0.956244	0.953763	0.955002	0.278821


Best result in this comparison: Linear SVM achieved the highest F1-score (0.993649) and accuracy (0.993095) in the notebook's model-comparison table.
Results depend on the dataset, preprocessing, train/test split, and evaluation setup used in this experiment.

Confusion Matrix Comparison
Rows represent actual labels and columns represent predicted labels. The charts show correct and incorrect predictions for each classifier.

ROC Curve Comparison
The ROC curves compare the classifiers' ability to distinguish fake and real news. The AUC values displayed in the notebook are:
- Logistic Regression: 0.9990
- Naive Bayes: 0.9890
- Linear SVM: 0.9997
- Random Forest: 0.9994

Gradio Web Application
The project includes a Gradio interface where a user can:
1. Enter or paste a news article.
2. Click Submit to run the prediction.
3. View the result in the Detection Result area.
4. Click Clear to reset the input.

The interface displays the model's classification as Fake News or Real News. The prediction is an automated model output, not independent verification of the article.
Project Files
- FAKE_NEWS_DETECTION_USING_MACHINE_LEARNING.ipynb — notebook containing the workflow, analysis, model training, evaluation, and prediction code.
- fake_news_model.pkl — saved trained machine-learning model.
- tfidf_vectorizer.pkl — saved TF-IDF vectorizer used to transform text before prediction.
- README.md — project documentation.
- images/ — screenshots and result visualizations used in this README.
How to Run
Run the notebook
1. Open the .ipynb notebook in Google Colab or Jupyter Notebook.
2. Upload or mount the dataset files required by the notebook.
3. Run the cells in order, including preprocessing, vectorization, model training, and evaluation.
4. Run the Gradio application cell to launch the interface.
Use the saved model files
For inference outside the notebook, keep fake_news_model.pkl and tfidf_vectorizer.pkl in the same project directory and load both files in the prediction code. Transform the input text with the saved vectorizer before passing it to the model.
Limitations
- Predictions depend on the quality, coverage, and labeling of the training dataset.
- News topics, writing styles, and misinformation techniques can change over time.
- A high test-set score does not guarantee correct predictions on every new article.
- The application should be treated as an academic demonstration, not as a definitive fact-checking service.
Author
Name: Add your name here
Project: Fake News Detection Using Machine Learning
