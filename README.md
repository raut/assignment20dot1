# Will this call option finish in the money?

A machine-learning study of stock call options. The question: looking at a call option 1, 3, 5, 7, 14,
30, 60, 90 or 180 calendar days before it expires, can a model predict whether it will finish
**In-the-Money** (`ITM`: the stock closes above the strike price on expiry day) or
**Out-of-the-Money** (`OTM`)?

The study covers five tickers with long option histories (SPY, QQQ, AAPL, NVDA and TSLA) and
daily quotes for monthly-expiry options from January 2016 to late 2026, with stock prices from
2014 as warm-up.

## The notebooks

Run them in order; each one reads the files the one before it saved.

| Notebook | What it does | Colab runtime<br>(default CPU) |
|---|---|---|
| `01_data_ingestion.ipynb` | Downloads or loads prices, option chains,<br>benchmarks, VIX, rates and earnings dates;<br>audits and cleans them | about 3–8 min<br>(cached data) |
| `02_feature_engineering.ipynb` | Builds one row per option and horizon with<br>41 inputs (technical, option and ARIMA<br>features) and the time-ordered splits | about 15 min |
| `03_modeling_and_evaluation.ipynb` | Trains and tunes six models, compares them<br>with two baselines, and scores them once on<br>a locked test year | about 27 min |

## Running them in Google Colab

1. Clone the repository and copy its `data/` folder to your Google Drive as `MyDrive/data`
   (see [`data/README.md`](data/README.md) for its layout and how to rebuild it).
2. Open a notebook in Colab and choose **Runtime → Restart session**, then **Runtime → Run all**.
3. Allow the Google Drive pop-up in the setup cell; the notebook reads and writes `MyDrive/data`.

The repository includes the cached source data notebook 01 needs, so no API key and no download
are needed, and Run all reproduces the reported results. The Alpha Vantage option files are
included for evaluation of this personal research project and will be removed afterwards; after
that, rebuilding them needs your own key (see `data/README.md`). Run locally, the notebooks use
`data/` at the repository root instead of Google Drive.

## Headline result

On the locked test year (12 monthly expiries, December 2025 to November 2026):

* Every model tells ITM from OTM far better than chance: about **0.83–0.85 balanced accuracy** over
  all horizons, against a 50 % target.
* But the option market's own probability, the Black–Scholes `N(d2)` (read off the option's
  implied volatility, no machine learning involved), scores **0.836** on the same test. Most of
  the models' skill is already in the option's price.
* Only **logistic regression** beats `N(d2)` over all horizons: Brier skill **+0.054** (95 %
  interval 0.016 to 0.090), so its Brier score (the error of its probabilities) is about 5 % lower.
* The clearest gains are at **180 days**, where the passing models improve on `N(d2)` by 10–17 %.

Notebook 03 (sections 13–17) has the full tables, the per-horizon pass/fail results and the
discussion.

## Limitations

* **Paid data.** The main option chains come from Alpha Vantage (a paid key). They are included
  here for evaluation only; once removed, rebuilding them needs your own key and about 3 hours.
* **One test year.** The verdict rests on 12 expiries in one market regime, so intervals are wide.
* **Stale quotes.** End-of-day option quotes can lag the close on days with large late moves,
  which adds noise to the option features.
* **Not a trading strategy.** Predicting ITM ignores the option's price, spreads and costs.
