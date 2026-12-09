# Stock Seasonality wiki

This wiki explains how to run the scanner and explore its historical results.

- [Getting started](Getting-Started.md): build, run with sample or downloaded data, and control the date range.
- [Exploring results](Exploring-Results.md): read the CSV output, use the dashboard, and check whether a pattern is robust.

The scanner examines every earlier and later trading-date pair within each calendar year, then compares the same month/day pair across years. It selects the pair with the highest mean adjusted-price return and the pair with the lowest. Both are selected from the same historical data used to calculate their returns, so they are research leads rather than forecasts.

For the input schema and code layout, see the [README](../README.md).
