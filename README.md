# Finland apartment forecast

I built this Excel workbook to practice forecasting. It estimates quarterly reported new-dwelling sales in Finland and, separately, how many dwellings will be completed in blocks of flats. The workbook uses data through **2026 Q3** and forecasts **2026 Q4 to 2027 Q3**.

- [Excel workbook](https://github.com/eeldii/finnish-construction-forecast/blob/main/Finland%20apartment%20forecast.xlsx) for the data, formulas, scenarios, and charts.
- [Project paper](https://github.com/eeldii/finnish-construction-forecast/blob/main/Finland%20apartment%20forecast%20-%20project%20paper.pdf) for the model formulas, a worked example, and the backtest.

## Run a forecast

1. Download the workbook, open it in Excel, and start on the **Main** tab.
2. On **Forecast**, review the preset Downside, Base, and Upside scenarios. For a custom case, enter percentages on **Scenarios** in C14:E17 or C18:E21. Each row is one quarter. The inputs are Finland’s employment rate, year-over-year real GDP growth, and the ECB deposit rate.
3. Return to **Forecast** for quarterly counts and four-quarter totals, or open **Forecast graphs** to compare the cases. If a custom sales forecast falls below 150, lower the chart’s y-axis minimum to show it.

## How the models work

- **Basic model** starts from reported sales in the same quarter a year earlier and adjusts for changes in employment, real GDP growth, and the ECB deposit rate.
- **RS model** starts from recent sales. It compares two four-quarter medians to set a baseline, then applies the Basic model’s relative differences between scenarios.
- **Apartment completions** are estimated from starts four to six quarters earlier. The estimate is the same across the sales scenarios.

| Four-quarter forecast | Downside | Base | Upside |
| --- | ---: | ---: | ---: |
| Reported sales, Basic model | 954 | 1,026 | 1,110 |
| Reported sales, RS model | 873 | 940 | 1,017 |
| Apartment completions | 9,866 | 9,866 | 9,866 |

## What the backtest showed

The **Long backtest** tab compares both sales models with a simple benchmark that repeats sales from the same quarter the year before. Across 2020 Q1 to 2026 Q3, the RS model had the lowest average absolute error. The Basic model was more accurate from 2023 Q1 onward. Both models overestimated sales especially in 2022.

The test covers 27 quarters and uses revised historical data. Reported sales have partial coverage, and the source changes in 2026 Q2. The workbook’s **Main** and **History explanations** tabs describe the inputs and their sources.

Created by Elias D'Incau.
