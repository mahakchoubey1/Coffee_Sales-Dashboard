# ☕ Coffee Sales Analytics Dashboard — Power BI Project

A complete end-to-end Business Intelligence project analyzing coffee sales performance using Power BI, Power Query, and DAX.
This dashboard uncovers key insights about coffee types, weekday trends, monthly & yearly revenue, and top-performing products.

🚀 Project Summary

This Power BI dashboard visualizes coffee sales data and provides a comprehensive view of overall business performance.
It includes:

Total Sales KPIs

Revenue breakdown by Coffee Type

Revenue by Weekdays

Monthly & Yearly Sales

Top 5 Coffee Products

Calendar & slicer-based filtering

Themed UI for a café-style visual design

🛠️ Tech Stack

Power BI Desktop

Power Query for cleaning & transformations

DAX for KPIs & calculated measures

Data Modeling (Star Schema)

CSV dataset (Coffee Sales)

📁 Dataset Structure

The dataset includes transactional-level data such as:

Table	Description
Sales	Coffee sales transactions with date, quantity, and amount
Coffee	Coffee names, roast types, flavors, sizes
Date	Custom date table used for time intelligence
Calendar	Used for slicers like Day, Month, Year
📐 Data Model (Star Schema)
      Coffee (Dimension)
             │
          1  │   *
             ▼
         Sales (Fact)
             │
          *  │   1
             ▼
          Date (Dimension)
             │
          1  │   *
             ▼
        Calendar (Dimension)


This structure ensures accurate aggregations, flexible time intelligence, and clean dashboard performance.

🧮 Key DAX Measures
Total Sales = SUM(Sales[Amount])

Total Quantity = SUM(Sales[Quantity])

Average Order Value = [Total Sales] / DISTINCTCOUNT(Sales[OrderID])

Top 5 Coffee Revenue = [Total Sales]

Revenue by Month =
CALCULATE( [Total Sales], VALUES(Date[Month]), VALUES(Date[Year]) )

🎨 Dashboard Features
⭐ Sales Analysis Page

Total Sales KPI

Sales by Coffee Type

Revenue by Weekdays

Monthly Revenue

Yearly Revenue

Slicers for Month-Year & Coffee Name

⭐ Overview Page

Total Sales KPI

Top 5 Coffee Products

Day Selector Calendar

Coffee Name Slicer

Coffee Shop Header Theme

🔍 Key Insights

Espresso-based coffee generates the highest revenue.

Medium Roast and Latte varieties show strong customer preference.

Highest sales occur in morning hours, especially 8 AM – 11 AM.

Monthly trends reveal strong seasonality in coffee demand.

A few coffee types contribute a major share of total sales (Pareto 80/20 pattern).

📸 Dashboard Screenshots
## 📸 Coffee Overview Dashboard
![Coffee Overview](https://github.com/mahakchoubey1/Coffee_Sales-Dashboard/blob/main/Screenshot%202025-11-18%20171035.png)


## 📸 Sales Analysis Dashboard
![Sales Analysis](https://github.com/mahakchoubey1/Coffee_Sales-Dashboard/blob/main/Screenshot%202025-11-18%20171049.png)


🧠 Learnings from the Project

Building intuitive and business-focused dashboards

Creating a custom calendar for time intelligence

Coffee-themed visual design & UI formatting

Using DAX for dynamic insights & top-N analysis

Applying slicers for interactive analysis

Storytelling approach to business reporting

📬 Get in Touch

If you'd like to see the .pbix file, dataset, or want help building a Power BI dashboard, feel free to reach out!
