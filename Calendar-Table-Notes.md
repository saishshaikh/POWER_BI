# Power BI – Calendar Table (Short Notes)

### 1. Create Calendar Table
```DAX
date_table = CALENDAR(DATE(2026,1,1), DATE(2026,12,31))
```
**Reason:** To create a separate date table for time-based analysis.

### 2. Calculated Columns

```DAX
Year = YEAR(date_table[Date])

quarter = "Q" & QUARTER(date_table[Date])

Month-Name = FORMAT(date_table[Date], "MMMM")

Month-Number = MONTH(date_table[Date])

Month-Day = FORMAT(date_table[Date], "DDDD")

Day-Number = DAY(date_table[Date])

Day-Of-Week = WEEKDAY(date_table[Date], 2)

Month-Year = FORMAT(date_table[Date], "MMM YYYY")
```

### 3. Month Sorting
Select Month-Name → Column tools → Sort by column → Month-Number.

**Reason:** To show months in correct order.

### 4. Relationship
`date_table[Date]` → `SalesData[Order Date]`

- One-to-Many (1:*)
- Single filter direction.

**Reason:** To connect calendar dates with sales data.

### 5. Main Purpose
- Year-wise sales
- Quarter-wise sales
- Month-wise sales
- Day-wise sales
- Revenue and profit trends

