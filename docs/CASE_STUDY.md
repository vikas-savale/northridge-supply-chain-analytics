# Case study: Where does service level break in a 5-depot lubricant network?

## Problem
Leadership had SAP movement data but no single view of dispatch performance, stock accuracy, aged stock and customer concentration.

## What I built
A 7-page Power BI dashboard on an 814,043-row SAP-style ledger (5 depots, 12 transporters, 180 customers, 394 SKUs, Mar 2023 to Feb 2026) with 88 DAX measures.

## Approach
1. Defined the KPIs and their rules first: 12 h SLA, month-end = last 6 days, tally tolerance, ABC thresholds.
2. Validated the ledger against a control report (row count, date range, stock never negative, migration and clearance totals) before using it.
3. Cleaned and enriched it in Power Query (12 added columns).
4. Modelled it with a date table, a measure table and a disconnected ABC table.
5. Wrote the DAX for SLA, OTIF, the delay Pareto, aging, count accuracy, utilization and ABC.
6. Designed each page around one business question.

## What the dashboard shows
- **Month-end hurts service.** 60% of dispatch lines land in the last 6 days. SLA there is 71.0% vs 83.7% on regular days.
- **Pune Hub** ships 41% of litres, with SLA 72.7%, count accuracy 88.7% and a 27.0% delay rate.
- **Delays are concentrated.** Three reasons explain 84% of delayed dispatches.
- **Aged stock.** 7.5% of dispatched litres came from batches older than 90 days (362.43 Cr). 197.6K litres were cleared through stock transfers.
- **Customers.** The top 10 customers account for 49.7% of litres.
- **Migration clean-up.** The recount cut net variance from -8,046 L to -1,933 L (-76%).

## Recommendations
1. Plan extra shifts and pre-picking for the last 6 days of each month.
2. Review Pune Hub's aisle layout and inbound unloading schedule.
3. Fix the three top delay reasons in order of size.
4. Tighten FEFO and run a clearance plan for aged SKUs.
5. Add a second count pass for high-value items at Pune Hub.

## Next steps
Star schema, invoice-level SLA, closing-stock aging from a daily stock snapshot, and a parameterised data path.

## Skills shown
- Power BI
- DAX
- Power Query
- KPI design
- Data validation
- Dashboard storytelling
- SAP MM/SD data knowledge
