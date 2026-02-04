# Online Retail Revenue Analysis

## Project Overview
This project analyzes transactional data from a UK-based online retailer to
understand revenue trends, customer behavior, and geographic performance.

The analysis focuses on identifying high-value customers, revenue growth over
time, and repeat purchasing patterns.

## Key Questions Answered
- How does revenue change over time?
- Which customers contribute the most to total revenue?
- Do repeat customers generate more revenue than one-time buyers?
- Which countries generate the most revenue?
  
- ## Key Business Metrics

To ensure consistency and business relevance, the following metrics are used
throughout the analysis:

- **Total Revenue**: Sum of all transaction revenue calculated as Quantity × Unit Price.
- **Active Customers**: Number of unique customers who completed at least one purchase.
- **Repeat Customers**: Customers who made more than one transaction.
- **Average Revenue per Customer (ARPC)**: Total Revenue divided by Active Customers.

### Customer Revenue Concentration

The analysis shows that a small number of customers contribute a significant
portion of total revenue. This concentration highlights the importance of
retaining high-value customers while also reducing dependency risk by growing
the broader customer base.


## Tools Used
- Python
- Pandas
- NumPy
- Matplotlib / Seaborn
- Jupyter Notebook

## Key Insights
- Revenue generally increases over time.
- A small number of customers contribute a large percentage of total revenue.
- Repeat customers generate the majority of revenue.
- The United Kingdom generates the highest share of revenue.

- ## Business Recommendations

Based on the analysis, the following actions are recommended:

1. **Strengthen Customer Retention**
   - Repeat customers generate a large share of total revenue. Loyalty programs
     and personalized marketing should focus on these customers.

2. **Monitor High-Value Customers**
   - Since revenue is concentrated among top customers, proactive engagement
     can help reduce churn and revenue volatility.

3. **Plan Around Seasonality**
   - Revenue trends over time can guide inventory planning and promotional
     campaigns during peak periods.


## Dataset
This project uses the Online Retail dataset from the UCI Machine Learning
Repository.

Due to GitHub file size limits, the raw dataset is not included in this
repository.

Dataset source:
https://archive.ics.uci.edu/ml/datasets/online+retail

## Repository Structure

## How to Run
1. Download the dataset from the source link above.
2. Place it inside a `data/` folder.
3. Open the notebook in Jupyter.
4. Run all cells from top to bottom.
