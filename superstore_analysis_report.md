# Superstore Sales Analytics Report

## 1. Executive Summary
- **Overview:** This project analyzes 4 years of US Superstore retail data (9,994 order lines) to uncover sales trends, customer behaviors, and product profitability. The raw transactional data was normalized into a PostgreSQL database for advanced SQL analysis.
- **Key Highlights:** While revenue shows strong seasonal peaks (especially in Q4), overall profitability is significantly hampered by aggressive discounting. Over 18.7% of all order lines resulted in a loss, largely driven by discounts exceeding 20% on certain product categories like Furniture (specifically Tables and Bookcases).
- **Recommendations:** The primary strategic action is to cap discounts at 20% to prevent negative margins. Additionally, the company should reevaluate its strategy regarding low-margin furniture items and focus marketing efforts on retaining high-value repeat customers, particularly in the Corporate segment and the West region.

## 2. Introduction
- **Business Context:** The US Superstore is a retail business selling Furniture, Office Supplies, and Technology products across four major US regions.
- **Objective:** The goal is to identify profit drains, understand geographic and category performance, and evaluate customer segments to provide data-driven recommendations for improving overall margins.
- **Dataset Description:** The dataset is based on the Kaggle Superstore Dataset and contains 9,994 rows of transactional data, including details like Order Date, Ship Mode, Customer Segment, Region, Category, Sub-Category, Sales, Quantity, Discount, and Profit.

## 3. Data Architecture & Methodology
- **Data Pipeline:** Raw CSV data was cleaned using Python (Pandas). Dates were converted, postal codes fixed, and derived columns like `days_to_ship`, `order_year`, `profit_margin`, and `is_unprofitable` were added.
- **Database Schema:** Data was normalized into a 3rd Normal Form (3NF) PostgreSQL database comprising one fact table (`orders`) and three dimension tables (`customers`, `products`, `locations`).
- **Tech Stack:** Python (Pandas), PostgreSQL 16, SQLAlchemy, Jupyter Notebooks, Matplotlib, and Seaborn.

## 4. Key Business Insights

### 4.1 Sales & Revenue Trends
- **Discount Erosion:** Discounts greater than 20% severely drain profit margins. Orders with a 50%+ discount consistently generate negative average profit margins.
- **Unprofitability Rate:** Approximately 18.7% of all order lines were unprofitable.
- **Regional Performance:** The West region generated the highest overall profits and average profit margins, while the Central region suffered from high discount rates, lowering its overall average margin.

### 4.2 Customer Segment Profiling
- **Segment Breakdown:** The Consumer segment is the largest (nearly 50% of volume), but Corporate and Home Office segments deliver higher Average Order Values (AOV).
- **Customer Retention:** Over 90% of the customer base are repeat buyers, indicating excellent retention metrics.
- **High-Value Contributors:** A select group of high-volume corporate accounts contributes a disproportionate share of the net profit.

### 4.3 Product Portfolio & Profitability
- **Top Profit Generators:** Technology products (Copiers, Phones, and Accessories) are the highest-margin items in the inventory.
- **Profit Drains:** Furniture generates strong revenue but very weak profit. Specifically, Tables and Bookcases are the largest profit-destroyers due to high shipping costs and aggressive discounting.
- **Discount Consistency:** Certain products are discounted on 100% of their orders, suggesting original list pricing is artificially inflated.

## 5. Visual Analytics

Below are the key analytical plots visualizing our findings:

### Monthly Revenue Trend
Revenue grows year-over-year with a distinct Q4 seasonal spike.
![Monthly Revenue Trend](reports/monthly_revenue_trend.png)

### Sales vs Profit by Category
Technology leads in both sales and profit, while Furniture incurs high sales but very thin, high-risk profit lines.
![Sales vs Profit by Category](reports/sales_vs_profit_by_category.png)

### Profit Margin by Sub-Category
Tables and Bookcases lose money on average, while Copiers, Paper, and Labels yield the highest margins.
![Profit Margin by Sub-Category](reports/profit_margin_by_sub-category.png)

### Profit Distribution
Most orders are profitable, but there is a meaningful loss-making tail caused by high discounts.
![Profit Distribution](reports/profit_distribution.png)

### Orders by Region
The West and East regions dominate order volume and overall profitability.
![Orders by Region](reports/orders_by_region.png)

## 6. Strategic Recommendations

- **Pricing & Discounts:** Enforce a strict maximum discount limit (e.g., 20%) to prevent negative margins. The data clearly shows that deep discounts are the primary cause of unprofitability.
- **Inventory & Merchandising:** Reevaluate the strategy for high-loss items like Tables and Bookcases. Consider raising base prices, renegotiating shipping costs, or dropping unprofitable sub-categories altogether if they don't serve as necessary loss leaders.
- **Marketing & Retention:** Focus on retaining the highly profitable Corporate and Home Office customers. Leverage the strong 90%+ repeat buyer rate by introducing loyalty programs or volume-based perks that do not compromise the 20% discount ceiling.

## 7. Conclusion & Next Steps
This analysis successfully highlights the hidden costs of aggressive discounting and pinpoints the exact product categories draining the Superstore's profits. By addressing the structural issue with discounts on Furniture and focusing on high-margin Technology products, the business can significantly improve its bottom line. Future steps should include predictive modeling to forecast seasonal demand peaks and customer churn analysis to maintain the excellent repeat-buyer rate.
