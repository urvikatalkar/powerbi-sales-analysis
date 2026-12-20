# DAX Measures

## Total Sales
Total Sales = SUM(financials[Sales])
Calculates total sales revenue.

## Total Profit
Total Profit = SUM(financials[Profit])
Calculates total profit.

## Profit Margin %
Profit Margin % = DIVIDE([Total Profit], [Total Sales])
Calculates profit margin as a percentage and safely handles division by zero.


## Sales YTD
Sales YTD = TOTALYTD([Total Sales], 'DateTable'[Date])
Calculates year-to-date sales.

## Sales LY
Sales LY = CALCULATE([Total Sales], SAMEPERIODLASTYEAR('DateTable'[Date]))
Calculates sales for the same period last year.

## YoY Growth %
YoY Growth % = DIVIDE([Total Sales] - [Sales LY], [Sales LY])
Calculates year-over-year sales growth percentage.
