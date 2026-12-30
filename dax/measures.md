# DAX measures

All 88 DAX measures of the model. They live in the `_Measures` table and run on the flat fact table `Northridge_Ledger` (plus `Dim_Date` and the disconnected `ABC Class` table).

## Volume and flow

Litres and line counts per movement type. Every measure filters the ledger on the movement type it represents.

```DAX
Litres Issued = CALCULATE(SUM(Northridge_Ledger[Qty_Litres]), Northridge_Ledger[Movement_Type] = "601 - Goods Issue (Sales)")

Litres Received = CALCULATE(SUM(Northridge_Ledger[Qty_Litres]), Northridge_Ledger[Movement_Type] = "101 - Goods Receipt")

Litres Transferred = CALCULATE(SUM(Northridge_Ledger[Qty_Litres]), Northridge_Ledger[Movement_Type] = "311 - Stock Transfer (STO)")

Litres (M) = DIVIDE([Litres Issued], 1000000)

Net Stock Change = [Litres Received] - [Litres Issued]

Sales Lines = CALCULATE(COUNTROWS(Northridge_Ledger), Northridge_Ledger[Movement_Type] = "601 - Goods Issue (Sales)")

GR Lines = CALCULATE(COUNTROWS(Northridge_Ledger), Northridge_Ledger[Movement_Type] = "101 - Goods Receipt")
```

## Outbound service level (SLA, OTIF, TAT)

SLA is measured on dispatch lines that have a TAT. OTIF additionally excludes lines with a Short dispatch exception. Month-end means the last 6 days of the month (column Month_Phase).

```DAX
SLA Lines = CALCULATE(COUNTROWS(Northridge_Ledger), Northridge_Ledger[Within_SLA] IN {"Yes", "No"})

SLA Met Lines = CALCULATE(COUNTROWS(Northridge_Ledger), Northridge_Ledger[Within_SLA] = "Yes")

SLA % = DIVIDE([SLA Met Lines], [SLA Lines])

OTIF Lines = CALCULATE([SLA Met Lines], KEEPFILTERS(Northridge_Ledger[Exception_Type] <> "Short dispatch"))

OTIF % = DIVIDE([OTIF Lines], [SLA Lines])

Unmeasured Lines = CALCULATE([Sales Lines], Northridge_Ledger[Within_SLA] = BLANK())

Avg TAT Hrs = CALCULATE(AVERAGE(Northridge_Ledger[TAT_Hrs]), Northridge_Ledger[Movement_Type] = "601 - Goods Issue (Sales)")

Avg TAT Month-end = CALCULATE([Avg TAT Hrs], Northridge_Ledger[Month_Phase] = "Month-end (last 6 days)")

Avg TAT Regular = CALCULATE([Avg TAT Hrs], Northridge_Ledger[Month_Phase] = "Regular days")

Sales Lines Month-end = CALCULATE([Sales Lines], Northridge_Ledger[Month_Phase] = "Month-end (last 6 days)")

Month-end Share % = DIVIDE([Sales Lines Month-end], [Sales Lines])

Dispatch Share % =
DIVIDE(
    [SLA Lines],
    CALCULATE([SLA Lines], ALLSELECTED(Northridge_Ledger[Transporter]))
)

POD Lines = CALCULATE([Sales Lines], NOT(ISBLANK(Northridge_Ledger[POD_Date])))

POD Received % = DIVIDE([POD Lines], [SLA Lines])

Avg Transit Days =
AVERAGEX(
    FILTER(
        Northridge_Ledger,
        Northridge_Ledger[POD_Date] <> BLANK()
            && LEFT(Northridge_Ledger[Movement_Type], 3) = "601"
    ),
    DATEDIFF(Northridge_Ledger[Posting_Date], Northridge_Ledger[POD_Date], DAY)
)

Avg GR TAT Hrs = CALCULATE(AVERAGE(Northridge_Ledger[TAT_Hrs]), Northridge_Ledger[Movement_Type] = "101 - Goods Receipt")
```

