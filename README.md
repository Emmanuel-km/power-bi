# Energy Usage Report (Power BI)
 
## Overview
This report shows how much energy was used, the daily average, the highest reading and the estimated energy cost.
 

<img src="energy_usage_report.png" alt="Report">
 
## Data
Sample data typed into Power BI using **Enter data**. The table is named `energy`.
 
| Date | kWh |
|---|---|
| 01 December 2026 | 10 |
| 01 December 2026 | 20 |
| 02 December 2026 | 30 |
| 02 December 2026 | 40 |
 
## Measures
 
| Measure | Formula | Meaning |
|---|---|---|
| Total kWh | `SUM(energy[kWh])` | All energy used |
| Average Daily kWh | `AVERAGEX(VALUES(energy[Date]), [Total kWh])` | Average of the daily totals |
| Peak Demand | `MAX(energy[kWh])` | Largest single reading |
| Tariff | `28` | Example price per kWh in KES |
| Cost | `[Total kWh] * [Tariff]` | Estimated energy cost |
 
## Report layout
 
| Part | Visual | Purpose |
|---|---|---|
| A | Title | Names the report |
| B | Four cards | Total kWh, Average Daily kWh, Peak Demand, Cost |
| C | Date slicer | Filters the report by date |
| D | Column chart | Compares energy used each day |
| E | Table | Lists energy and cost for each date |
 
## Results (all dates)
 
| Measure | Value |
|---|---|
| Total kWh | 100 |
| Average Daily kWh | 50 |
| Peak Demand | 40 kWh |
| Cost | KES 2,500 |
 
**Key finding:** 02 December used 70 kWh, compared with 30 kWh on 01 December.
 
## How to use
1. Open the `.pbix` file in Power BI Desktop.
2. Use the date slicer to choose a period.
3. Read the cards, chart and table, which update to match.
 
## Limitations
- The data is a small sample, not real meter readings.
- The tariff of KES 28 is an example. Replace it with the rate on your bill.
- Cost covers energy only, not other charges or taxes.
- Peak Demand is the largest reading in kWh, not true power demand in kW.
 
<hr>

<i>This was the analysis for two days, with enough data this
 would give a possibility of peak energy consumption </i>

<hr>
<hr>
