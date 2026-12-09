# MSCS 634 Project: Advanced Data Mining for Data-Driven Insights and Predictive Modeling

Name: Sandip Sitaula

Course: MSCS 634 - Advanced Big Data and Data Mining

Deliverable 4: Final Insights, Recommendations, and Presentation

## Dataset Summary

I used the Online Retail dataset from the UCI Machine Learning Repository (https://archive.ics.uci.edu/dataset/352/online+retail). It has 541,909 sales rows and 8 columns from a UK online gift store, from December 2010 to December 2011. Many of the customers are wholesalers.

I chose this dataset because it is real sales data with a date, a customer, a product and a price on every row. This made it possible to do every part of the project with one dataset: regression and classification on customers, clustering of customers, and association rules on shopping baskets.

After cleaning, it has 522,516 sales rows from 19,768 invoices and 4,333 known customers.

## Project Steps

1. Data cleaning: fixed text, removed duplicates, handled missing values, moved cancellations to their own table, removed non-product codes and staff notes, gave each product one name, and removed 22 big orders that were reversed later. I kept 96.4% of the rows.
2. EDA: looked at distributions, sales over time, days and hours, countries, products, basket size, and customer RFM features.
3. Feature engineering: built customer features from December 2010 to August 2011 (for example ActiveMonths, RecentSpend and log features), and used September to November 2011 as the target period. This time split avoids data leakage.
4. Regression: predicted how much each customer will spend in the next 3 months with Linear, Ridge, Lasso and Random Forest models, using 5-fold cross-validation.
5. Classification: predicted whether a customer will come back with a Decision Tree (tuned with GridSearchCV), k-NN and Naive Bayes.
6. Clustering: grouped customers with K-Means on log-scaled RFM features.
7. Association rules: found products bought together with FP-Growth.
8. Ethics: checked privacy, missing groups and fairness across countries.

## Major Findings

- Data: sales are seasonal with a Christmas peak from September to November. The UK makes 84.7% of revenue, and the top 10% of customers make 60.0% of revenue.
- Regression: Lasso was the best model (test R² 0.266, RMSE 2.827). Feature engineering raised R² from 0.206 to 0.263. R² is moderate because 44% of customers did not come back at all.
- Classification: k-NN (k = 71) was the best model (accuracy 0.683, F1 0.703, ROC AUC 0.738). Tuning fixed the overfitting of the Decision Tree and raised its ROC AUC from 0.589 to 0.716.
- The most important feature is ActiveMonths. Customers who bought in 3 or more months came back 83% of the time.
- Clustering: 4 segments (Best, Regular, New and Lost customers). Best customers are 16% of customers but bring in 64.5% of revenue.
- Association rules: 71 rules with lift from 4.8 to 26.8, mostly matching products like Regency teacups and Scandinavian Christmas decorations.
- Ethics: the data has no names or contact details. 25.1% of rows are guest orders that the customer models cannot use, and 90.1% of customers are from the UK. The best model works a little worse for non-UK customers, and it works almost the same without the country feature (F1 0.696 vs. 0.703).

## Recommendations

1. Keep the Best customers with a loyalty program, because they bring in most of the revenue.
2. Use the classification model to find customers who may not come back and send them a reminder or discount.
3. Help New customers make a second and third order with a welcome offer.
4. Use the association rules for "customers also bought" suggestions and product bundles.
5. Plan stock and marketing for the busy season from September to November.

## Challenges and How I Solved Them

- Messy data: cancellations, fees and reversed orders were mixed in with sales. I found and removed them step by step and kept a count for each step.
- Data leakage: I split the data by time so the features only use the past and the target only uses the future.
- Skewed data: I used log transforms and scaling for all models.
- Many zeros in the regression target: I explained this and turned it into a classification problem.
- Overfitting: I tuned the Decision Tree with GridSearchCV.
- Fairness: I checked results for UK and non-UK customers and tested the model without the country feature.


## Reference

Chen, D. (2015). Online Retail [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5BW33
