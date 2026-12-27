# Project guide: hyndman.forecasting

`hyndman.forecasting` is a learnr2 tutorial package with one tutorial
per chapter of *Forecasting: Principles and Practice* (3rd edition) by
Rob J Hyndman and George Athanasopoulos, covering tidy time series
structures (**tsibble**), graphics and STL decomposition (**feasts**),
benchmark forecasters, time series regression, ETS exponential
smoothing, ARIMA, dynamic harmonic/ARIMA regression, hierarchical
forecast reconciliation (**fable**), and practical forecasting issues in
R.

## Read first: making-tutorials

The rules for every tutorial live in
**[learnr2-tutorials/making-tutorials](https://github.com/learnr2-tutorials/making-tutorials)**
(locally:
[`../making-tutorials/`](https://learnr2-tutorials.github.io/making-tutorials/)):
its
[guide](https://github.com/learnr2-tutorials/making-tutorials/blob/main/guide.md)
and [style
rules](https://github.com/learnr2-tutorials/making-tutorials/blob/main/style.md).
Read them first. They are the default wherever this file is silent.

## The source

**[*Forecasting: Principles and Practice*](https://otexts.com/fpp3/)**
(3rd edition, 2021 in print; revised online) by Rob J Hyndman and George
Athanasopoulos, accompanied by CRAN package
**[fpp3](https://cran.r-project.org/package=fpp3)**.

**License: None stated (free to read online).**

**The guide’s *restate* rules apply** (§7, *The source’s license*).
Restate every chapter’s points in our own words and write original R
code and graphics rather than copying prose from the book. There is no
license acknowledgment sentence in Summary: the Introduction’s first
sentence links the chapter and `<https://otexts.com/fpp3/>`, and the
Summary repeats that link. Every tutorial is checked against the
chapter’s plain text with
`python3 tools/overlap.py <tutorial.qmd> <chapter_plain.txt>`, which
must report `0 copied run(s) of 8+ words`.

Each chapter’s tutorial:

| \# | Directory | Chapter |
|----|----|----|
| 1 | `getting-started` | [Getting Started](https://otexts.com/fpp3/intro.html) |
| 2 | `time-series-graphics` | [Time Series Graphics](https://otexts.com/fpp3/graphics.html) |
| 3 | `decomposition` | [Time Series Decomposition](https://otexts.com/fpp3/decomposition.html) |
| 4 | `time-series-features` | [Time Series Features](https://otexts.com/fpp3/features.html) |
| 5 | `forecasters-toolbox` | [The Forecaster’s Toolbox](https://otexts.com/fpp3/toolbox.html) |
| 6 | `judgmental-forecasts` | [Judgmental Forecasts](https://otexts.com/fpp3/judgmental.html) |
| 7 | `time-series-regression` | [Time Series Regression Models](https://otexts.com/fpp3/regression.html) |
| 8 | `exponential-smoothing` | [Exponential Smoothing](https://otexts.com/fpp3/exponential-smoothing.html) |
| 9 | `arima-models` | [ARIMA Models](https://otexts.com/fpp3/arima.html) |
| 10 | `dynamic-regression` | [Dynamic Regression Models](https://otexts.com/fpp3/dynamic-regression.html) |
| 11 | `hierarchical-forecasting` | [Forecasting Hierarchical and Grouped Time Series](https://otexts.com/fpp3/hierarchical-forecasting.html) |
| 12 | `advanced-forecasting` | [Advanced Forecasting Methods](https://otexts.com/fpp3/advanced.html) |
| 13 | `practical-issues` | [Some Practical Forecasting Issues](https://otexts.com/fpp3/practical.html) |

## What this package sets

- **Package name:** `hyndman.forecasting` takes lead author Rob J
  Hyndman’s surname and `forecasting` from *Forecasting: Principles and
  Practice*.
- **Data** comes from CRAN **fpp3** / **tsibble** / **tsibbledata**
  (`global_economy`, `aus_production`, `aus_retail`, `aus_arrivals`,
  `PBS`, `tourism`, `vic_elec`, `gafa_stock`, `us_employment`,
  `us_change`, `ansett`, `pedestrian`, `souvenirs`). Keep automatic
  ARIMA/ETS/reconciliation searches on compact series subsets so every
  tutorial renders in \< 20 seconds without `cache: true`.
- **Help-page exercises:** each of the first two tutorials (Chapters 1
  and 2) has exactly one help-page exercise (`?<dataset_or_function>`);
  Chapters 3 to 13 have none.
- **Voice questions:** every tutorial has three
  (`allow_audio = TRUE, allow_text = FALSE, max_seconds = 45`), usually
  one after each topic’s finished plot and one on a recent knowledge
  drop. The Introduction tells students to open the tutorial in Chrome
  or Edge.

## Departures from the guide

None.
