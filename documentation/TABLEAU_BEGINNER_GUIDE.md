# PhonePe Pulse — Tableau Beginner Build Guide

This is an independent portfolio project built from the five supplied preprocessed CSV files. It is not an official PhonePe internal dashboard.

## 1. Install and open Tableau
Use Tableau Desktop or Tableau Public. Tableau Public workbooks are publicly accessible, so publish only the project data and files you are comfortable making public. Do not include credentials or private data.

## 2. Use the prepared data
Extract the accompanying project ZIP. Open Tableau → Connect → To a File → Text File. Import each CSV from `data/` as a separate data source:
- FactTransactionsByDistrict.csv
- FactUsersByDistrict.csv
- FactTransactionsByType.csv
- FactUsersByBrand.csv
- FactTopTransactions.csv

Do not physically join all five tables. They have different levels of detail (grain), and joining them row-by-row can multiply transaction and user totals. Keep them as separate data sources for the first beginner build. Build each worksheet from the matching source.

The source files cover 2018–2022 and each has 36 states. `FactTopTransactions` is a top-transaction dataset; use it for ranking views, not all-district grand totals unless you verify it is exhaustive.

## 3. Set geographic roles
In the Data pane, right-click `StateName` → Geographic Role → State/Province. Right-click `Country` if you create it, or set the map's country context to India. The supplied data has state and district names, not latitude/longitude or district boundary polygons. State-level mapping is the reliable first map. District-level mapping may need name disambiguation or an external validated geographic lookup.

## 4. Create worksheets

### Sheet A — State Transaction Map
Data source: `FactTransactionsByDistrict`
1. Double-click `StateName` to generate a map.
2. Drag `trans_counts` to Color and `amount` to Tooltip.
3. Set Marks to Filled Map if available; otherwise use Symbol Map.
4. Add `year` and `quarter` as filters; show each filter as Dropdown.
5. Rename sheet `State Transaction Map`.

### Sheet B — Transaction Trend
Data source: `FactTransactionsByDistrict`
1. Drag `Period` to Columns; choose continuous Month or Exact Date as appropriate.
2. Drag `trans_counts` to Rows.
3. Add `amount` to Tooltip.
4. Use a line mark and title `Quarterly Transaction Trend`.

### Sheet C — Payment Category
Data source: `FactTransactionsByType`
1. Drag `trans_type` to Rows and `trans_counts` to Columns.
2. Sort descending; use horizontal bars.
3. Add `amount` to Tooltip.
4. Optional: duplicate the sheet and use `amount` as the measure for value ranking.

### Sheet D — User Adoption by State
Data source: `FactUsersByDistrict`
1. Double-click `StateName` for a map.
2. Drag `registered_user_counts` to Color and Tooltip.
3. Title `Registered Users by State`.

### Sheet E — Device Brand Insights
Data source: `FactUsersByBrand`
1. Drag `brand` to Rows and `user_counts` to Columns.
2. Sort descending.
3. Add `percentage` to Tooltip. Do not sum percentage across unrelated brands/states.

### Sheet F — Top Districts
Data source: `FactTopTransactions`
1. Drag `DistrictName` to Rows and `trans_counts` to Columns.
2. Sort descending; use horizontal bars.
3. Add `amount`, `StateName`, `year`, and `quarter` to Tooltip.
4. Use Top tab in the District filter or a Top N parameter (see below).

## 5. KPI calculated fields
Create calculated fields in the corresponding data source. Tableau menu: Analysis → Create Calculated Field.

For `FactTransactionsByDistrict`:
- Total Transactions: `SUM([trans_counts])`
- Total Transaction Value: `SUM([amount])`
- Average Transaction Value: `SUM([amount]) / SUM([trans_counts])`

For `FactUsersByDistrict`:
- Registered Users: `SUM([registered_user_counts])`

For `FactTransactionsByType`:
- Transactions by Type: `SUM([trans_counts])`
- Transaction Value by Type: `SUM([amount])`

For `FactUsersByBrand`:
- Users by Device Brand: `SUM([user_counts])`

For `FactTopTransactions`:
- Top District Transactions: `SUM([trans_counts])`
- Top District Transaction Value: `SUM([amount])`

Create KPI sheets by dragging each measure to Text on the Marks card, formatting the number, and placing the sheets across the top of the dashboard. Avoid adding KPI measures from different data sources to the same worksheet.

## 6. Year-over-year calculation
Create this calculated field in `FactTransactionsByDistrict`:
```
(SUM([trans_counts]) - LOOKUP(SUM([trans_counts]), -4))
/
ABS(LOOKUP(SUM([trans_counts]), -4))
```
Name it `YoY Transaction Growth %`. Set the table calculation to compute using `Period` and partition by State if the view includes State. The `-4` offset assumes one row per quarter in the view; check the view has a complete quarterly sequence. If quarters are missing or filters remove prior-year quarters, the result can be null or misleading. Do not present it as reliable until validated.

For transaction value, replace `[trans_counts]` with `[amount]` and name it `YoY Transaction Value Growth %`.

