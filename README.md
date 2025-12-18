# 🛒 Retail Sales Performance Analysis & Customer Segmentation

## 1. Project Context

This project analyzes retail transaction data to understand sales performance, product demand, and customer behavior.

The dataset contains raw order-level records with inconsistencies in formatting, missing values, and revenue calculation issues.
The objective is to clean the data, analyze key performance patterns, and extract actionable business insights.

## 2. Business Objectives

- Understand overall sales performance and revenue distribution
- Identify top-performing products and categories
- Analyze customer behavior and purchasing patterns
- Segment customers using the RFM (Recency, Frequency, Monetary) framework


## 3. Business Questions

- How is revenue distributed over time?
- Which products and product categories drive the most revenue?
- How does sales performance vary across locations?
- Who are the most valuable customers?
- How can customers be segmented based on purchasing behavior?

## 4. Analytical Approach

The analysis follows a structured workflow:

- Clean and standardize raw transactional data
- Validate and correct revenue calculations
- Analyze revenue trends, product performance, and geographic distribution
- Segment customers using the RFM (Recency, Frequency, Monetary) model
- Visualize key patterns to support insights


## 5. Key Insights

### 5.1 Revenue Over Time

**Observation:**
- January 2025 generated approximately **11.58 million**, accounting for nearly **68% of total revenue**.
- Revenue dropped significantly after January and remained relatively stable at a much lower level in subsequent months.

**Insight:**
- Revenue is highly concentrated in a single month, suggesting potential **seasonal demand**, **bulk purchasing**, or **data imbalance**.
- January should be analyzed separately when evaluating long-term performance trends to avoid misleading conclusions.

![Revenue Over Time](Images/revenue_over_time.png)


### 5.2 Product Performance

**Observation:**

- Phones, Headphones, and Laptops generate the highest revenue, each exceeding 3 million.
- These products also show consistently high quantities sold, indicating strong and stable demand.
- Camera generates the lowest revenue and quantity among all products.

**Insight:**

- Top-performing products combine high demand and high revenue, making them core revenue drivers.
- Business performance relies heavily on a small set of products, increasing dependency risk.
- Lower-performing products such as Camera may require repositioning, bundling, or promotional support to improve contribution.

![Product Performance](Images/top_products.png)


### 5.3 Revenue by Category

**Observation:**
- Electronics account for more than 60% of total revenue, far exceeding other categories.
- Accessories contribute a meaningful secondary share, while Tech products generate minimal revenue.

**Insight:**
- Heavy reliance on Electronics increases business risk if demand declines.
- Accessories present cross-selling opportunities.

![Revenue by Category](Images/revenue_by_category.png)


### 5.4 Customer Segmentation (RFM)
Customers are segmented into Champions, Loyal Customers, Potential Loyalists, At Risk, and Hibernating groups.  
A small number of high-value customers generate a disproportionate share of total revenue, making retention a key business priority.

![Customer Segmentation](Images/rfm_segmentation.png)


## 6. Recommendations

- Analyze January sales separately to avoid skewing long-term performance trends.
- Prioritize inventory planning and promotions for core products with both high demand and high revenue impact.
- Leverage Accessories as cross-selling opportunities alongside top Electronics products.
- Improve data collection for customer location to enable more targeted regional strategies.
- Focus retention efforts on Champions and Loyal Customers, while developing re-engagement campaigns for At Risk and Hibernating segments.

## Files Included

- `retail_sales_analysis.ipynb` – Full analysis notebook
- `retail_sales_raw.csv` - Raw dataset
- `Images/` – Visualization assets used in this project
- `README.md` – Project overview and key insights


## Author

**Trinh Nguyen**

📧 Contact: ng.trinh3023@gmail.com

📍 GitHub: https://trinhnguyen-venus.github.io/