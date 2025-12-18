# 🛒 Retail Sales Performance Analysis & Customer Segmentation

## 1. Project Context

This project analyzes retail transaction data to understand sales performance, product demand, and customer value.

The dataset contains raw order-level records with inconsistent formatting and revenue calculation issues.
The analysis focuses on cleaning the data, identifying key performance patterns, and translating findings into practical business insights.

## 2. Business Objectives

- Understand overall sales performance and revenue distribution
- Identify top-performing products and categories
- Analyze customer behavior and purchasing patterns
- Segment customers using the RFM (Recency, Frequency, Monetary) framework


## 3. Business Questions

1. How is revenue distributed over time?
2. Which products and product categories drive the most revenue?
3. Is revenue concentrated in a small set of products or customers?
4. Who are the most valuable customers?
5. How can customers be segmented based on purchasing behavior?

## 4. Analytical Approach

TThe analysis follows a business-focused workflow:

- Clean and standardize raw transaction data
- Validate and correct revenue calculations
- Analyze revenue trends and product performance
- Evaluate category-level contribution
- Segment customers using the RFM (Recency, Frequency, Monetary) framework

The goal is to understand where performance comes from and where risks exist.


## 5. Key Insights

### 5.1 Revenue is highly concentrated in a single period

- January 2025 accounts for approximately **68% of total revenue**.
- Revenue drops sharply after January and remains relatively low in subsequent months.

**Insight:**

Revenue performance is heavily driven by a single period, suggesting **seasonality, bulk purchasing, or data imbalance**.
January should be evaluated separately when assessing long-term trends.

![Revenue Over Time](Images/revenue_over_time.png)


### 5.2 A small number of products drive most revenue

- Phones, Headphones, and Laptops generate the highest revenue and volume.
- Several products contribute minimally to total sales.

**Insight:**

The business depends heavily on a limited product set, increasing product concentration risk.

![Product Performance](Images/top_products.png)


### 5.3 Category-level imbalance increases dependency risk

- Electronics account for more than 60% of total revenue.
- Accessories provide a meaningful secondary contribution.
- Other categories play a minor role.

**Insight:**

Heavy reliance on a single category exposes the business to demand shocks, while Accessories offer cross-selling potential.

![Revenue by Category](Images/revenue_by_category.png)


### 5.4 Customer value is highly uneven

- A small group of customers generates a disproportionate share of revenue.
- RFM segmentation identifies clear groups such as Champions, Loyal, At Risk, and Hibernating customers.

**Insight:**

Customer retention should focus on high-value segments, while targeted actions are needed for disengaged customers.

![Customer Segmentation](Images/rfm_segmentation.png)


## 6. Recommendations

Based on the analysis:

- Separate January sales when evaluating long-term performance trends.
- Prioritize inventory and promotion for core revenue-driving products.
- Reduce dependency on Electronics by strengthening cross-category strategies.
- Focus retention efforts on high-value customer segments.
- Design re-engagement strategies for declining customer groups.

## Files Included

- `retail_sales_analysis.ipynb` – Full analysis notebook
- `retail_sales_raw.csv` - Raw dataset
- `Images/` – Visualization assets used in this project
- `README.md` – Project overview and key insights


## Author

**Trinh Nguyen**

📧 Contact: ng.trinh3023@gmail.com

📍 GitHub: https://trinhnguyen-venus.github.io/