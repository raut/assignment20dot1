# data/

This folder holds every file the notebooks read or write. It is not stored in
the repository (see `.gitignore`): it is about 1.6 GB, some files exceed
GitHub's 100 MB limit, the Alpha Vantage option chains are licensed data, and
the OptionsDX files are a manual download.

## Where the notebooks look for it

| Environment | Data folder |
|---|---|
| Google Colab | `/content/drive/MyDrive/data`<br>(Google Drive, mounted in the setup cell) |
| Local run | `data/` at the repository root<br>(run the notebooks from the root) |

Either default can be overridden with the `DATA_DIR` environment variable.

## Layout

| Path | Written by | Contents |
|---|---|---|
| `raw/` | 01 | Downloaded and cached source data:<br>prices, splits, benchmarks, VIX,<br>rates, earnings, `metadata.json`,<br>pre-cleaning audit |
| `raw/alphavantage/<ticker>/` | 01 | Alpha Vantage `HISTORICAL_OPTIONS`<br>chains, one Parquet file per month<br>(the primary option source) |
| `raw/optionsdx/<ticker>/` | user | OptionsDX archives, downloaded<br>manually; used only as a cross-check |
| `interim/` | 01 | Cleaned tables and the<br>post-cleaning audit |
| `processed/` | 02 | Model-ready rows and splits,<br>read by notebook 03 |
| `exports/` | 03 | Dashboard records, only when<br>`EXPORT_DASHBOARD_ARTIFACTS = True` |

Folder names are lower case, including ticker subfolders (e.g. `raw/alphavantage/spy/`).

## Rebuilding the cache

Notebook 01 downloads only files that are missing (or everything when
`REFRESH_DATA = True`). To rebuild from scratch you need:

* an Alpha Vantage API key with access to `HISTORICAL_OPTIONS`, supplied as
  the Colab secret or environment variable `ALPHAVANTAGE_API_KEY` (or typed
  when prompted). Never write the key into a notebook or file in the
  repository;
* optionally, the OptionsDX end-of-day call files for SPY, QQQ, AAPL, NVDA and
  TSLA, downloaded manually into `raw/optionsdx/<ticker>/`, for the
  cross-check in section 11 of notebook 01.

The other sources (Yahoo Finance via `yfinance`, DoltHub earnings, FRED rates)
need no key. Then run notebooks 01, 02 and 03 in order.
