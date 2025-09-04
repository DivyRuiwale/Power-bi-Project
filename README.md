AdventureWorks Sales & Operations Performance Dashboard
📊 A comprehensive Power BI project analyzing the sales performance of the fictional company, AdventureWorks Cycles. This project demonstrates an end-to-end business intelligence workflow, from data preparation and modeling to DAX calculations and interactive dashboard design.

🎯 Project Overview
This project aims to provide the executive leadership at AdventureWorks with a dynamic and insightful dashboard to track and analyze sales performance. The goal is to transform raw, multi-source transactional data into a clean, interactive report that helps in making strategic, data-driven decisions.

❓ Problem Statement
The project seeks to answer key business questions such as:

What are the overall sales and profit trends over time?

Which products, categories, and subcategories are the top performers?

Who are the most valuable customers and where are they located?

Which sales territories are contributing the most to revenue and profit?

How do key metrics like profit margin and quantity sold vary across different dimensions?

📂 Dataset
The data is the classic AdventureWorks sample dataset provided by Microsoft, stored in multiple CSV files. The dataset includes information on:

Sales Transactions (across three years)

Product Details (including categories and subcategories)

Customer Information

Sales Territory Data

A pre-made Calendar table

🛠️ Tools Used
Power BI Desktop: For the entire report development.

Power Query Editor: For data extraction, transformation, and loading (ETL).

DAX (Data Analysis Expressions): For creating calculated measures and KPIs.

🚀 Project Walkthrough
The project was executed in five key phases, following a standard business intelligence workflow.

Phase 1: Data Preparation (ETL)
The initial step was to connect to the multiple CSV files and perform extensive data cleaning and transformation in the Power Query Editor.

Data Loading: Connected to the folder containing all 10 source CSV files.

Data Transformation:

The three yearly sales tables (Sales_2015, Sales_2016, Sales_2017) were appended into a single Fact_Sales table.

The three product-related tables (Products, Subcategories, Categories) were merged to create a single, rich Dim_Product table.

A Full Name column was created in the Customers table by merging the FirstName and LastName columns.

Unnecessary columns were removed from all tables to optimize model performance.

Data types were checked and corrected for all columns to ensure data integrity.

Phase 2: Data Modeling
A robust data model was created in Power BI's Model View to serve as the foundation for the report.

A Star Schema was implemented, which is a best practice for performance and clarity.

The model consists of one fact table (Fact_Sales) and four dimension tables (Dim_Product, Dim_Customer, Dim_Territory, Dim_Date).

Relationships were established between the fact and dimension tables based on their primary and foreign keys (e.g., ProductKey, CustomerKey). All relationships are One-to-Many with a single cross-filter direction.

Phase 3: DAX Calculations
Several key measures were created using DAX to power the report's visuals. A dedicated Key Measures table was created to hold all calculations.

Total Sales:

Code snippet

Total Sales = SUMX(Fact_Sales, Fact_Sales[OrderQuantity] * RELATED(Dim_Product[ProductPrice]))
Total Profit:

Code snippet

Total Profit = SUMX(Fact_Sales, Fact_Sales[OrderQuantity] * (RELATED(Dim_Product[ProductPrice]) - RELATED(Dim_Product[ProductCost])))
Profit Margin:

Code snippet

Profit Margin = DIVIDE([Total Profit], [Total Sales])
Total Quantity Sold:

Code snippet

Total Quantity Sold = SUM(Fact_Sales[OrderQuantity])
Phase 4: Report Visualization
A three-page interactive report was designed to tell a clear data story.

Page 1: Executive Summary: A high-level overview of KPIs, sales trends over time, profit by category, and sales by country. Includes slicers for interactivity.

Page 2: Product Analysis: A detailed deep-dive into product performance, featuring a detailed matrix with conditional formatting and drill-through functionality.

Page 3: Customer Analysis: An analysis of top customers, featuring a scatter plot and a table that can be toggled between "Top by Sales" and "Top by Profit" using bookmarks.

💡 Key Insights
Top Category: "Bikes" are the highest-grossing category, but "Accessories" contribute significantly to the overall profit margin.

Geographic Performance: The United States is the largest market by sales volume, followed by Australia.

Customer Segmentation: The "Professional" occupation segment is the most significant contributor to total sales.

✨ Interactive Features Implemented
Drill-Through: Users can right-click on a product category in the summary page and drill through to the detailed Product Analysis page.

Bookmarks: The Customer Analysis page uses bookmarks to provide different views of the top customers (by sales or by profit) at the click of a button.

Slicers: The report can be filtered dynamically by Year and Product Category.

Row-Level Security (RLS): A Regional Manager role was created to demonstrate how data can be secured so that users only see data for their specific region.

Executive summary page = (https://github.com/DivyRuiwale/Power-bi-Project/blob/main/Executive%20Summary.png)