## Delays and exceptions

Delay rate, TAT of delayed vs on-time lines, the delay-reason split by reason, and the Pareto cumulative line.

```DAX
Delayed Lines = CALCULATE(COUNTROWS(Northridge_Ledger), Northridge_Ledger[Movement_Type] = "601 - Goods Issue (Sales)", KEEPFILTERS(Northridge_Ledger[Delay_Reason] <> BLANK()))

Delay % = DIVIDE([Delayed Lines], [Sales Lines])

Delay Rate % = DIVIDE([Delayed Lines], [Sales Lines])

Avg TAT Delayed Hrs = CALCULATE([Avg TAT Hrs], Northridge_Ledger[Delay_Reason] <> BLANK())

Avg TAT On-time Hrs = CALCULATE([Avg TAT Hrs], Northridge_Ledger[Delay_Reason] = BLANK())

Exception Lines = CALCULATE(COUNTROWS(Northridge_Ledger), Northridge_Ledger[Movement_Type] = "601 - Goods Issue (Sales)", KEEPFILTERS(Northridge_Ledger[Exception_Type] <> BLANK()))

Delay Cumulative % =
VAR _cur = [Delayed Lines]
VAR _tbl = ADDCOLUMNS(ALLSELECTED(Northridge_Ledger[Delay_Reason]), "@L", [Delayed Lines])
VAR _cum = SUMX(FILTER(_tbl, [@L] >= _cur), [@L])
RETURN IF(ISBLANK(_cur), BLANK(), DIVIDE(_cum, SUMX(_tbl, [@L])))

Month-end peak load = DIVIDE(CALCULATE([Delayed Lines], KEEPFILTERS(Northridge_Ledger[Delay_Reason] = "Month-end peak load")), [Sales Lines])

Inbound unloading overlap = DIVIDE(CALCULATE([Delayed Lines], KEEPFILTERS(Northridge_Ledger[Delay_Reason] = "Inbound unloading overlap")), [Sales Lines])

Congested aisle picking = DIVIDE(CALCULATE([Delayed Lines], KEEPFILTERS(Northridge_Ledger[Delay_Reason] = "Picking delay - congested aisle")), [Sales Lines])

All other reasons = [Delay %] - [Month-end peak load] - [Inbound unloading overlap] - [Congested aisle picking]

Credit Block Lines = CALCULATE([Delayed Lines], KEEPFILTERS(Northridge_Ledger[Delay_Reason] = "Credit block hold"))

Credit Block Rate % = DIVIDE([Credit Block Lines], [Sales Lines])

Network Credit Block Rate % = CALCULATE([Credit Block Rate %], ALL(Northridge_Ledger[Counterparty]))
```

## Count accuracy and reconciliation

Count lines are classed Tally, Short or Excess in Power Query (column Count_Status). Cycle Count Accuracy % keeps only routine cycle counts.

```DAX
Count Lines = CALCULATE(COUNTROWS(Northridge_Ledger), Northridge_Ledger[Count_Status] IN {"Tally", "Short", "Excess"})

Tally Lines = CALCULATE(COUNTROWS(Northridge_Ledger), Northridge_Ledger[Count_Status] = "Tally")

Short Lines = CALCULATE(COUNTROWS(Northridge_Ledger), Northridge_Ledger[Count_Status] = "Short")

Excess Lines = CALCULATE(COUNTROWS(Northridge_Ledger), Northridge_Ledger[Count_Status] = "Excess")

Count Accuracy % = DIVIDE([Tally Lines], [Count Lines])

Cycle Count Accuracy % = CALCULATE([Count Accuracy %], Northridge_Ledger[Activity_Subtype] = "Cycle Count")

Cycle Acc Pune = CALCULATE([Cycle Count Accuracy %], KEEPFILTERS(Northridge_Ledger[Depot] = "Pune Hub"))

Cycle Acc Other Depots = CALCULATE([Cycle Count Accuracy %], KEEPFILTERS(Northridge_Ledger[Depot] <> "Pune Hub"))

Net Variance L = SUM(Northridge_Ledger[Variance_L])

Variance Value (Lakh) = DIVIDE(SUMX(FILTER(Northridge_Ledger, LEFT(Northridge_Ledger[Movement_Type],5) = "COUNT"), Northridge_Ledger[Variance_L] * DIVIDE(Northridge_Ledger[Unit_Cost_INR], Northridge_Ledger[Pack_Size_L])), 100000)
```

