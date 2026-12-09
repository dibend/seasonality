# Exploring results

## Read the scanner output

The offline sample produces:

```csv
signal,ticker,buy_date,sell_date,avg_return_pct,years,win_rate_pct
long,DEMO,1/2,2/3,10.0000,3,100.0000
worst_period,DEMO,2/3,3/4,-18.1818,3,0.0000
```

Each date is a month/day, reused across calendar years. A pair contributes one return for a year only when both exact dates are trading days in that year. The scanner buys on the first date and sells on the later date **within the same calendar year**; it does not test periods that cross New Year's Day.

| Field | Meaning |
| --- | --- |
| `long` | Eligible pair with the largest mean long holding-period return. |
| `worst_period` | Eligible pair with the smallest mean long holding-period return. It is not a short-sale result. |
| `avg_return_pct` | Arithmetic mean of annual percentage returns, calculated as `100 × (sell close / buy close − 1)`. |
| `years` | Number of years with both exact trading dates; this can differ between pairs. |
| `win_rate_pct` | Percentage of those annual long returns greater than zero. |

The `ticker` value comes from the CSV filename, so a custom CSV should have a meaningful filename.

## Use the dashboard

Generate it with `bash visualize.sh IBM` or the offline sample command in [Getting started](Getting-Started.md). The standalone HTML embeds Plotly and can be opened again without a network connection.

1. **Adjusted close** shows the full price history. Look for changes in the data span or large moves that may dominate the mean.
2. **Average seasonal year** resets each calendar year to its first available trading close, then averages percentage changes for each month/day. Hover over a point to see its contributing year count. This curve is descriptive; it is calculated differently from the selected buy/sell pair returns.
3. **Selected periods** compares the mean returns of the best and worst long holding periods.
4. **Annual returns by selected period** shows each contributing year's return. Check whether the mean depends on one unusual year or is broadly repeated.

Use Plotly's hover, zoom, and legend controls to inspect dates and hide a series. The dashboard shows only the two selected pairs, not a ranking of every candidate pair.

## A practical exploration sequence

1. Start with a long history and a minimum such as five observations: `bash visualize.sh SPY --min-years 5 --start 2005-01-01 --no-open`.
2. Record each pair's dates, mean return, `years`, and win rate. Compare the annual bars, not only the mean.
3. Try a later `--start` date and regenerate the report. A pair that disappears or changes sharply is sensitive to the sample window.
4. Reserve an unseen later period for validation. A fresh run on that period can show what pair it selects, but checking a previously selected pair on holdout data requires a separate calculation; the scanner does not provide that test.

The scanner chooses extremes from many candidate pairs, creating multiple-testing bias. Exact calendar dates skip years when a date falls on a weekend or holiday. Adjustments depend on the data provider, and the results omit trading costs, slippage, taxes, and other execution constraints. Treat every pattern as an in-sample observation until it survives a separate holdout check.

Back to [wiki home](Home.md).
