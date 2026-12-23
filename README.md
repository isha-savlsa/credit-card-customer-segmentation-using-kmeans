# Credit Card Customer Segmentation Using K-Means Clustering

## Project Overview

This project focuses on credit card customer segmentation using machine learning techniques. It uses credit card transaction and usage data to identify different groups of customers based on their spending habits, cash advance behaviour, credit limits, and payment patterns.

The K-Means Clustering algorithm is applied to divide customers into four different segments. Based on these segments, personalized marketing strategies and financial product recommendations are developed.

## Project Objectives

- Analyze credit card customer behaviour.
- Understand customer spending and payment patterns.
- Segment customers using machine learning.
- Identify different customer groups.
- Apply the K-Means Clustering algorithm.
- Determine the optimal number of clusters using the Elbow Method.
- Develop personalized marketing strategies.
- Recommend suitable credit card and financial products.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab / Jupyter Notebook

## Machine Learning Techniques Used

### 1. K-Means Clustering
K-Means is an unsupervised machine learning algorithm used to group customers based on similar financial behaviour and transaction patterns.

### 2. StandardScaler
Used to standardize numerical features before applying the clustering algorithm.

### 3. Elbow Method
Used to analyze Within-Cluster Sum of Squares (WCSS) and identify a suitable number of customer clusters.

## Dataset Features

The project uses the following credit card customer features:

- BALANCE
- PURCHASES
- CASH_ADVANCE
- CASH_ADVANCE_FREQUENCY
- PURCHASES_FREQUENCY
- CASH_ADVANCE_TRX
- CREDIT_LIMIT
- PAYMENTS
- TENURE

## Data Preprocessing

The following preprocessing steps are performed:

- Loading the credit card dataset.
- Selecting relevant customer features.
- Handling missing values by removing incomplete records from the clustering data.
- Applying feature scaling using StandardScaler.
- Preparing standardized data for K-Means clustering.

## Customer Segmentation

The K-Means algorithm is applied with four clusters to divide customers into different behavioural groups.

The project analyzes the average feature values of each cluster to understand customer characteristics.

## Personalized Marketing Strategies

Based on the four customer segments, the following marketing strategies are developed:

1. **High Spenders:** Offer premium credit cards and lifestyle benefits.

2. **Cash Advance Heavy Customers:** Offer personal loans and debt consolidation solutions.

3. **Low Activity Customers:** Use re-engagement campaigns and small credit offers.

4. **Transaction-Oriented Customers:** Offer cashback and reward-based credit cards.

## Data Visualization

The project uses the Elbow Method graph to understand the suitable number of clusters and analyzes cluster summaries to understand customer behaviour.

## Project Files

- `lab_2_2(1).py` – Python source code.
- `Lab_2_2(1).ipynb` – Jupyter Notebook containing the project implementation.
- `CC GENERAL (1)-selected-columns(1).csv` – Credit card customer dataset.

## Conclusion

This project demonstrates how machine learning can be used to understand credit card customer behaviour and divide customers into meaningful groups. By applying K-Means Clustering, financial institutions can better understand customer spending patterns and develop personalized marketing strategies, product recommendations, and customer engagement campaigns.

**Note:** This project is developed for educational and learning purposes.