## Inventory aging and clearance

Aging is the age of the batch at dispatch (Posting_Date minus Batch_Mfg_Date). Clearance covers the three clearance sub-types of stock transfer.

```DAX
Litres Issued Over 90d = CALCULATE([Litres Issued], Northridge_Ledger[Aging_Bucket] IN {"91-180 days", "181-365 days", "Over 365 days"})

Litres Issued Over 180d = CALCULATE([Litres Issued], Northridge_Ledger[Aging_Bucket] IN {"181-365 days", "Over 365 days"})

Aged Over 90d % = DIVIDE([Litres Issued Over 90d], [Litres Issued])

Aged Over 180d % = DIVIDE([Litres Issued Over 180d], [Litres Issued])

Aged Value 90d (Cr) = DIVIDE(SUMX(FILTER(Northridge_Ledger, LEFT(Northridge_Ledger[Movement_Type],3) = "601" && Northridge_Ledger[Stock_Age_Days] > 90), Northridge_Ledger[Qty_Units] * Northridge_Ledger[Unit_Cost_INR]), 10000000)

Litres Share % = DIVIDE([Litres Issued], CALCULATE([Litres Issued], ALLSELECTED(Northridge_Ledger[Aging_Bucket], Northridge_Ledger[Aging_Sort])))

Clearance Litres =
CALCULATE(
    [Litres Transferred],
    KEEPFILTERS(
        Northridge_Ledger[Activity_Subtype] IN {
            "Aged stock clearance",
            "Damaged stock clearance",
            "Unsaleable stock clearance"
        }
    )
)

Clearance Value (Cr) = DIVIDE(SUMX(FILTER(Northridge_Ledger, LEFT(Northridge_Ledger[Movement_Type],3) = "311" && Northridge_Ledger[Activity_Subtype] IN {"Aged stock clearance","Damaged stock clearance","Unsaleable stock clearance"}), Northridge_Ledger[Qty_Units] * Northridge_Ledger[Unit_Cost_INR]), 10000000)

Avg Stock L = SUMX(VALUES(Northridge_Ledger[Depot]), CALCULATE(AVERAGE(Northridge_Ledger[Depot_Stock_L])))

Daily Issue L = DIVIDE([Litres Issued], DISTINCTCOUNT(Northridge_Ledger[Posting_Date]))

Days of Cover = DIVIDE([Avg Stock L], [Daily Issue L])
```

## Depot capacity

Utilization is computed per depot and then averaged across the depots in scope.

```DAX
Peak Utilization % =
AVERAGEX(
    VALUES(Northridge_Ledger[Depot]),
    DIVIDE(
        CALCULATE(MAX(Northridge_Ledger[Depot_Stock_L])),
        CALCULATE(MAX(Northridge_Ledger[Depot_Capacity_L]))
    )
)

Avg Utilization % =
AVERAGEX(
    VALUES(Northridge_Ledger[Depot]),
    DIVIDE(
        CALCULATE(AVERAGE(Northridge_Ledger[Depot_Stock_L])),
        CALCULATE(MAX(Northridge_Ledger[Depot_Capacity_L]))
    )
)

Peak Headroom % = 1 - [Peak Utilization %]
```

## Inbound quality

Damaged and leaking units against expected units on goods receipts.