## 7. Build 13 dropdown controls
In Tableau, ordinary field filters can be shown as Dropdown. Parameters are needed for metric selection, geographic level and Top N.

| # | Control | Implementation |
|---|---|---|
| 1 | State | `StateName` filter |
| 2 | Year | `year` filter |
| 3 | Quarter | `quarter` filter |
| 4 | District | `DistrictName` filter |
| 5 | Transaction type | `trans_type` filter |
| 6 | Device brand | `brand` filter |
| 7 | Transaction metric | Parameter: Transaction Count / Transaction Value |
| 8 | Value metric | Parameter: Amount / Average Transaction Value |
| 9 | User metric | Parameter: Registered Users / Brand Users |
| 10 | Brand share range | `percentage` range filter or dropdown if using discrete bins |
| 11 | Geographic level | Parameter: State / District |
| 12 | Top N | Integer parameter, e.g. 5, 10, 15, 20 |
| 13 | Comparison period | `year`/`quarter` filter or a comparison-period parameter |

To show a field filter as a dropdown: add the field to Filters → right-click the filter pill → Show Filter → filter card menu → Single Value (dropdown) or Multiple Values (dropdown). Use dropdowns for the categorical fields; use a range slider for percentage when that is more usable.

For parameters: right-click in Data pane → Create Parameter, define the allowed values, then Show Parameter. A parameter does not filter a view by itself; use it inside a calculated field or parameter action. Do not count a parameter as functional until it changes a displayed metric or ranking.

### Example metric parameter
Create a string parameter `Metric Selector` with values `Transaction Count` and `Transaction Value`.
Calculated field:
```
CASE [Metric Selector]
WHEN "Transaction Count" THEN SUM([trans_counts])
WHEN "Transaction Value" THEN SUM([amount])
END
```
Use this field on Rows or Color in a worksheet using `FactTransactionsByDistrict`. Show Parameter and set its display to Single Value (dropdown).

### Example Top N parameter
Create integer parameter `Top N Selector` with values 5, 10, 15, 20. Create:
```
RANK(SUM([trans_counts]), 'desc') <= [Top N Selector]
```
Place the calculated field on Filters and keep True. Compute using `DistrictName`. Use with `FactTopTransactions`.

## 8. Dashboard layout
Recommended canvas: 1366 × 900 (or Automatic while learning).
- Header: `PhonePe Pulse | Geo-Visualization & Transaction Analytics`
- First row: 4 KPI cards (transaction count, transaction value, registered users, average transaction value).
- Left panel: dropdown filters.
- Main center: state map.
- Right panel: quarterly trend and transaction type chart.
- Bottom: top districts and device brand analysis.
Use a consistent palette: deep purple, violet, teal, warm amber and neutral background. Keep titles short and tooltips informative.

## 9. Interactivity
- Dashboard → Actions → Add Action → Filter: select the state map as source and relevant charts as targets.
- Add Highlight action for category/brand comparisons if useful.
- Test every dropdown, map selection, reset and drill-down.
- For filters to control multiple sheets, use the filter card menu → Apply to Worksheets → Selected Worksheets, and select only sheets using the same compatible data source/field. Cross-data-source filtering requires compatible fields and may need a data relationship or parameter action; test it rather than assuming it works.

## 10. Validation and honest reporting
- Compare state and period totals to the supplied source CSV.
- Confirm the top-transaction table is not being treated as the exhaustive all-district total.
- Confirm the brand percentage is used in its original context and not summed across groups.
- Add a note: `Data period: 2018–2022. Source: supplied preprocessed PhonePe Pulse datasets.`
- The supplied CSV files are snapshots, not a live feed. Tableau dashboard interaction is live within the workbook; automatic fresh data requires a refreshable source and a configured extract/live connection. Do not describe static CSVs as real-time data.
- Save a local `.twb` or packaged `.twbx`. A `.twbx` is convenient for sharing because it can include local data extracts, but verify its contents and licensing before publishing.

## 11. GitHub structure
Suggested repository:
```
phonepe-pulse-tableau/
  README.md
  data/
    (cleaned CSV files)
  tableau/
    PhonePe_Pulse_Dashboard.twbx
    screenshots/
  documentation/
    data_dictionary.md
    dashboard_notes.md
```
Never commit credentials, personal data, or files you do not have permission to redistribute. Confirm the dataset's licence/terms before publishing raw data. If in doubt, publish the workbook screenshots, calculations and instructions, and link to the original public source rather than redistributing data.

## Portfolio description
Built an interactive Tableau dashboard to explore PhonePe Pulse transaction and user trends across Indian states and districts. Created geographic views, KPI cards, quarterly trend analysis, payment-category comparisons, device-brand insights, and 13 user controls. Documented data-grain limitations and validation steps for reproducible analysis.

## Interview explanation
"I worked with five preprocessed CSV datasets covering transaction activity, district-level users, transaction categories, device brands and top districts. I kept datasets at their original grains to avoid double-counting, built separate Tableau views, and combined them into an interactive dashboard. I validated totals against the source data and documented that the supplied files are periodic snapshots rather than a real-time feed."
