# Sales & Profitability Analysis — Power BI

## Business Question
Which countries and products generate the most sales and profit?

## Data
Microsoft Financial Sample (Excel). Contains Sales, Profit, Country, Product, and Segment columns.

## Tools Used
- Power BI Desktop: data loading and visualization

## What I Did (Day 1)
1. Downloaded the Microsoft Financial Sample dataset.
2. Loaded the `Financials` table into Power BI Desktop.
3. Created a clustered bar chart showing Sales by Country.
4. Saved the `.pbix` file and uploaded it to GitHub.

## Dashboard Screenshot
[Day 1 chart]<img width="963" height="570" alt="screenshot-day1" src="https://github.com/user-attachments/assets/1a1aa814-cf89-4b86-9789-d7674e0e0bbd" />


## Next Steps
- Clean the data in Power Query.
- Build a simple data model.
- Write basic DAX measures for Total Sales and Profit.
- Build a 2-page dashboard.

## Files
- `powerbi-sales-analysis.pbix` — Power BI file
- `screenshot-day1.png` — first chart screenshot


## Day 2
- Verified data types in Power Query.
- Created 3 DAX measures: `Total Sales`, `Total Profit`, `Profit Margin %`.
- Updated the bar chart to use the `Total Sales` measure.
- Added a `Profit Margin %` card visual (14.23%).

[Day 2 dashboard]<img width="963" height="543" alt="screenshot-day2" src="https://github.com/user-attachments/assets/17e239ba-83fa-4e5a-b8d1-36578430bee8" >

## Day 3
- Created a `DateTable` with Year, Month, Quarter columns using DAX.
- Marked `DateTable` as the official date table.
- Created a 1-to-many single-direction relationship between `DateTable[Date]` and `financials[Date]`.
- Added time intelligence measures: `Sales YTD`, `Sales LY`, `YoY Growth %`.
- Added a line chart comparing `Total Sales` and `Sales LY`.

[Model relationships]<img width="963" height="545" alt="model-relationships" src="https://github.com/user-attachments/assets/6711f8f1-7816-4f68-ab5f-cb10245abb84" />

[Day 3 dashboard]<img width="963" height="545" alt="screenshot-day3" src="https://github.com/user-attachments/assets/964a16d5-c738-452c-90a2-6e9e805b3670" />

/>

