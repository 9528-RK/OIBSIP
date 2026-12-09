# Retail Sales Exploratory Data Analysis (EDA)

## Oasis Infobyte Internship – Data Analytics

**Project:** Exploratory Data Analysis on Retail Sales Data  
**Intern:** Rohan Jayawant Kende  
**Internship Organization:** Oasis Infobyte  
**Track:** Data Analytics  
**Level:** Level 1  
**Task:** Task 1 – EDA on Retail Sales Data

---

## 1. Project Overview

This project performs Exploratory Data Analysis (EDA) on a retail sales dataset containing 1,000 transactions and 9 columns.

The main objective is to analyze retail sales performance, understand customer purchasing behavior, identify revenue trends, and generate actionable business insights using Python.

The analysis covers data inspection, data quality checks, descriptive statistics, monthly and quarterly sales trends, customer demographics, product category performance, correlation analysis, and business recommendations.

## 2. Project Objectives

- Understand the structure and characteristics of retail sales data.
- Identify missing values, duplicate records, and data inconsistencies.
- Analyze monthly and quarterly sales trends.
- Study customer demographics by age and gender.
- Evaluate revenue and transaction performance across product categories.
- Examine relationships between numerical variables.
- Generate actionable recommendations for business improvement.

## 3. Dataset Information

**Dataset:** Retail Sales Dataset  
**Source:** Kaggle – Mohammad Talib

Dataset link:
https://www.kaggle.com/datasets/mohammadtalib786/retail-sales-dataset

Dataset dimensions:
- Total records: 1,000
- Total columns: 9
- Missing values: 0

### Dataset Features

| Column | Description |
|---|---|
| Transaction ID | Unique transaction identifier |
| Date | Transaction date |
| Customer ID | Customer identifier |
| Gender | Customer gender |
| Age | Customer age |
| Product Category | Category of purchased product |
| Quantity | Number of units purchased |
| Price per Unit | Price of one unit |
| Total Amount | Total transaction amount |

## 4. Technologies and Libraries

**Programming Language:** Python

**Tools:**
- Visual Studio Code
- Jupyter Notebook

**Python Libraries:**
- Pandas – Data manipulation and analysis
- NumPy – Numerical operations
- Matplotlib – Data visualization
- Seaborn – Statistical visualization
- OpenPyXL – Spreadsheet file support

## 5. Project Structure

```text
DataAnalytics-L1-EDARetailSales/
│
├── dataset/
│   └── retail_sales.csv
│
├── output/
│   ├── cleaned_retail_sales.csv
│   ├── gender_analysis.csv
│   ├── age_group_analysis.csv
│   ├── category_analysis.csv
│   ├── monthly_sales.csv
│   ├── quarterly_sales.csv
│   └── correlation_matrix.csv
│
├── screenshots/
│
├── Retail_Sales_EDA.ipynb
├── README.md
└── .gitignore
```

## 6. Data Inspection and Cleaning

The following data quality checks were performed:

- Dataset shape and column inspection.
- Data type verification.
- Missing value analysis.
- Duplicate record detection.
- Date conversion into datetime format.
- Gender and product category validation.
- Detection of zero and negative numerical values.
- Verification of transaction amount consistency.

### Data Quality Results

| Check | Result |
|---|---:|
| Total records | 1,000 |
| Duplicate records | 0 |
| Missing values | 0 |
| Invalid dates | 0 |
| Non-positive numerical values | 0 |
| Inconsistent transaction amounts | 0 |

The dataset passed all the performed quality checks. No record deletion or missing-value imputation was required.

## 7. Exploratory Data Analysis

### A. Descriptive Statistics

| Metric | Result |
|---|---:|
| Average customer age | 41.39 |
| Average quantity | 2.51 |
| Average price per unit | 179.89 |
| Average transaction amount | 456.00 |
| Median transaction amount | 135.00 |
| Maximum transaction amount | 2,000 |

### B. Monthly Sales Analysis

Monthly sales were aggregated to understand changes in sales performance over time.

