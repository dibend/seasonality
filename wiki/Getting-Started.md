# Getting started

## Build

From the repository root, install a C++17 compiler and Python 3 with `venv`, then run:

```bash
bash compile.sh
```

This builds `season`, creates `.venv`, and installs the Python downloader and dashboard dependencies. On Fedora, the required system packages are `gcc-c++`, `python3`, and `python3-pip`. For a C++-only rebuild, run `bash compile.sh --cpp-only`.

## Try the bundled data

The sample works without a network connection:

```bash
bash start.sh --csv samples/DEMO.csv 3
bash visualize.sh --csv samples/DEMO.csv --no-open
```

The first command prints two result rows. The second creates `reports/DEMO-seasonality.html`; open that file in a browser. Omit `--no-open` to ask the script to open it automatically.

## Analyze a ticker

```bash
bash start.sh IBM
bash visualize.sh IBM
```

`start.sh` downloads adjusted daily closes from Yahoo Finance through `yfinance`, saves a normalized CSV under `data/`, and runs the scanner. `visualize.sh` uses the same data and creates `reports/IBM-seasonality.html`. The default start date is `2000-01-01`, and the default minimum is three observations per date pair.

Change the sample window or minimum observations with:

```bash
bash start.sh SPY 5 --start 2005-01-01 --end 2020-01-01
bash visualize.sh SPY --min-years 5 --start 2005-01-01 --end 2020-01-01
```

`--end` is exclusive. Use the same dates and minimum for both commands when comparing their output. A downloaded CSV is reused on later runs with the same ticker and date range. Add `--refresh` to redownload it; the cache name alone does not indicate when the data was fetched.

## Use your own CSV

The file must have the exact header `Date,Close,Volume`, with one trading day per row. Dates use `YYYY-MM-DD`; close must be a finite positive adjusted price, and volume a nonnegative integer. For example:

```csv
Date,Close,Volume
2020-01-02,100.0,1000
2020-02-03,110.0,1200
```

Run `bash start.sh --csv path/to/PRICES.csv 3` or `bash visualize.sh --csv path/to/PRICES.csv --min-years 3 --no-open`. A date pair needs observations in at least the specified number of years. A short file may therefore report `No date pairs with 3 observations`; lower the minimum only if that suits the exploration.

## Save and reuse a scan

```bash
bash start.sh --csv samples/DEMO.csv > results.txt
bash visualize.sh --csv samples/DEMO.csv --results results.txt --no-open
```

The saved result must come from the same price data used to make the dashboard. You can set the HTML path with `--output path/to/report.html`.

Next: [Exploring results](Exploring-Results.md).
