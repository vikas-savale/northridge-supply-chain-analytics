# Data dictionary: Northridge_Ledger

814,043 rows. 31 source columns plus 12 columns added in Power Query.

## Source columns (31)

| Group | Columns |
|---|---|
| When / where | Posting_Date, Depot |
| Movement | Movement_Type, Reference_Doc, Activity_Subtype |
| Product | Material_Code, Product_Name, Category, Pack_Type, Pack_Size_L, Batch_No, Batch_Mfg_Date, Unit_Cost_INR |
| Quantity | Qty_Expected_Units, Qty_Units, Qty_Damaged_Units, Qty_Leakage_Units |
| Stock | Depot_Stock_L, Depot_Capacity_L |
| Party | Counterparty, Counterparty_City |
| Process | Process_Start_At, Process_End_At, Invoice_No, EWay_Status |
| Transport | Transporter, Route_Type, Delay_Reason, POD_Date |
| Exceptions | Exception_Type, Root_Cause |

## Movement types

| Movement_Type | Meaning | Lines |
|---|---|---|
| 601 - Goods Issue (Sales) | Outbound dispatch to a customer | 710,926 |
| 101 - Goods Receipt | Inbound receipt | 50,434 |
| 311 - Stock Transfer (STO) | Transfer between depots, also used for clearance | 1,532 |
| COUNT | Physical count line | 51,151 |

Activity_Subtype values include Cycle Count (49,265), Depot Migration (943), Migration First Count (943), Migration Final Reconciled (943), Aged stock clearance (359), Damaged stock clearance (116), Unsaleable stock clearance (71) and Replenishment (43).

## Columns added in Power Query (12)

| Column         | Logic                                                                                                                          |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| Qty_Litres     | Qty_Units x Pack_Size_L                                                                                                        |
| Variance_L     | COUNT rows only: (Qty_Units + Qty_Damaged_Units + Qty_Leakage_Units - Qty_Expected_Units) x Pack_Size_L, rounded to 2 decimals |
| Count_Status   | Tally if abs(Variance_L) < 0.005, Short if negative, otherwise Excess (COUNT rows only)                                        |
| TAT_Hrs        | Hours from Process_Start_At to Process_End_At                                                                                  |
| Within_SLA     | Movement 601 with a TAT only: Yes if TAT_Hrs <= 12, else No                                                                    |
| Day_of_Month   | Day of Posting_Date                                                                                                            |
| Stock_Age_Days | Posting_Date - Batch_Mfg_Date                                                                                                  |
| Aging_Bucket   | 0-90 days, 91-180 days, 181-365 days, Over 365 days                                                                            |
| Month_Phase    | "Month-end (last 6 days)" if Day_of_Month >= last day of the month - 5, else "Regular days"                                    |
| Month_Start    | First day of the month of Posting_Date (continuous time axis)                                                                  |
| Weekday        | Weekday name of Posting_Date                                                                                                   |
| Aging_Sort     | 1 to 4, sort order for Aging_Bucket                                                                                            |
