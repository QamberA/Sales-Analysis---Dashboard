Cookie Brand Business Intelligence Report
📌 Project Overview
This project provides a comprehensive Data Analysis and Business Intelligence solution for a Cookie Brand. Using Power BI, I transformed raw transactional data into an interactive 5-page report that tracks financial health, product profitability, customer churn risk, and future sales predictions.
The goal of this project is to move beyond basic reporting to provide actionable insights that help stakeholders identify high-margin products and at-risk customer accounts.

🏗️ Technical Architecture
The solution follows a modern BI architecture to ensure data integrity and performance:
Data Sources: Structured CSV/Excel datasets containing Orders, Customers, and Cookie Types.
ETL Process: Power Query was used for data cleaning, type conversion, and creating a dedicated DateDim table.
Data Modeling: A Star Schema design was implemented, connecting a central Fact table (Orders) to Dimension tables (Customers, Cookie Types, DateDim).
Calculations: Advanced DAX measures for Year-over-Year (YoY) growth, Profit Margins, and Customer Recency.

📊 Key Features & Insights
1. Executive Dashboard
High-Level KPIs: Real-time tracking of Total Revenue, Total Profit, and overall Profit Margin.
Financial Trends: A dual-axis line chart comparing Revenue and Profit month-over-month to identify seasonal peaks.
2. Product Profitability Analysis
Quadrant Analysis: A scatter chart mapping products by "Units Sold" vs. "Profit Margin %" to identify "Champion" cookies vs. low-performing items.
Cost Structure: Detailed breakdown of cost-to-profit ratios per product type.
3. Customer Churn & Risk (Advanced)
Recency Tracking: Uses a custom DAX measure Days Since Last Order to identify customers at risk of leaving.
Top N Analysis: Automatically flags the top 10 most "at-risk" customers for proactive sales outreach.
4. Future Predictions
Forecasting: Utilizes Power BI’s built-in time-series forecasting to predict revenue for the next 6 months with a 95% confidence interval.


🚀 How to Use
Clone the Repo: Download the .pbix file.
Open in Power BI Desktop: Ensure you have the latest version of Power BI Desktop installed.
Explore: Use the slicers on the left/top of each page to filter by Year, State, or Cookie Type.

🛠️ Tools Used
Power BI Desktop: Report Authoring & DAX.
Power Query: Data Transformation (M language).
GitHub: Version control and project documentation.
