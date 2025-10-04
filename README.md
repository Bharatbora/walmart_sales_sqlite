# Walmart Sales Analysis Dashboard

This project explores weekly sales performance across Walmart stores using store identifiers, weekly sales, holiday flags, temperature, fuel price, CPI, and unemployment. Using Python for data cleaning and exploratory analysis (EDA), the dashboard-style insights highlight sales drivers across stores, holiday effects, and macroeconomic correlations.

---

## Project Objective

The goal of this project is to:  
- Analyze weekly sales patterns by store, holiday weeks, temperature, fuel price, CPI, and unemployment.  
- Build a clean, consistent dataset ready for modeling and dashboarding.  
- Visualize key relationships (e.g., sales trends by store, distribution of weekly sales, correlation with macro variables) to surface actionable insights.  

---

## Dataset Overview


| Field       | Description |
|-------------|-------------|
| `Store`     | Unique store ID |
| `Date`      | Week start date |
| `Weekly_Sales` | Weekly sales amount (USD) |
| `Holiday_Flag` | 1 = Holiday week, 0 = Non-holiday |
| `Temperature`  | Average temperature in the region |
| `Fuel_Price`   | Average fuel price per gallon |
| `CPI`          | Consumer Price Index |
| `Unemployment` | Regional unemployment rate |

**Record counts and completeness:**  
- 6,435 rows  
- 8 columns  
- Duplicate rows: 0  

**Missingness by column:**  

| `Store` | 0 nulls |
| `Date` | 0 nulls |
| `Weekly_Sales` | 0 nulls |
| `Holiday_Flag` | 0 nulls |
| `Temperature` | 0 nulls |
| `Fuel_Price` | 0 nulls |
| `CPI` | 0 nulls |
| `Unemployment` | 0 nulls |


---

## Tools Used

- **Python** (pandas, numpy) for data wrangling and quality checks  
- **Matplotlib** and **Seaborn** for visualizations  
- **CSV file** for input data: `Walmart_Sales.csv`  
- **Notebook** for workflow and outputs: `sqlite_python.ipynb`  

--- 

Key findings from exploratory analysis:  
- **Holiday weeks** often show spikes in `Weekly_Sales`, with variability across stores.  
- **Temperature** and seasonal patterns influence sales in some regions.  
- **Fuel price & CPI** show relationships with weekly sales—periods of higher fuel and CPI sometimes coincide with lower discretionary spending in certain regions.  
- **Unemployment** correlates with lower average sales where local unemployment is higher.  
- **Top stores** consistently outperform average weekly sales, suggesting store-level drivers such as location and store format.

Visual insights were created via line plots for sales trends, bar charts for store comparisons, and heatmaps for numeric correlations.

---


## Folder Structure
 -  `sqlite_python.ipynb` — primary analysis and visuals  
 -  `Walmart_Sales.csv` — input dataset  
 -  `README.md` — documentation


---

## Future improvements

- Build a baseline forecasting or classification model (e.g., time-series model for `Weekly_Sales` or store-segmentation models) using engineered features (`Store`, `Holiday_Flag`, `Temperature`, `Fuel_Price`, `CPI`, `Unemployment`)  
- Create an interactive dashboard (Power BI or Plotly Dash) for filtering by store, date range, and holiday flag  
- Enrich the dataset with store metadata (region, size, type) and promotional calendars for finer causal analysis

---
