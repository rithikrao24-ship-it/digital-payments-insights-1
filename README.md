# PhonePe Pulse — Geo-Visualization & Transaction Analytics

An independent portfolio project built from the five preprocessed PhonePe Pulse CSV datasets supplied for this task.

## Deliverables
- `PhonePe_Pulse_Interactive_Dashboard.html` — interactive browser dashboard with 13 dropdown controls, KPIs, maps and charts.
- `data/` — cleaned CSV files used by the dashboard.
- `documentation/` — Tableau beginner build guide and calculated-field reference.
- `Data_Audit.csv` — row counts, year coverage and null checks.
- `screenshots/` — add your own screenshots after opening the dashboard.

## Run the interactive dashboard
1. Download and extract this repository.
2. Open `PhonePe_Pulse_Interactive_Dashboard.html` in Chrome, Edge or Firefox.
3. Keep an internet connection available because Plotly.js is loaded from its public CDN.
4. Use the dropdown controls at the top; select **Reset filters** to restore the default view.

## 13 interactive controls
1. State
2. Year
3. Quarter
4. District
5. Transaction type
6. Device brand
7. Primary metric (transaction count / value)
8. Map metric (transaction count / value)
9. User metric (registered users / device-brand users)
10. Geographic level (state / district)
11. Top N (5 / 10 / 15 / 20)
12. Comparison year
13. Comparison quarter

The controls update the dashboard visuals and KPI calculations where the corresponding source data supports that dimension. Transaction type and device brand filters apply to their respective category/brand visuals; they are not falsely applied to unrelated district-level fact tables.

## KPI definitions
- Transactions = sum of district transaction counts.
- Transaction value = sum of district transaction amounts.
- Registered users = sum of district registered-user counts.
- Average transaction value = transaction value / transaction count.
- YoY change = selected/current-year transaction count compared with the selected comparison year for the selected quarter(s).

## Data and modelling notes
- The source files cover 2018–2022 and include 36 states.
- The five datasets have different grains. Do not join all five fact tables row-by-row; that can multiply metrics.
- `FactTopTransactions.csv` is used for ranking visuals only and is not included in the all-district KPI totals.
- Brand `percentage` is supplied at state/year/quarter/brand grain. Do not sum percentages across unrelated groups.
- The HTML dashboard's map uses approximate state centroids for plotted markers, not official state/district boundary polygons. District markers are placed at their parent state's centroid, so the state-level map is the more meaningful geographic view.
- The uploaded CSV files are static snapshots. The dashboard is interactive, but it is not a real-time payment feed. Fresh data requires a refreshable upstream source.
- State/district names and map coordinates should be validated before using the dashboard for operational or policy decisions.

## Tableau version
The documentation folder includes a beginner-friendly guide to recreate the report in Tableau Desktop. The HTML dashboard is a completed interactive browser deliverable; it is **not** a native `.twb` or `.twbx` workbook. To submit a native Tableau workbook, complete the steps in `documentation/TABLEAU_BEGINNER_GUIDE.md`, save the workbook in Tableau, and add it to the `tableau/` folder.

## Suggested GitHub repository description
Interactive PhonePe Pulse analytics portfolio project featuring India geo-visualization, transaction KPIs, quarterly trends, payment-category analysis, device-brand adoption and 13 interactive controls.

## Suggested interview explanation
"I analysed five preprocessed PhonePe Pulse datasets covering district transactions, district users, transaction categories, device brands and top districts. I kept the datasets at their original grains to avoid double-counting, built KPI and trend calculations, and created an interactive dashboard with geographic and category-level exploration. I also documented the static-snapshot limitation and the approximate-centroid map approach."

## Source acknowledgement
PhonePe Pulse datasets supplied with the project brief. Inspired by the PhonePe Pulse public data initiative. This is an independent learning and portfolio project, not an official PhonePe product or internal company dashboard.