```DAX
GR Damage % = DIVIDE(CALCULATE(SUM(Northridge_Ledger[Qty_Damaged_Units]), LEFT(Northridge_Ledger[Movement_Type],3) = "101"), CALCULATE(SUM(Northridge_Ledger[Qty_Expected_Units]), LEFT(Northridge_Ledger[Movement_Type],3) = "101"))

GR Leakage % = DIVIDE(CALCULATE(SUM(Northridge_Ledger[Qty_Leakage_Units]), LEFT(Northridge_Ledger[Movement_Type],3) = "101"), CALCULATE(SUM(Northridge_Ledger[Qty_Expected_Units]), LEFT(Northridge_Ledger[Movement_Type],3) = "101"))

GR Damage per 10K = [GR Damage %] * 10000

GR Leakage per 10K = [GR Leakage %] * 10000
```

## Customers and products

Customer concentration, large vs small customers (1M litre cutoff), pack mix and dispatch value.

```DAX
Active Customers = CALCULATE(DISTINCTCOUNT(Northridge_Ledger[Counterparty]), LEFT(Northridge_Ledger[Movement_Type],3) = "601")

Active SKUs = CALCULATE(DISTINCTCOUNT(Northridge_Ledger[Material_Code]), LEFT(Northridge_Ledger[Movement_Type],3) = "601")

Dispatch Value (Cr) = DIVIDE(SUMX(FILTER(Northridge_Ledger, LEFT(Northridge_Ledger[Movement_Type],3) = "601"), Northridge_Ledger[Qty_Units] * Northridge_Ledger[Unit_Cost_INR]), 10000000)

Value per Litre = DIVIDE([Dispatch Value (Cr)] * 10000000, [Litres Issued])

Customer Share % = DIVIDE([Litres Issued], CALCULATE([Litres Issued], ALL(Northridge_Ledger[Counterparty])))

Top 10 Customer Share % =
VAR _t = TOPN(10, ALLSELECTED(Northridge_Ledger[Counterparty]), [Litres Issued], DESC)
RETURN DIVIDE(SUMX(_t, [Litres Issued]), CALCULATE([Litres Issued], ALLSELECTED(Northridge_Ledger[Counterparty])))

Customers Over 1M L = COUNTROWS(FILTER(VALUES(Northridge_Ledger[Counterparty]), [Litres Issued] >= 1000000))

Customers Under 1M L = COUNTROWS(FILTER(VALUES(Northridge_Ledger[Counterparty]), NOT ISBLANK([Litres Issued]) && [Litres Issued] < 1000000))

SLA % Over 1M Customers = CALCULATE([SLA %], FILTER(VALUES(Northridge_Ledger[Counterparty]), [Litres Issued] >= 1000000))

SLA % Under 1M Customers = CALCULATE([SLA %], FILTER(VALUES(Northridge_Ledger[Counterparty]), NOT ISBLANK([Litres Issued]) && [Litres Issued] < 1000000))

Scatter Subtitle = IF(ISINSCOPE(Northridge_Ledger[Counterparty]), BLANK(), "1 dot = 1 customer · red < 75% · amber 75-80% · teal ≥ 80%   |   Over 1M L: " & [Customers Over 1M L] & " cust, SLA " & FORMAT([SLA % Over 1M Customers], "0.0%") & "  ·  Under 1M L: " & [Customers Under 1M L] & " cust, SLA " & FORMAT([SLA % Under 1M Customers], "0.0%"))

Pack Litres Share % = DIVIDE([Litres Issued], CALCULATE([Litres Issued], ALL(Northridge_Ledger[Pack_Type])))

Pack Lines Share % = DIVIDE([Sales Lines], CALCULATE([Sales Lines], ALL(Northridge_Ledger[Pack_Type])))
```

## ABC analysis

SKUs are ranked by litres issued. A = SKUs inside the first 80% of cumulative litres, B = next 15%, C = last 5%. The class table is disconnected, and Litres in Class / SKUs in Class pick the class with SELECTEDVALUE.

