# Data Model — Date Table & Relationships

## DateTable
Created a dedicated Date table using DAX:

DateTable = 
ADDCOLUMNS(
    CALENDAR(MIN(financials[Date]), MAX(financials[Date])),
    "Year", YEAR([Date]),
    "Month Number", MONTH([Date]),
    "Month Name", FORMAT([Date], "mmm"),
    "Quarter", "Q" & FORMAT([Date], "Q")
)

## Relationship
- DateTable[Date] (1) -> financials[Date] (*)
- One-to-many cardinality
- Single cross-filter direction
- DateTable marked as Date Table

## Why
A dedicated Date table ensures accurate time intelligence calculations and cleaner filtering by year, quarter, and month.
