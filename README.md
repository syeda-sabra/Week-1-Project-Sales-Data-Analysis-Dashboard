# Week 1: Sales Data Analysis Dashboard

## Project Overview
This project focuses on analyzing sales data from multiple datasets to gain meaningful business insights. The main objective is to perform data cleaning, transformation, exploratory data analysis (EDA), feature engineering, and visualization to understand sales performance, profitability, and customer behavior.

The project also includes advanced visualizations such as interactive plots and geographic analysis to support data-driven decision-making.

---

## Dataset Information
- **Source:** Global Superstore Dataset & Online Retail Dataset
- **Files Used:**
  - Global_Superstore2.csv
  - Global_Superstore2.xlsx
  - OnlineRetail.csv

- **Size:**
  - df1/df2: ~34,000+ rows
  - df3: ~540,000+ rows

- **Key Features:**
  - Order ID, Order Date, Ship Date
  - Customer ID, Customer Name
  - Sales, Profit, Discount, Quantity
  - Product Name, Category, Sub-Category
  - Country, Region, City
  - Invoice Date (df3)

---

## Key Findings
- Sales and profit are positively correlated, but high discounts reduce profitability.
- Certain regions and countries contribute significantly higher sales.
- A small number of products generate the majority of revenue.
- Seasonal patterns show fluctuations in monthly and quarterly sales.
- Customer segmentation reveals high-value customers contribute most of the profit.

---

## Technical Implementation
- **Libraries Used:**
  - NumPy
  - Pandas
  - Matplotlib
  - Seaborn
  - Plotly

- **Key Techniques:**
  - Data cleaning and preprocessing
  - Handling missing values
  - Removing duplicates and outliers
  - Data type standardization
  - Feature engineering (profit margin, time-based features)
  - Data aggregation and grouping
  - Correlation analysis
  - Time series analysis
  - Customer segmentation
  - Data visualization (static + interactive)

---

## How to Run
1. Clone or download the project folder
2. Open Jupyter Notebook or VS Code
3. Install required libraries:
4. Run notebooks in the following order:
- Data Loading & Cleaning
- EDA & Visualization
- Feature Engineering
- Business Insights

---

## Results
- Interactive dashboards were created for sales and profit analysis.
- Geographic visualization identified top-performing countries.
- Time series analysis revealed seasonal sales patterns.
- Customer segmentation highlighted high-value customer groups.
- Business insights were extracted for decision-making.

---

## Lessons Learned
- Real-world data often contains missing values, inconsistent formats, and outliers.
- Proper data cleaning significantly improves analysis quality.
- Feature engineering helps uncover hidden patterns in data.
- Interactive visualizations enhance data storytelling.
- Group-based analysis provides strong business insights.
