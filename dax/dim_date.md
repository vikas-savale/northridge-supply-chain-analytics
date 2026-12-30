# Calculated table: Dim_Date

```DAX
Dim_Date =
ADDCOLUMNS(
    CALENDAR(DATE(2023,3,1), DATE(2026,2,28)),
    "Year", YEAR([Date]),
    "Month_Start", DATE(YEAR([Date]), MONTH([Date]), 1),
    "Month_Label", FORMAT([Date], "mmm yy")
)
```

`Month_Label` is sorted by `Month_Start`. `Dim_Date[Date]` is related one-to-many to `Northridge_Ledger[Posting_Date]`.
