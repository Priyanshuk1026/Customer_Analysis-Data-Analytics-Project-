# Customer_Analysis(Data Analytics Project)-
Customer Behavior Analysis
An end-to-end data analytics project that transforms raw retail data into actionable business intelligence. This project demonstrates a complete ETL pipeline, complex SQL querying, and interactive visualization to understand customer demographics and purchasing habits.

🚀 Project Overview
This project explores a dataset of 3,900 customers to identify the drivers of revenue and loyalty. By integrating Python for data engineering and SQL for deep-dive analysis, we provide a 360-degree view of the retail landscape.

Key Objectives:
Automated ETL: Clean and transform raw data using Python.  
Relational Modeling: Migrate processed data into a MySQL environment for high-performance querying.
Analytical Deep-Dives: Solve 10 critical business questions using advanced SQL.  
Visual Storytelling: Build an interactive dashboard in Power BI to track KPIs.

🛠️ Tech Stack
Data Processing: Python (Pandas, NumPy).  
Database Management: MySQL.  
ETL Bridge: SQLAlchemy & PyMySQL.
Visualization: Power BI.

📂 Repository Structure
├── Customer_business_Analysis.ipynb   # Python ETL & Data Cleaning
├── Customer_ana.sql                  # Advanced SQL Analytical Queries
├── Customer Dashboard.pbix           # Power BI Interactive Dashboard
└── README.md                         # Project Documentation

⚙️ Data Pipeline (ETL)
The raw data underwent a rigorous cleaning process in Python to ensure analytical accuracy:
Missing Value Imputation: Handled nulls in review_rating using category-specific medians.
Schema Standardization: Converted all columns to lowercase and snake_case for SQL compatibility.
Feature Engineering: * Age Segmentation: Created age_group (Young Adult, Adult, Middle-aged, Senior).
Frequency Logic: Mapped qualitative purchase intervals to quantitative day-counts.
Database Migration: Automated the data transfer to MySQL using SQLAlchemy.

🔍 Analytical Insights (SQL)
The analysis solves 10 strategic business questions, including:
Revenue Segmentation: Comparison of total revenue by gender and age group.  
Loyalty Matrix: Classifying customers as New, Returning, or Loyal based on purchase history.  
Subscription Value: Analyzing if subscribers exhibit higher average spend than non-subscribers.  
Operational Metrics: Comparing "Standard" vs. "Express" shipping performance.  
Market Basket Analysis: Identifying the top 3 most purchased products within every category.

📊 Power BI Dashboard
The Customer Dashboard provides an interactive interface to explore:
Total Revenue & Customer Count.  
Top Product Categories (Clothing, Footwear, Accessories).  
Geographic Sales Distribution.  
Review Rating Trends.
