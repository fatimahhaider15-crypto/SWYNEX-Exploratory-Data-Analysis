# SWYNEX-Exploratory-Data-Analysis

Exploratory Data Analysis (EDA) on the cleaned Cafe Sales dataset (9,514 transactions across 2023) using Python (`pandas`, `matplotlib`, `seaborn`) for Task 2 of the SWYNEX Data Science Internship.

## Key Statistics
- **Total Transactions:** 9,514 (0 duplicates, 0 null values)
- **Total Revenue:** $84,868.50 | **Total Units Sold:** 28,744
- **Average Order Value:** $8.92 (Median: $8.00)

## Key Insights & Anomalies
1. **Volume vs. Revenue Leader:** Coffee leads in order count (13.04%) but generates only 8.87% of revenue, whereas **Salad** ($5.00) leads revenue at **21.47% ($18,220)**.
2. **POS Tracking Anomaly (`Unknown` Values):** 39.63% of Locations, 31.59% of Payment Methods, and 4.73% of Items are labeled `'Unknown'` (all unknown items are $3.00 or $4.00).
3. **Monthly Trend:** Sales stay steady year-round (~$6.8k–$7.3k/month), peaking in **June ($7,353)** and **October ($7,314)** with a dip in **February ($6,644)**.
4. **Weekly Pattern:** Revenue is balanced across all 7 days, slightly highest on **Thursday ($12,401.50)** and **Friday (1,383 orders)**, and lowest on **Wednesday**.
5. **Evenly Split Channels & Payments:** Known payment methods (Digital Wallet, Credit Card, Cash) and locations (Takeaway, In-store) are almost equally distributed.
6. **Outliers & Drivers:** Orders at **$25.00** (259 rows) appear as boxplot outliers representing valid bulk purchases; `Total Spent` correlates strongly with `Quantity` (0.70) and `Price Per Unit` (0.65).
