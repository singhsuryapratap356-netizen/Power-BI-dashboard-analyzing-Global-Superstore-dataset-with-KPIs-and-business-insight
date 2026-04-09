# Power-BI-dashboard-analyzing-Global-Superstore-dataset-with-KPIs-and-business-insight
Power BI dashboard analyzing Global Superstore dataset with KPIs, sales trends, and business insights across regions and categories.
📊 Global Superstore Sales & Profit Analysis (Power BI)

🔍 Overview

This project presents an interactive Power BI dashboard built using the Global Superstore dataset.
The dashboard provides insights into sales, profit, customer behavior, and regional performance to support data-driven decision-making.

---

🎯 Business Objective

The main objective of this project is to:

- Analyze sales and profit trends over time
- Identify top-performing categories and markets
- Understand customer distribution and purchasing patterns
- Enable stakeholders to make strategic business decisions

---

📂 Dataset Information

- Dataset Name: Global Superstore
- File Format: Excel (.xlsx)
- Data Includes:
  - Order Details (Order ID, Order Date)
  - Customer Information
  - Product Category & Sub-Category
  - Sales, Cost, Profit, Discount
  - Region, Market, Country, City

---

🛠 Tools & Technologies Used

- Power BI (Data Visualization)
- Microsoft Excel (Data Source)
- DAX (Data Analysis Expressions)

---

📊 Key Performance Indicators (KPIs)

- Total Sales: 1.71M
- Total Cost: 1.42M
- Total Profit: 288.92K
- Total Discount: 92.84
- Average Selling Price (ASP): 309.71K
- Customer Count: 800

---

📈 Dashboard Features

🔹 Sales & Profit Analysis

- Year-wise Sales Trend (2012–2015)
- Year-wise Profit Trend
- Identification of growth patterns and fluctuations

🔹 Category Analysis

- Sales by Category (Technology, Furniture, Office Supplies)
- Profit contribution by each category

🔹 Market Analysis

- Profit distribution across markets:
  - Asia Pacific
  - Europe
  - LATAM
  - Africa
  - USCA

🔹 Interactive Filters (Slicers)

- Category
- Sub-Category
- Region

🔹 Detailed Data Table

- Drill-down view of:
  - Country, City
  - Sales, Profit, Quantity
  - Order Priority

---

🧮 DAX Measures Used

Total Sales = SUM(Sales[Sales])

Total Cost = SUM(Sales[Cost])

Total Profit = [Total Sales] - [Total Cost]

Profit % = DIVIDE([Total Profit], [Total Sales], 0)

Customer Count = DISTINCTCOUNT(Sales[Customer ID])

ASP = DIVIDE([Total Sales], [Customer Count], 0)

🔸 Advanced Measures

YoY Growth = 
DIVIDE(
    [Total Sales] - CALCULATE([Total Sales], SAMEPERIODLASTYEAR('Date'[Date])),
    CALCULATE([Total Sales], SAMEPERIODLASTYEAR('Date'[Date]))
)

Profit per Customer = 
DIVIDE([Total Profit], [Customer Count])

Sales per Order = 
DIVIDE([Total Sales], COUNT(Sales[Order ID]))

---

📌 Key Insights

- Sales showed consistent growth from 2012 to 2015
- Technology category generated the highest revenue
- Asia Pacific region contributed the maximum profit
- Profit declined in 2013 but recovered strongly afterward
- Customer base is diverse across multiple regions

- Implement Tooltips for deeper insights
- Include Forecasting for future sales trends
- Enhance UI/UX design.
