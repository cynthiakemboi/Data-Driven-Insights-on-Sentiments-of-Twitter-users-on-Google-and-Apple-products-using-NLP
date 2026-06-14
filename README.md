## A Data-Driven Insights on Sentiments of Twitter users on Google and Apple products using NLP

## Introduction
Social media platforms provide companies such as Apple and Google with immediate feedback about their products and services. Every day, customers share opinions, complaints, experiences, and recommendations online.

This project aims to develop a Natural Language Processing (NLP) model capable of automatically classifying tweets according to sentiment, allowing organizations to monitor public opinion at scale.

## Business Understanding

## Problem Statement
Apple and Google receive thousands of product-related tweets daily. Manually analyzing these tweets is time-consuming and inefficient.
  

## Objective
To use Natural Language Processing (NLP) and Machine Learning techniques to
- Analyze customer sentiment 
- Identify products receiving criticism 
- Generate actionable business insights
  
* Data Understanding

The dataset comes from CrowdFlower via data.world.It contains Tweets related to Apple and Google products, where human annotators labeled each Tweet according to its sentiment

Number of observations (rows): ~9,000+ Tweets and 3 columns

## Key Variables
- clean_text
- is_there_an_emotion_directed_at_a_brand_or_product


## Data Preparation — Cleaning

To ensure data quality and reliability:
- Duplicate records were removed  
- Column names were standardized for consistency  
- missing values were dropped
- Removed blank tweets
- Created tweet length feature
- Detected and examined outliers using the IQR method  

##  Exploratory Data Analysis (EDA)
* Univariate Analysis
Sentiment distribution
Tweet length distribution
*Bivariate Analysis
Sentiment vs Product
Sentiment vs Tweet Length

Visualizations were created using:

Matplotlib
Seaborn 

## Key Insights from EDA

![alt text](Brands.png.jpeg)
-
- the bar graph shows that the perception of the brands are not uniform 
![alt text](Sentiment.png.jpeg)   
-  from the graph we see that the dataset is likely imbalanced, with some classes (e.g., neutral or no emotion) dominating compared to positive or negative sentiment. This will affect model performance and may require resampling or class weighting later

## Text Preprocessing
Tweets were cleaned using NLP techniques:
-Converted text to lowercase
-Removed URLs
-Removed Twitter mentions (@username)
-Removed stop words

Models Developed

Three machine learning models were trained and optimized.

1. Logistic Regression

Strengths:

Fast training
Interpretable
Strong baseline model
2. Multinomial Naive Bayes

Strengths:

Efficient for text classification
Computationally inexpensive
3. Support Vector Machine (SVM)

Strengths:

Performs exceptionally well on high-dimensional text data
Often considered a benchmark model for sentiment analysis
Hyperparameter Tuning

Grid Search Cross Validation was used to optimize model performance.

Tuned Parameters
Logistic Regression
C values
Naive Bayes
Alpha values
SVM
C values

Optimization metric:

Weighted F1 Score

## Conclusion
The project successfully applied NLP, machine learning, and deep learning techniques to analyze Twitter sentiment regarding Apple and Google products. The results demonstrated that social media data can provide valuable business insights while predictive models can accurately classify customer sentiment at scale.

The sentiment distribution analysis revealed that a substantial proportion of tweets expressed either positive or neutral sentiments toward Apple and Google products, while negative tweets represented a smaller but significant share of the conversations.

The bivariate analysis showed that criticism was not evenly distributed across products. Certain products generated a disproportionately higher number of negative tweets compared to others. These products likely experienced issues related to functionality, user experience, performance, pricing, or customer expectations.

The machine learning and deep learning models demonstrated that tweet content contains sufficient information to predict sentiment with a high degree of accuracy and the LIME explanations also confirmed that the models relied on meaningful sentiment-bearing words rather than random patterns, increasing confidence in the model's predictions.

## Recommendation
Based on the findings of this analysis, the following recommendations are proposed:

1. Negative tweets provide a direct feedback regarding customer frustrations. Companies should engage with dissatisfied customers through support channels to resolve issues and improve customer experiences.

2. Products that generated the highest levels of negative sentiment should be investigated to identify the underlying causes of customer dissatisfaction. Product development teams should use these insights to guide enhancements and updates.

3. Organizations should deploy the developed sentiment analysis model to continuously monitor customer conversations on social media platforms

# Data-Driven-Insights-on-Sentiments-of-Twitter-users-on-Google-and-Apple-products-using-NLP
