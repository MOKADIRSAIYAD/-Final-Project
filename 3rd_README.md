# PR. Final Project: Data Intelligence Dashboard

Excel analysis of 240 customer transactions (sample data).

## Sheets
| Sheet | Contents |
|---|---|
| Dashboard | Filters, KPI indicators, bar, pie and line charts |
| Raw Data | Transactions, EOMONTH |
| Analysis | High-value customers, frequent product, list comparison, abbreviations, TODAY, NOW, DATEDIF, timestamp, FILTER |
| Visualizations | Filtered summary tables and charts |
| Pivot Tables | Revenue by region, product and month |
| What If | Scenario Manager and Goal Seek |
| Regression | Linear regression, Profit vs Revenue |
| Final Report | Key metrics, insights and actions |

Requires Excel 2021 or Microsoft 365 for FILTER. If Excel reports a circular reference, enable File > Options > Formulas > Enable iterative calculation.

## Steps to complete in Excel
1. **Pivot Charts:** open Pivot Tables, click inside a pivot, PivotTable Analyze > PivotChart. Use Bar/Column for Product, Pie for Region, Line for Month.
2. **Slicers:** click the Product pivot, PivotTable Analyze > Insert Slicer > Region. Right click the slicer > Report Connections > tick all three pivots.
3. **Timeline:** PivotTable Analyze > Insert Timeline > Date, then connect it the same way.
4. Move the pivot charts, slicer and timeline to the Dashboard sheet.
5. **Regression:** enable Analysis ToolPak (File > Options > Add-ins), then Data > Data Analysis > Regression. Y: `'Raw Data'!L4:L244`, X: `'Raw Data'!K4:K244`, tick Labels.
6. **Scenario Manager:** What If sheet, Data > What-If Analysis > Scenario Manager > select a scenario > Show. Set B6:B8 back to 0 afterwards.
7. **Goal Seek:** Data > What-If Analysis > Goal Seek. Set cell B11 to the value in B20 by changing B6.
