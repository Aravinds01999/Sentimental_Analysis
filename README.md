Emotion Classification in Text Samples
A machine learning project that classifies text comments into three emotion categories (anger, fear, and joy) using Natural Language Processing (NLP) and supervised classification models.
Dataset
File: nlp_dataset.csv
Size: 5,937 text comments
Target Classes: anger (2,000), joy (2,000), fear (1,937)
Project Workflow
Loading & Preprocessing:
Loaded the dataset with pandas and checked for missing values.
Lowercased text and stripped punctuation/special characters using regular expressions.
Tokenized comments into individual words and removed standard English stopwords while preserving negation words (not, no, never, etc.).
Feature Extraction:
Converted cleaned text into numerical feature vectors using TfidfVectorizer (max_features=5000, ngram_range=(1, 2)).
Model Development:
Split data into 80% training and 20% testing sets.
Trained and evaluated Multinomial Naive Bayes (MultinomialNB) and Support Vector Machine (LinearSVC).
Model Comparison:
Evaluated both models using Accuracy and Weighted F1-Score.
Results
Model
Accuracy
Weighted F1-Score
Multinomial Naive Bayes
91.16%
0.9116
Support Vector Machine (LinearSVC)
94.02%
0.9402

Conclusion: LinearSVC achieved the highest performance (94.02% accuracy) and is selected as the best model for this task.
