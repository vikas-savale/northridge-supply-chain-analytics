# Northridge Lubricants: Supply Chain Analytics in Power BI

**A 7-page Power BI dashboard on order fulfillment, carriers, depots, inventory accuracy and customers, built on an 814,043-row SAP-style movement ledger: 5 depots, 12 transporters, 180 customers and 394 SKUs, Mar 2023 to Feb 2026.**

**[Open the 10-page portfolio PDF](Northridge_Supply_Chain_Dashboard.pdf)**: a quick tour of all 7 pages, the findings and the data model. The Power BI file is on the [Releases page](https://github.com/vikas-savale/northridge-supply-chain-analytics/releases).

![Executive Summary](screenshots/page1.png)

Built by [Vikas Savale](https://www.linkedin.com/in/vikas-savale), Pune. Power BI, DAX, Power Query (M). 
One-page write-up: [`docs/CASE_STUDY.md`](docs/CASE_STUDY.md).

Companion project: [Order-to-Delivery Control Tower in Excel](https://github.com/vikas-savale/northridge-order-to-delivery-control-tower), the order, stock and dispatch tools of the same company ([portfolio PDF](https://github.com/vikas-savale/northridge-order-to-delivery-control-tower/blob/main/Northridge_Order_to_Delivery_Portfolio.pdf)).

---

## What it answers

A 5-depot lubricant network posts every stock movement in SAP. The dashboard gives leadership one place to answer five questions:

1. Are we dispatching on time (SLA, OTIF, turnaround), and when not, why?
2. How do depots and transporters perform, and how much capacity headroom is left?
3. Does physical stock match SAP stock?
4. Where is old or damaged stock stuck, and what is it worth?
5. Which customers and products drive the business, and where do credit holds delay dispatch?

## Key findings

| # | Finding | Evidence |
|---|---|---|
| 1 | Service level drops at month-end | 60.0% of dispatch lines fall in the last 6 days of the month. SLA there is 71.0% vs 83.7% on regular days. Average TAT 12.2 h vs 9.3 h |
| 2 | Pune Hub is the largest and weakest depot | 41% of litres. SLA 72.7%, count accuracy 88.7%, delay rate 27.0% |
| 3 | Three reasons cause 84% of delays | Month-end peak load, inbound unloading overlap, congested aisle picking |
| 4 | Customer concentration | Top 10 customers = 49.7% of litres |
| 5 | Aged stock is a hidden cost | 7.5% of dispatched litres came from batches older than 90 days (362.43 Cr) |
| 6 | The depot-migration recount cleaned up the books | Net variance fell from -8,046.12 L to -1,932.83 L (-76%) |

## Recommendations

1. Plan extra shifts and pre-picking for the last 6 days of each month.
2. Review Pune Hub's aisle layout and inbound unloading schedule.
3. Fix the three top delay reasons in order of size.
4. Tighten FEFO and run a clearance plan for aged SKUs.
5. Add a second count pass for high-value items at Pune Hub.

## Business areas covered

| Business area | What the dashboard covers | Pages |
|---|---|---|
| Order fulfillment | SLA %, OTIF %, turnaround time, month-end peak, short dispatch | 1, 2 |
| Transportation and carriers | 12-transporter scorecard (share, SLA, TAT), transit days, POD received %, damage per 10K | 2, 3 |
| Warehouse and depot operations | 5-depot scorecard, inbound goods-receipt TAT, stock transfers (STO), capacity headroom | 1, 3 |
| Inventory management | Aging buckets, aged-stock value, days of cover, clearance of aged and damaged stock | 4 |
| Inventory accuracy (SAP vs physical) | Count accuracy, short and excess lines, variance in litres and Lakh INR, migration recount | 5 |
| Exception and root-cause analysis | Delay Pareto, delay % by depot and reason, exceptions by root cause | 6 |
| Customer and product analytics | Top-10 concentration, ABC classes, large vs small customers, credit-block holds, pack mix | 7 |

## Skills demonstrated

- **Power BI:** 7-page report with a custom dark theme, left navigation rail, synced slicers, a Reset button and alt text on the visuals.
- **DAX:** 88 measures in 9 groups. Filter-context control (`CALCULATE`, `KEEPFILTERS`, `ALLSELECTED`), variables, iterators (`SUMX`, `AVERAGEX`), a Pareto cumulative %, a dynamic ABC classification and `TOPN`.
- **Power Query (M):** 12 derived columns: SLA flag, batch age and aging buckets, month-end phase, count variance and status.
- **SAP data knowledge:** movement types 601, 101 and 311, batch-managed stock, stock transfers (STO), physical inventory counts and goods receipts.
- **Analytics craft:** KPI rules defined before building, validation against a control report, root-cause analysis (Pareto), a data dictionary and a one-page case study.

## The 7 pages

| Page | Question it answers |
|---|---|
| 1. Executive Summary | How is the network performing, and where should I look first? |
| 2. Outbound & SLA | Are dispatches on time? Which depot, carrier and days are worst? |
| 3. Depot Network & Inbound | How does stock flow in and out? How much capacity headroom is left? |
| 4. Inventory Aging | How old is the stock we ship, and what was cleared? |
| 5. Count & Migration | How well does physical stock match SAP? Did the migration clean-up work? |
| 6. Exceptions & Delays | Why do delays happen? Which reasons come first (Pareto)? |
| 7. Customers & Products | Who and what drives volume? Where is the credit-block risk? |

<table>
<tr>
<td width="50%"><img src="screenshots/page2.png" alt="Outbound and SLA"><br><sub>2. Outbound & SLA</sub></td>
<td width="50%"><img src="screenshots/page3.png" alt="Depot Network and Inbound"><br><sub>3. Depot Network & Inbound</sub></td>
</tr>
<tr>
<td width="50%"><img src="screenshots/page4.png" alt="Inventory Aging"><br><sub>4. Inventory Aging</sub></td>
<td width="50%"><img src="screenshots/page5.png" alt="Count and Migration"><br><sub>5. Count & Migration</sub></td>
</tr>
<tr>
<td width="50%"><img src="screenshots/page6.png" alt="Exceptions and Delays"><br><sub>6. Exceptions & Delays</sub></td>
<td width="50%"><img src="screenshots/page7.png" alt="Customers and Products"><br><sub>7. Customers & Products</sub></td>
</tr>
</table>

**Interactions:** Year, Depot and Category slicers on every page. Year, Depot and Category selections stay in sync across all 7 pages, the Reset button clears every page, and clicking a chart element cross-filters the other visuals on the page. A left navigation rail moves between pages. Alt text is set on the visuals.

## Data model

![Data model](screenshots/model_view.png)

*Model view. `Northridge_Ledger` has 43 columns (31 source + 12 from Power Query), so its field list scrolls.*

| Table | Type | Purpose |
|---|---|---|
| `Northridge_Ledger` | Fact (flat) | 814,043 rows, 31 source columns + 12 columns added in Power Query |
| `Dim_Date` | Calculated | Mar 2023 to Feb 2026, related to `Posting_Date` (one-to-many) |
| `_Measures` | Measure table | 88 DAX measures |
| `ABC Class` | Disconnected | A / B / C labels used by the ABC measures |

**Movement types in the ledger:** 
**601** Goods Issue (710,926 lines), 
**101** Goods Receipt (50,434), 
**311** Stock Transfer (1,532)
**COUNT** (51,151).

- Full measure code: [`dax/measures.md`](dax/measures.md)
- Date table: [`dax/dim_date.md`](dax/dim_date.md)
- Power Query for the fact table: [`powerquery/Northridge_Ledger.pq`](powerquery/Northridge_Ledger.pq)
- Column list: [`docs/DATA_DICTIONARY.md`](docs/DATA_DICTIONARY.md)
- One-page write-up: [`docs/CASE_STUDY.md`](docs/CASE_STUDY.md)

A few of the measures:

```DAX
SLA % = DIVIDE([SLA Met Lines], [SLA Lines])

OTIF Lines =
CALCULATE(
    [SLA Met Lines],
    KEEPFILTERS(Northridge_Ledger[Exception_Type] <> "Short dispatch")
)

Delay Cumulative % =
VAR _cur = [Delayed Lines]
VAR _tbl = ADDCOLUMNS(ALLSELECTED(Northridge_Ledger[Delay_Reason]), "@L", [Delayed Lines])
VAR _cum = SUMX(FILTER(_tbl, [@L] >= _cur), [@L])
RETURN IF(ISBLANK(_cur), BLANK(), DIVIDE(_cum, SUMX(_tbl, [@L])))
```

## KPI definitions

| KPI | Definition |
|---|---|
| Litres Issued | Sum of `Qty_Units x Pack_Size_L` for movement 601 |
| SLA % | Dispatch lines with TAT <= 12 h / dispatch lines that have a TAT |
| OTIF % | SLA-met lines without a "Short dispatch" exception / dispatch lines that have a TAT |
| Avg TAT Hrs | Average of (Process_End_At - Process_Start_At) in hours, movement 601 |
| Delay % | Dispatch lines with a delay reason / all dispatch lines |
| Month-end | Last 6 days of the calendar month |
| Count Accuracy % | Tally lines / all count lines (Tally = variance under 0.005 L) |
| Cycle Count Accuracy % | Count accuracy on routine cycle counts only (migration counts excluded) |
| Aged Over 90d % | Litres dispatched from batches older than 90 days / all litres dispatched |
| Days of Cover | Average stock (summed over depots) / average daily issue |
| Peak Utilization % | Average over depots of (max stock / capacity) |
| Peak Headroom % | 1 - Peak Utilization % |
| Top 10 Customer Share % | Litres of the top 10 customers / all litres |
| ABC class | A = SKUs in the first 80% of cumulative litres, B = next 15%, C = last 5% |
| Unmeasured Lines | Dispatch lines without process timestamps (27,721), left out of SLA |

## Assumptions

| Assumption | Used for |
|---|---|
| SLA threshold of 12 hours | Within_SLA flag |
| Month-end = last 6 days | Month_Phase |
| Depot capacities: Pune Hub 5.5M L, Ahmedabad 2.0M, Hyderabad 1.9M, Nagpur 1.9M, Kolhapur 1.0M | Utilization and headroom |
| 90% count-accuracy target | Dashed line on Page 5 |
| 1M litre customer cutoff | Large vs small customers on Page 7 |
| Unit costs | Value measures (Cr, Lakh) |
## Data

The ledger is a synthetic SAP-style movement ledger created for this project.

## Open the dashboard

1. Download `Northridge_Dashboard.pbix` from the [Releases page](https://github.com/vikas-savale/northridge-supply-chain-analytics/releases) (about 53 MB). The ledger CSV is attached to the same release.
2. Open it in Power BI Desktop.
3. The data is already imported, so there is nothing to refresh. To refresh, set the file path in the first Power Query step (see `powerquery/Northridge_Ledger.pq`).

## Repository

```
screenshots/    the 7 dashboard pages and the model view
dax/            measures.md, dim_date.md
powerquery/     Northridge_Ledger.pq
docs/           CASE_STUDY.md, DATA_DICTIONARY.md
```
