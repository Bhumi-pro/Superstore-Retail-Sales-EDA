# Superstore Retail Sales – Exploratory Data Analysis (EDA)

## Project Overview
This project performs Exploratory Data Analysis (EDA) on the Superstore Retail Sales dataset using Python. The objective is to understand sales performance, customer purchasing behaviour, regional trends, product category profitability, and the impact of discounts on profit.

## Objectives
- Perform data cleaning and handle missing values.
- Analyze sales and profit across product categories.
- Identify monthly sales trends and seasonality.
- Understand customer purchase volume.
- Compare sales and profit across regions and customer segments.
- Study the relationship between discounts and profit.

## Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab / Jupyter Notebook

## Dataset
The analysis uses the Superstore Retail Sales dataset provided for the Datheon internship task.

**Dataset source:** [Superstore Sales Dataset](https://www.datheon.in/datasets/superstore_sales.csv)

The original dataset contained 10,800 rows and 21 columns. After removing records with missing Order Date or Sales values, 9,994 records remained for analysis.

## Analysis Performed
1. Data loading and inspection.
2. Missing-value analysis and data cleaning.
3. Date conversion and Year-Month extraction.
4. Category-wise sales and profit analysis.
5. Monthly sales trend analysis.
6. Customer purchase volume analysis.
7. Region-wise and segment-wise performance analysis.
8. Discount sensitivity analysis using a scatter plot.

## Key Business Findings

1. **Overall Performance:** The cleaned dataset contains 9,994 records, with total sales of approximately 2.30 million and total profit of 286,397.02.

2. **Category Performance:** Technology generated the highest sales (836,154.03) and profit (145,454.95). Furniture generated substantial sales (741,999.80) but comparatively low profit (18,451.27).

3. **Regional Performance:** The West region recorded the highest sales (725,457.82) and profit (108,418.45), while the Central region recorded the lowest profit (39,706.36).

4. **Customer Segment:** The Consumer segment contributed the highest sales (1,161,401.34) and profit (134,119.21).

5. **Discount Impact:** Higher discount levels were generally associated with lower average profits, indicating that excessive discounting may reduce profitability.

## Conclusion
This analysis helped identify important patterns in retail sales, customer behaviour, regional performance, product category profitability, and discount sensitivity. The findings demonstrate how exploratory data analysis can help businesses understand performance and make informed decisions.

## Project Notebook
The complete analysis, Python code, visualizations, and business findings are available in:

[Superstore_Retail_Sales_EDA.ipynb](Superstore_Retail_Sales_EDA.ipynb)
