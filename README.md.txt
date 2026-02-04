# Online Retail Data Analysis (Python)

## Project Overview
This project analyzes over 500,000 transactional records from a global online retailer to uncover revenue trends, customer behavior, and geographic performance.

## Objectives
- Understand customer purchasing behavior
- Identify key revenue drivers
- Analyze revenue trends over time
- Evaluate customer retention and revenue concentration
- Examine geographic distribution of revenue

## Tools Used
- Python
- Pandas
- Matplotlib

## Data Cleaning Steps
- Converted invoice dates to datetime format
- Removed transactions without customer IDs
- Filtered out negative quantities and zero prices
- Created a revenue metric (Quantity × Unit Price)

## Key Insights
- Revenue generally increases over time
- Repeat customers generate the majority of total revenue
- The UK contributes the largest share of revenue
- Revenue shows moderate concentration among top customers

## Files in This Repository
- `notebooks/online_retail_analysis.ipynb` — Full analysis notebook
- `data/clean_online_retail.csv` — Cleaned dataset used for analysis

## Dataset

This project uses the Online Retail dataset containing transactional data
from a UK-based online retailer.

Due to GitHub file size limits, the raw dataset is not included in this
repository.

Dataset source:
https://archive.ics.uci.edu/ml/datasets/online+retail


## Conclusion
This analysis highlights strong customer retention as a key revenue driver while revealing geographic concentration risk. The findings can support data-driven decisions around retention strategy and market expansion.