Key findings:
- May 2023 recorded the highest monthly sales of 53,150.
- September 2023 recorded sales of 23,620.
- October 2023 showed a recovery with sales of 46,580.
- December 2023 recorded sales of 44,690.
- January 2024 recorded only 1,530 and may represent an incomplete reporting period.

### C. Quarterly Sales Analysis

| Quarter | Total Sales |
|---|---:|
| 2023 Q1 | 108,500 |
| 2023 Q2 | 123,735 |
| 2023 Q3 | 96,045 |
| 2023 Q4 | 126,190 |
| 2024 Q1 | 1,530 |

Q4 2023 recorded the highest quarterly sales of 126,190.

### D. Customer Demographics Analysis

**Gender-wise Analysis**

| Gender | Transactions | Total Sales | Revenue Share |
|---|---:|---:|---:|
| Female | 510 | 232,840 | 51.06% |
| Male | 490 | 223,160 | 48.94% |

Female customers contributed slightly more revenue than male customers.

**Age Group Analysis**

| Age Group | Transactions | Total Sales |
|---|---:|---:|
| 18–25 | 169 | 84,550 |
| 26–35 | 205 | 98,480 |
| 36–45 | 202 | 91,870 |
| 46–55 | 229 | 100,690 |
| 56–65 | 195 | 80,410 |

Customers aged 46–55 recorded the highest transaction count and revenue.

### E. Product Category Analysis

| Category | Transactions | Total Revenue | Revenue Share |
|---|---:|---:|---:|
| Beauty | 307 | 143,515 | 31.47% |
| Clothing | 351 | 155,580 | 34.12% |
| Electronics | 342 | 156,905 | 34.41% |

Key findings:
- Electronics generated the highest total revenue.
- Clothing recorded the highest transaction count.
- Beauty recorded the highest average transaction value of 467.48.

### F. Correlation Analysis

The following correlation values were observed:

| Variable Relationship | Correlation |
|---|---:|
| Price per Unit – Total Amount | 0.85 |
| Quantity – Total Amount | 0.37 |
| Age – Total Amount | -0.06 |
| Age – Quantity | -0.02 |

Price per Unit showed a strong positive linear relationship with Total Amount, while Quantity showed a moderate positive relationship.

Correlation does not establish causation. The relationship with Total Amount is also partly expected because it is calculated from Quantity and Price per Unit.

## 8. Visualizations

The project includes the following visualizations:

1. Monthly Retail Sales Trend
2. Customer Distribution by Gender
3. Customer Age Distribution
4. Total Sales by Gender
5. Customer Transactions by Age Group
6. Total Revenue by Product Category
7. Transaction Distribution by Product Category
8. Correlation Heatmap
9. Average Transaction Value by Product Category

Screenshots of the visualizations can be found in the `screenshots/` folder.

## 9. Business Recommendations

1. **Inventory Optimization:** Maintain adequate inventory for Electronics due to its highest revenue contribution.
2. **Customer Targeting:** Develop targeted marketing campaigns for customers aged 46–55.
3. **Category Promotion:** Promote Beauty products to build on their higher average transaction value.
4. **Sales Improvement:** Investigate the September 2023 sales decline.
5. **Customer Engagement:** Design promotional strategies based on customer age and gender segments.
6. **Revenue Growth:** Explore product bundles and quantity-based offers to encourage larger purchases.

## 10. Project Limitations

- The dataset does not include individual product names or product IDs, so individual product rankings cannot be calculated.
- The dataset contains only 1,000 transactions.
- January 2024 appears to be an incomplete reporting period.
- Correlation analysis identifies linear associations and does not establish causal relationships.

## 11. Conclusion

This project demonstrates the use of Python-based exploratory data analysis to understand retail sales performance and customer purchasing patterns.

Through statistical analysis and visualization, the project identifies important revenue trends, customer segments, product category performance, and relationships between numerical variables.

The findings can support data-driven decisions related to inventory management, customer targeting, marketing strategies, and revenue improvement.

---

## Acknowledgement

I would like to thank **Oasis Infobyte** for providing the opportunity to work on this Data Analytics internship project.

**Project completed by:** Rohan Jayawant Kende

**Internship:** Oasis Infobyte – Data Analytics
