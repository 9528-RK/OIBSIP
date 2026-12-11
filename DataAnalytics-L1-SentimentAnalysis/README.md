# Twitter Sentiment Analysis Using NLP and Machine Learning

## Oasis Infobyte Data Analytics Internship

**Track:** Data Analytics  
**Level:** Level 1  
**Task:** Sentiment Analysis

## 1. Project Overview

This project performs sentiment analysis on Twitter data using Natural Language Processing (NLP) and machine learning algorithms.

The objective is to classify tweets into three sentiment categories:

- Positive
- Negative
- Neutral

The project explores text preprocessing, TF-IDF feature extraction, machine learning classification and model evaluation.

## 2. Dataset Information

**Dataset:** Twitter Entity Sentiment Analysis

- Original records: 74,682
- Original columns: 4
- Missing tweet contents: 686
- Duplicate records: 2,700
- Cleaned records: 58,980
- Final sentiment classes: 3

Dataset source: https://www.kaggle.com/datasets/jp797498e/twitter-entity-sentiment-analysis

## 3. Technologies Used

- Python
- Pandas
- NumPy
- NLTK
- Scikit-learn
- Matplotlib
- Seaborn
- WordCloud
- Jupyter Notebook

## 4. Data Cleaning

The following operations were performed:

1. Assigned meaningful column names.
2. Removed missing tweet content.
3. Removed duplicate records.
4. Excluded the Irrelevant sentiment category.
5. Removed empty tweet content.
6. Reset the dataset index.

Final cleaned dataset: 58,980 tweets.

## 5. Text Preprocessing

The following NLP techniques were applied:

- Lowercase conversion
- URL removal
- Mention removal
- Hashtag symbol removal
- Punctuation and number removal
- Tokenisation
- Stopword removal
- Porter stemming

Important negation words were retained during the corrected preprocessing stage.

## 6. Exploratory Analysis

Sentiment distribution:

| Sentiment | Tweets | Percentage |
|---|---:|---:|
| Negative | 21,652 | 36.71% |
| Positive | 19,677 | 33.36% |
| Neutral | 17,651 | 29.93% |

WordCloud visualisations were created for all three sentiment categories.

## 7. Feature Extraction

TF-IDF (Term Frequency–Inverse Document Frequency) was used to transform text into numerical features.

Configuration:

- Maximum features: 10,000
- N-grams: Unigrams and Bigrams
- Minimum document frequency: 2
- Maximum document frequency: 95%

The vectoriser was fitted on training data only to avoid test-set vocabulary leakage.

## 8. Machine Learning Models

Two classification algorithms were evaluated:

1. Multinomial Naive Bayes
2. Logistic Regression

The dataset was divided into training and testing sets using an 80/20 stratified split.

## 9. Model Performance

Preliminary evaluation results:

| Model | Accuracy |
|---|---:|
| Naive Bayes | 74.22% |
| Logistic Regression | 78.87% |

Logistic Regression achieved the higher accuracy in the reported evaluation.

## 10. Model Evaluation

The project includes:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion matrices
- Misclassified tweet analysis

Five misclassified examples were examined to understand classification errors.

## 11. Project Structure

```text
DataAnalytics-L1-SentimentAnalysis/
├── dataset/
│   ├── twitter_training.csv
│   └── twitter_validation.csv
├── output/
│   ├── cleaned_twitter_data.csv
│   ├── preprocessed_twitter_data.csv
│   ├── model_comparison.csv
│   └── misclassified_tweets.csv
├── screenshots/
│   ├── sentiment_distribution_before.png
│   ├── positive_wordcloud.png
│   ├── negative_wordcloud.png
│   ├── neutral_wordcloud.png
│   └── final_confusion_matrices.png
├── Sentiment_Analysis.ipynb
└── README.md
```

## 12. Conclusion

This project demonstrates the application of Natural Language Processing and machine learning for analysing Twitter sentiment.

The preliminary results show that Logistic Regression performed better than Multinomial Naive Bayes on the selected test split.

The analysis demonstrates how social media text can be transformed into useful insights for understanding customer opinions, monitoring feedback and supporting business decisions.

