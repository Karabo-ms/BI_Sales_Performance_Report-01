Sales Performance Analytics Dashboard

An end-to-end business intelligence solution built in Power BI to analyze sales trends, track profitability, and measure Year-over-Year (YoY) performance. This project covers the entire data pipeline, including data extraction, transformation, data modeling, advanced DAX engineering, and interactive dashboard design.

Key Features & Insights
- Executive KPI Summary: Top-level metric cards for Total Sales, Total Quantity, and Total Profit, complete with dynamic YoY percentage growth indicators.
- Time-Intelligence Analytics: A monthly trend line chart comparing Current Year (CY) vs. Previous Year (PY) sales, featuring automated Minimum and Maximum value highlights.
- Granular Performance Tracking: Weekly sales and profit line charts equipped with dynamic Average Lines to identify breakout weeks.
- Product & Subcategory Analysis: Deep-dives into subcategory performance using synchronized dual-axis visuals and clustered bar charts.
- Seamless UX/UI: Multi-page report architecture powered by integrated Page Navigators and synchronized global filters (Year, Region, and Category)

Tech Stack & Tools Used
- Business Intelligence: Power BI Desktop
- ETL & Data Transformation: Power Query Editor
- Data Modeling: Star Schema methodology, Calculated Columns, and Relationships
- Analytical Engine: Advanced DAX (Data Analysis Expressions)

Data Architecture & Modeling
1. Data Cleaning & ETL (Power Query)
 - Handled missing values, corrected data types, and filtered anomalies.
 - Structured tables to optimize query performance and reduce model size.
2. The Data Model
 - Designed a robust, scalable data model utilizing best-practice relationship structures.
 - Created strategic calculated columns to support advanced grouping and temporal logic.
3. DAX Formulas Implemented
   The report relies on custom DAX measures for dynamic time-intelligence calculations.
   Examples include:
   
   // Example: Current Year Sales
Total Sales = SUM(Orders[Sales])

// Example: Previous Year Sales
Last Year Sales = CALCULATE([Total Sales], SAMEPERIODLASTYEAR(DateTable[Date]))

// Example: Year-over-Year Sales Growth %
YoY Sales Growth % = 
DIVIDE(
    [Total Sales] - Last Year Sales], 
    Last Year Sales])
)

Dashboard Architecture
The report is divided into logical, interactive analytical views:
- Main Summary Page: Executive overview featuring summary cards, YoY donut charts, and primary trend lines.
- Subcategory Deep-Dive: Bar and line charts comparing product performance across time horizons.
- Weekly Operations View: Micro-level tracking of profit and sales against moving baseline averages.