```DAX
ABC A Litres =
VAR _t = ADDCOLUMNS(ALLSELECTED(Northridge_Ledger[Material_Code]), "@L", [Litres Issued])
VAR _tot = SUMX(_t, [@L])
VAR _t2 = ADDCOLUMNS(_t, "@before", VAR _cur = [@L] RETURN DIVIDE(SUMX(FILTER(_t, [@L] > _cur), [@L]), _tot))
RETURN SUMX(FILTER(_t2, [@before] < 0.8), [@L])

ABC B Litres =
VAR _t = ADDCOLUMNS(ALLSELECTED(Northridge_Ledger[Material_Code]), "@L", [Litres Issued])
VAR _tot = SUMX(_t, [@L])
VAR _t2 = ADDCOLUMNS(_t, "@before", VAR _cur = [@L] RETURN DIVIDE(SUMX(FILTER(_t, [@L] > _cur), [@L]), _tot))
RETURN SUMX(FILTER(_t2, [@before] >= 0.8 && [@before] < 0.95), [@L])

ABC C Litres =
VAR _t = ADDCOLUMNS(ALLSELECTED(Northridge_Ledger[Material_Code]), "@L", [Litres Issued])
VAR _tot = SUMX(_t, [@L])
VAR _t2 = ADDCOLUMNS(_t, "@before", VAR _cur = [@L] RETURN DIVIDE(SUMX(FILTER(_t, [@L] > _cur), [@L]), _tot))
RETURN SUMX(FILTER(_t2, [@before] >= 0.95), [@L])

ABC A SKUs =
VAR _t = FILTER(ADDCOLUMNS(ALLSELECTED(Northridge_Ledger[Material_Code]), "@L", [Litres Issued]), [@L] > 0)
VAR _tot = SUMX(_t, [@L])
VAR _t2 = ADDCOLUMNS(_t, "@before", VAR _x = [@L] RETURN SUMX(FILTER(_t, [@L] > _x), [@L]))
RETURN COUNTROWS(FILTER(_t2, DIVIDE([@before], _tot) < 0.8))

ABC B SKUs =
VAR _t = FILTER(ADDCOLUMNS(ALLSELECTED(Northridge_Ledger[Material_Code]), "@L", [Litres Issued]), [@L] > 0)
VAR _tot = SUMX(_t, [@L])
VAR _t2 = ADDCOLUMNS(_t, "@before", VAR _x = [@L] RETURN SUMX(FILTER(_t, [@L] > _x), [@L]))
RETURN COUNTROWS(FILTER(_t2, DIVIDE([@before], _tot) >= 0.8 && DIVIDE([@before], _tot) < 0.95))

ABC C SKUs =
VAR _t = FILTER(ADDCOLUMNS(ALLSELECTED(Northridge_Ledger[Material_Code]), "@L", [Litres Issued]), [@L] > 0)
VAR _tot = SUMX(_t, [@L])
VAR _t2 = ADDCOLUMNS(_t, "@before", VAR _x = [@L] RETURN SUMX(FILTER(_t, [@L] > _x), [@L]))
RETURN COUNTROWS(FILTER(_t2, DIVIDE([@before], _tot) >= 0.95))

Litres in Class = SWITCH(SELECTEDVALUE('ABC Class'[Class]), "A", [ABC A Litres], "B", [ABC B Litres], "C", [ABC C Litres])

SKUs in Class = SWITCH(SELECTEDVALUE('ABC Class'[Class]), "A", [ABC A SKUs], "B", [ABC B SKUs], "C", [ABC C SKUs])

% of Litres = DIVIDE([Litres in Class], [ABC A Litres] + [ABC B Litres] + [ABC C Litres])

% of SKUs = DIVIDE([SKUs in Class], [ABC A SKUs] + [ABC B SKUs] + [ABC C SKUs])
```
