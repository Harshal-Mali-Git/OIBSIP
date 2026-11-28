# Sentiment Analysis

**Oasis Infobyte SIP | Data Analytics | Level 1 - Task 4**

## Objective
Classify customer review text as positive, negative or neutral, and explain what the results mean for a business.

## Files
- `sentiment_analysis.ipynb` - full notebook
- `sentiment_sample.csv` - small practice dataset (columns: `text`, `sentiment`)

## Method
1. Load data, check class distribution, bar chart
2. Text preprocessing: lowercase, remove punctuation, tokenise, remove stopwords, stemming (NLTK)
3. TF-IDF feature extraction (explained in the notebook)
4. Train/test split 80/20 (stratified)
5. Models: Multinomial Naive Bayes and Logistic Regression
6. Evaluation: accuracy, precision, recall, F1, confusion matrix
7. Word clouds per sentiment
8. Error analysis of 5 misclassified reviews
9. Conclusion and real-world uses

## Use a real dataset
Download a Kaggle dataset (e.g. Twitter Sentiment Analysis, Amazon Product Reviews), rename its text and label columns to `text` and `sentiment`, and change the file name in step 1.

## Run
```
pip install pandas numpy matplotlib seaborn scikit-learn nltk wordcloud jupyter
jupyter notebook sentiment_analysis.ipynb
```
