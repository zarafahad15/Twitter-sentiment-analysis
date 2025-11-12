# Twitter-sentiment-analysis
Overview

This project applies Natural Language Processing (NLP) and Machine Learning techniques to classify tweets into three sentiment categories: Positive, Negative, or Neutral. It demonstrates intermediate-level ML proficiency in text preprocessing, feature engineering, model building, and evaluation.

⸻

Objectives
	•	Clean and preprocess real-world social media text data.
	•	Build a sentiment classifier using TF-IDF vectorization and Logistic Regression.
	•	Evaluate the model’s performance on unseen data.
	•	(Optional) Deploy the model via a Streamlit web application.

⸻

Dataset
	•	Source: Publicly available Twitter Sentiment datasets (e.g., Kaggle).
	•	Format: CSV file with the following structure:

tweet	label
I love this product, it’s amazing!	Positive
Worst experience ever.	Negative
It’s okay, not too bad.	Neutral


⸻

Technologies Used
	•	Programming Language: Python
	•	Core Libraries:
	•	pandas, numpy – data manipulation
	•	scikit-learn – ML model and evaluation
	•	nltk – NLP preprocessing (stopwords, stemming)
	•	matplotlib, seaborn, wordcloud – data visualization
	•	streamlit – optional web deployment

⸻

Project Structure

Twitter-Sentiment-Analysis/
│
├── main.py                 # Core ML pipeline
├── sentiment_app.py        # Streamlit web app (optional)
├── tweets.csv              # Dataset file
├── requirements.txt        # Python dependencies
└── README.md               # Documentation


⸻

Implementation Steps

1. Data Loading

Load the dataset using Pandas and inspect structure, missing values, and label distribution.

2. Text Preprocessing
	•	Convert text to lowercase.
	•	Remove URLs, mentions, hashtags, punctuation, and numbers.
	•	Remove stopwords and apply stemming using PorterStemmer.

3. Feature Engineering
	•	Transform text data into numerical vectors using TF-IDF with a vocabulary size of 5,000.

4. Model Building
	•	Train a Logistic Regression model to classify sentiment categories.
	•	Evaluate accuracy, precision, recall, and F1-score.

5. Model Evaluation
	•	Display confusion matrix and classification report.
	•	Achieve accuracy typically between 80%–90% on test data.

6. Custom Prediction
	•	Accept custom input text and predict its sentiment.

⸻

Example Code Execution

python main.py

Example Output:

Accuracy: 0.87

Classification Report:
              precision    recall  f1-score   support
Negative        0.85       0.84      0.84        500
Neutral         0.82       0.80      0.81        300
Positive        0.90       0.91      0.90        700


⸻

Optional Web App

A simple Streamlit interface is provided for user input and live sentiment prediction.

To run:

streamlit run sentiment_app.py


⸻

Installation

1. Clone Repository

git clone https://github.com/yourusername/twitter-sentiment-analysis.git
cd twitter-sentiment-analysis

2. Install Dependencies

pip install -r requirements.txt

3. Run Model

python main.py


⸻

Key Learnings
	•	Handling and cleaning real-world unstructured text data.
	•	Applying TF-IDF vectorization for NLP tasks.
	•	Building interpretable ML models for sentiment classification.
	•	Visualizing results and performance metrics.
	•	Integrating ML models into an interactive web application.

⸻

Future Improvements
	•	Use transformer-based models (BERT, RoBERTa) for improved accuracy.
	•	Add real-time Twitter API integration for live sentiment tracking.
	•	Deploy the application using Docker or a cloud platform (e.g., Streamlit Cloud, AWS).

⸻
