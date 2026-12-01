# News Sentiment vs. Stock Price Analysis

An end-to-end financial data science project exploring how financial news sentiment relates to daily stock price movements across major technology equities (**AAPL, AMZN, GOOG, META, NVDA**).

---

## Project Structure
```text
├── .github/workflows/unittests.yml   # CI/CD pipeline
├── data/raw/                         # Historical OHLCV CSVs & raw analyst news dataset
├── notebooks/
│   ├── eda.ipynb                     # Task 1: Financial News EDA & Topic Modeling
│   └── quantitative_analysis.ipynb   # Task 2: Technical Indicators & Financial Metrics
├── scripts/                          # Automation & helper scripts
├── src/                              # Reusable modular source code
└── tests/                            # Unit tests
```

---

## Task 1: Financial News Exploratory Data Analysis (`notebooks/eda.ipynb`)
* **Dataset Scale & Coverage**: Analyzed **1,407,328** financial headlines spanning **February 13, 2009 to June 11, 2020** (US Eastern Time). Headline lengths averaged **73.12 characters** (median **64**) and **11.42 words** (median **10**), ideal for lexicon-based NLP models.
* **Topic Modeling (`CountVectorizer` & `LDA`)**: Extracted 5 core financial themes: *(1) Market Updates & Intraday Movers, (2) 52-Week Highs & Earnings Calendars, (3) Analyst Ratings & Coverage Initiation, (4) Price Target Revisions, and (5) Quarterly Earnings & Revenue Releases (`vs est`, `EPS`)*.
* **Time-Series & Intraday Patterns**: Peak daily publication spikes occurred during the **Feb–Mar 2020 COVID-19 market crash** (peaking at **2,048 articles** on `2020-03-11`). Among **55,987** articles with exact clock timestamps, **55.7%** were released between **7:00 AM and 12:59 PM ET** around the **9:30 AM ET** market open.
* **Publisher & Domain Concentration**: The top 5 publishers produced **52.93%** of all articles, while **8,088** email-attributed articles mapped to **8 unique domains**, led by **`benzinga.com` (98.13%)**.

---

## Task 2: Quantitative Technical Analysis (`notebooks/quantitative_analysis.ipynb`)
* **Data Preparation**: Loaded and validated OHLCV price history for **AAPL, AMZN, GOOG, NVDA** (`2009-01-02` to `2023-12-29`, 3,774 trading days each) and **META** (`2012-05-18` to `2023-12-29`, 2,923 trading days) with zero missing or non-positive values.
* **TA-Lib Technical Indicators**:
  * **Moving Averages (`SMA` & `EMA` — 20, 50, 200-day)**: Tracked short-, medium-, and long-term trend regimes, capturing the 2022 tech drawdown and 2023 Golden Cross recoveries.
  * **RSI (`14-day`)**: All 5 equities spent **3x to 8x more days Overbought (`>= 70`) than Oversold (`<= 30`)**, ending 2023 in a balanced Neutral zone (`51.12` to `64.30`).
  * **MACD `(12, 26, 9)`**: Identified **121–154** bullish/bearish crossovers per ticker; **META (`+1.500`)**, **GOOG (`+0.537`)**, and **NVDA (`+0.062`)** closed 2023 with positive histogram momentum.
* **PyNance Financial Metrics**:
  * **NVDA** achieved the highest cumulative return (**+24,691.75% / 47.30% annualized**) with **45.90%** annualized volatility, while **AAPL** delivered the highest risk-adjusted return (**Sharpe Ratio = 1.14**).
