# Operational KPI and SLA Performance Dashboard

**Scenario:** A fictional service operations team needs to monitor ticket volume, resolution performance and service-level agreement (SLA) compliance.

## Contents
- `data/tickets.csv` — 1,200 synthetic ticket records.
- `Operational_KPI_SLA.xlsx` — Excel copy of the source data.
- `power_bi/DAX_Measures.dax` — starter measures.
- `power_bi/Build_Guide.md` — dashboard instructions.

## Recommended KPIs
Total tickets, resolved tickets, pending tickets, SLA-met tickets, SLA breaches, SLA compliance %, resolution rate % and average resolution hours.

## Definitions
- SLA compliance % = SLA-met resolved tickets / (SLA-met + SLA-breached resolved tickets).
- Resolution rate % = resolved tickets / all tickets.
- Pending tickets are excluded from the SLA compliance denominator because their SLA outcome is not yet known.

## Build
1. Import `data/tickets.csv` into Power BI.
2. Set `Created_Date` to Date and hour fields to Decimal Number / Whole Number as appropriate.
3. Add the measures in `power_bi/DAX_Measures.dax`.
4. Create KPI cards, monthly ticket trend, department comparison, priority breakdown and SLA status visual.
5. Add slicers for date, department, priority and channel.
6. Reconcile Power BI totals with the CSV / Excel source.

## Data and claims
This is synthetic practice data, not real customer or employer data. The 1,200-row count is verifiable. Do not claim an improvement in SLA performance unless you perform and document a valid before/after comparison.
