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
