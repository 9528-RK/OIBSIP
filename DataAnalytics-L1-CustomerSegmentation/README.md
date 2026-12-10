# Customer Segmentation Analysis Using RFM and K-Means

## Oasis Infobyte Data Analytics Internship

**Track:** Data Analytics  
**Level:** Level 1  
**Task:** Task 2 – Customer Segmentation Analysis

## 1. Project Overview

This project applies RFM (Recency, Frequency and Monetary) analysis and K-Means clustering to segment e-commerce customers based on their purchasing behaviour.

The objective is to identify distinct customer groups and develop targeted marketing strategies to improve customer engagement, retention and business revenue.

## 2. Dataset Information

- Dataset: Online Retail
- Source: UCI Machine Learning Repository
- Original Records: 541,909
- Original Columns: 8
- Cleaned Transactions: 392,692
- Unique Customers: 4,338

Dataset source: https://archive.ics.uci.edu/dataset/352/online+retail

## 3. Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## 4. Data Cleaning and Preprocessing

The following operations were performed:

1. Removed 5,268 duplicate records.
2. Removed transactions with missing CustomerID.
3. Excluded cancelled invoices.
4. Removed non-positive quantities.
5. Removed non-positive unit prices.
6. Retained missing product descriptions because they were not required for RFM analysis.
7. Calculated transaction revenue using Quantity multiplied by UnitPrice.

Final cleaned dataset: 392,692 transactions.

## 5. RFM Analysis

Three behavioural metrics were calculated:

- **Recency:** Days since the customer's last purchase.
- **Frequency:** Number of unique invoices per customer.
- **Monetary:** Total amount spent by the customer.

### RFM Summary

| Metric | Mean | Median |
|---|---:|---:|
| Recency | 92.54 days | 51 days |
| Frequency | 4.27 invoices | 2 invoices |
| Monetary | £2,048.69 | £668.57 |

Log transformation and StandardScaler were applied before clustering.

## 6. K-Means Clustering

The Elbow Method and Silhouette Score were used to evaluate the number of clusters.

The silhouette score was highest for K=2 (0.4328). However, K=4 (0.3375) was selected as a business-oriented candidate because it provided more detailed customer segments.

The four-cluster solution was used for the final customer profiles.

## 7. Customer Segmentation Results

| Segment | Customers | Percentage | Avg. Recency | Avg. Frequency | Avg. Monetary |
|---|---:|---:|---:|---:|---:|
| Champions | 713 | 16.44% | 12.17 | 13.75 | £8,088.02 |
| At-Risk / Dormant | 1,622 | 37.39% | 181.51 | 1.32 | £341.00 |
| Recent / New | 837 | 19.29% | 17.70 | 2.19 | £557.32 |
| Potential Loyal | 1,166 | 26.88% | 71.64 | 4.08 | £1,801.78 |

## 8. Business Insights and Recommendations

### Champions
Offer VIP rewards, exclusive discounts and loyalty benefits.

### At-Risk / Dormant Customers
Launch personalised win-back campaigns and re-engagement offers.

### Recent / New Customers
Encourage repeat purchases using second-purchase incentives and product recommendations.

### Potential Loyal Customers
Introduce loyalty programmes, cross-selling and personalised promotions.

## 9. Project Visualisations

The project includes:

- RFM distribution charts
- Elbow Method plot
- Recency vs Monetary cluster scatter plot
- Frequency vs Monetary cluster scatter plot
- Customer segment distribution chart

## 10. Project Structure

```text
DataAnalytics-L1-CustomerSegmentation/
├── dataset/
├── output/
│   ├── cluster_summary.csv
│   └── customer_segmentation.csv
├── screenshots/
├── Customer_Segmentation.ipynb
└── README.md
```

## 11. Final Conclusion

The project successfully segmented 4,338 e-commerce customers into four groups using RFM analysis and K-Means clustering.

The findings highlight a substantial dormant customer segment and a smaller high-value Champions segment. These insights can help businesses design targeted retention, reactivation and loyalty strategies.

**Project completed as part of the Oasis Infobyte Data Analytics Internship.**