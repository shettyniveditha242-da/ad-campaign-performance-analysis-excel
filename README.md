# Marketing Campaign Performance — Excel Analysis

An Excel analysis of 20 digital advertising campaigns (Jan–May 2024) across 4 channels, 4 regions, and 5 months — evaluating which campaigns and channels actually pay off. Built to demonstrate core spreadsheet analytics: data cleaning, VLOOKUP, formulas, PivotTables, and a dashboard.

## What's in the workbook

- **Campaign_Data** — the 20 campaigns. Columns M–V are live formulas: `PROPER(TRIM())` to clean messy channel names, `VLOOKUP` to pull each channel's benchmark CTR, and calculated CTR, conversion rate, CPC, CPA, ROAS, profit, and `IF`-based performance flags.
- **Benchmarks** — per-channel target metrics that feed the VLOOKUP formulas.
- **Analysis** — spend, revenue, and ROAS summarised by channel, region, and month using `SUMIFS` / `AVERAGEIFS`.
- **Dashboard** — headline KPIs and three charts.
- **Pivot Guide** — step-by-step instructions to build the equivalent PivotTables and PivotCharts.

## Key metric

**ROAS = Return on Ad Spend = Revenue ÷ Spend.** Above 1.0x makes money; below 1.0x loses it.

## Key findings

- **Email is the efficiency winner** — ~8.5x ROAS on the lowest spend, so every dollar works hardest there.
- **Search drives the most profit** — ~5.0x ROAS and the largest absolute profit, thanks to high purchase intent.
- **Display is the weakest channel** — only ~1.1x ROAS overall and home to the only two money-losing campaigns.
- **Overall the portfolio is healthy** at ~3.5x ROAS, but reallocating budget from Display toward Email and Search would lift returns.

## Recommendations

- Shift budget away from underperforming Display campaigns toward Email and Search.
- Pause or rework the two loss-making campaigns (ROAS below 1.0x).
- Use each channel's benchmark CTR (Benchmarks tab) to flag campaigns underperforming their target and optimise creative/targeting.

## Excel skills demonstrated

Data cleaning (`TRIM`, `PROPER`) · `VLOOKUP` · `IF` · `SUMIFS` / `AVERAGEIFS` / `COUNTIF` · ratio & percentage metrics (CTR, ROAS, CPA) · conditional formatting · charts · PivotTables (see Pivot Guide) · a KPI dashboard.

## Notes

Every figure is a live formula, so the workbook recalculates if the data changes. Figures are illustrative marketing data.
