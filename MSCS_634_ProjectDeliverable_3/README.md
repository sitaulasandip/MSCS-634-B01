# MSCS 634 Project - Deliverable 3: Classification, Clustering, and Pattern Mining

Name: Sandip Sitaula

Course: MSCS 634 - Advanced Big Data and Data Mining

## Dataset Summary

I used the clean Online Retail dataset from Deliverable 1 (UCI Machine Learning Repository, https://archive.ics.uci.edu/dataset/352/online+retail). It has sales from a UK online gift store from December 2010 to December 2011. After cleaning, it has 522,516 sales rows from 19,768 invoices and 4,333 known customers.



## Modeling Process

1. Made the same 12 customer features as Deliverable 2 (for example ActiveMonths, LogMonetary and LogRecentSpend) and a target of 1 if the customer came back.
2. Split the customers into 80% training and 20% test, with stratify to keep the same class balance.
3. Trained a default Decision Tree, then tuned it with GridSearchCV (5-fold CV, F1 score) over 112 combinations of max_depth, min_samples_leaf and criterion.
4. Chose k for k-NN with 5-fold cross-validation, and also trained Naive Bayes.
5. Compared the 4 models on the test set with accuracy, precision, recall, F1, confusion matrices and ROC curves.
6. Clustering: used K-Means on log-scaled Recency, Frequency and Monetary (RFM) for 4,333 customers. Chose k = 4 with the elbow method and the silhouette score.
7. Association rules: made a basket table (one row per invoice) with products in at least 1% of invoices, then used FP-Growth with a minimum support of 2% and a minimum confidence of 50%.

## Evaluation Results

Classification test set results:

- k-NN (k = 71): accuracy 0.683, F1 0.703, ROC AUC 0.738
- Decision Tree (tuned): accuracy 0.655, F1 0.680, ROC AUC 0.716
- Naive Bayes: accuracy 0.646, F1 0.619, ROC AUC 0.725
- Decision Tree (default): accuracy 0.597, F1 0.647, ROC AUC 0.589

The best model is k-NN. The best Decision Tree settings were max_depth = 4, min_samples_leaf = 50 and criterion = entropy (CV F1 0.713).

Clustering (silhouette score 0.338 for k = 4):

- Best customers (16% of customers): ordered recently, about 10 orders, median £3,719 spent, 64.5% of revenue.
- Regular customers (27%): about 4 orders, median £1,340 spent, 23.6% of revenue.
- New customers (19%): ordered recently but only about 2 orders so far, 5.3% of revenue.
- Lost customers (38%): last order about 6 months ago, usually 1 order, 6.6% of revenue.

Association rules: FP-Growth found 430 frequent itemsets and 71 rules from 19,013 baskets, with lift between 4.8 and 26.8.

## Key Insights

- Tuning fixed the overfitting of the Decision Tree. The default tree grew to depth 27 with 100% train accuracy but only 59.7% test accuracy. Tuning raised its ROC AUC from 0.589 to 0.716.
- The most important feature is ActiveMonths (the number of months a customer bought in). Customers who bought in 3 or more months came back 83% of the time.
- Naive Bayes had the highest precision (0.783) but missed many customers who came back (recall 0.512).
- Only 16% of customers (Best) bring in 64.5% of revenue, so keeping them is the most important.
- Most strong rules are between matching products. Wooden Star and Wooden Heart Christmas Scandinavian decorations are bought together (lift 26.8), and 90.5% of baskets with the pink and roses Regency teacups also have the green one.
- Real-world use: the store can use the classification model to send a reminder or discount to customers who are likely not to come back. It can give each cluster a different plan (a loyalty program for Best customers, a welcome offer for New customers and a win-back email for Lost customers). It can use the rules for "customers also bought" suggestions, product bundles and placing matching products next to each other.

## Challenges and How I Solved Them

- Overfitting: the default Decision Tree memorized the training data. I used GridSearchCV to limit the depth and leaf size, which made the tree simpler and better on new data.
- Choosing k for k-NN: the CV score kept rising very slowly up to k = 201. The curve was almost flat after k = 71, so I chose the smallest k within 0.005 of the best score, which is simpler.
- Scaling: k-NN and K-Means use distance, so I scaled the features. Without scaling, Monetary would dominate.
- Skewed data: RFM values are very skewed, so I took the log before clustering.
- Choosing the number of clusters: the elbow was not sharp and k = 2 had the best silhouette score, but 2 groups were too simple. I chose k = 4 because its silhouette score was almost the same as k = 3 and the groups were more useful.
- Large basket table: there are 3,772 products, which makes a very big table. I only kept products in at least 1% of invoices (830 products).
- Rule order: FP-Growth does not always return rules in the same order, so I sorted the rules by lift and confidence to get the same output every time.

## Reference

Chen, D. (2015). Online Retail [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5BW33
