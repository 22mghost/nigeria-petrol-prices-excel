# Nigeria Petrol Prices by State, Nov 2024 to May 2026

An Excel project that cleans the National Bureau of Statistics (NBS) monthly petrol price tables and turns them into one table, five pivots and a one-page dashboard.

**Question:** How did petrol prices move across Nigerian states from November 2024 to May 2026, and where are they costliest and cheapest?

**Source:** NBS Petrol Price Watch: https://microdata.nigerianstat.gov.ng/index.php/catalog/157

## Dashboard

![Dashboard: headline numbers, national trend and zone comparison](images/dashboard-1.png)

![Ten biggest percentage rises by state](images/dashboard-2.png)

## What I did

1. Downloaded the 19 monthly NBS files (November 2024 to May 2026) and copied the 37 state rows (36 states plus Abuja) and the "this month" price from each into one sheet: 703 rows.
2. Cleaned the data: trimmed state names, corrected "Nassarawa" to "Nasarawa", and confirmed exactly 37 distinct states, real dates and numeric prices.
3. Added each state's zone with XLOOKUP, using the NBS zone list (Lookups sheet), and saved the result as the final table (Clean Data).
4. Checked my monthly averages against the national averages NBS publishes. All 14 I could compare match to 2 decimals.
5. Built pivots from the Clean Data table: average price by month, by zone and month, and by state for November 2024 against May 2026 with the percentage change.
6. Built the dashboard: three headline numbers and three charts.

## Findings

1. The national average rose from ₦1,214.17 (November 2024) to ₦1,596.25 (May 2026): **+31.47%**, or ₦382.08 per litre.
2. It stayed between ₦970.59 and ₦1,061.35 from May 2025 to February 2026, then rose **52%** between February and May 2026 (₦1,051.47 to ₦1,596.25).
3. Lagos was the cheapest state in November 2024 (₦1,092.79) and the 26th costliest of 37 in May 2026. The biggest rises were Bauchi +45.2%, Edo +45.1% and Lagos +42.9%.

## Limits

1. NBS uses plain averages, not weighted by how much petrol each state buys.
2. The unit (₦ per litre) comes from the title of the May 2026 NBS file.
3. Gombe has the same price in October and November 2024 (₦1,232.80). I left it as published.
4. The May 2026 NBS PDF shows the South West zone average as ₦1,024.81, but its six states average ₦1,588.96 and so does the Excel file. I used the Excel figure.
5. The five months from December 2024 to April 2025 have no published national average to compare against, so they are not independently checked.
6. NBS states no licence (the site footer reads "All Rights Reserved"), so the original NBS files are not in this repo. The workbook holds my cleaned extract and my analysis.

## What is in the workbook

`Nigeria_Petrol_Prices.xlsx` (needs Excel 365 or 2021 for XLOOKUP)

| Sheet | What it holds |
|---|---|
| Clean Data | The final table: State, Zone, Month, Price, Source_file (703 rows) |
| Pivot | The pivots behind the dashboard |
| Dashboard | Three headline numbers and three charts |
| Cleaning Log | Every cleaning step, with rows affected and a check |
| Files_checklist | The 19 monthly files used |
| Lookups | The NBS state-to-zone list |
| Working | The combined data before the final table |
