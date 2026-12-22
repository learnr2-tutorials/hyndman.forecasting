
<!-- README.md is generated from README.Rmd. Edit ONLY this file if you need to make a change in README.md. But, after you edit it, you run `rmarkdown::render("README.Rmd")` in order to create the new README.md, which is the thing which is actually used. -->

# Forecasting: Principles and Practice (3e) Tutorials

<!-- badges: start -->

[![R build
status](https://github.com/learnr2-tutorials/hyndman.forecasting/workflows/R-CMD-check/badge.svg)](https://github.com/learnr2-tutorials/hyndman.forecasting/actions)
<!-- badges: end -->

Package website:
<https://learnr2-tutorials.github.io/hyndman.forecasting/>

## About this package

**hyndman.forecasting** is a collection of tutorials, one per chapter,
accompanying [*Forecasting: Principles and
Practice*](https://otexts.com/fpp3/) (3rd edition) by Rob J Hyndman and
George Athanasopoulos. Students work through each chapter’s time series
and forecasting methods in R with **fpp3** (**tsibble**, **feasts**, and
**fable**), using AI to build an analysis in their own Quarto document.
Built with **[learnr2](https://github.com/PPBDS/learnr2)**.

## Installation

``` r
remotes::install_github("learnr2-tutorials/hyndman.forecasting", dependencies = TRUE)
```

## Suggested paths

- **Full forecasting sequence:** Tutorials 1 through 13 in order from
  `tsibble` graphics, STL decomposition, and feature extraction through
  regression, ETS, ARIMA, dynamic regression, and hierarchical
  reconciliation.
- **Core applied forecasting:** Tutorials 1, 2, 3, 5, 8, and 9 for
  courses focused on exploratory decomposition, cross-validation
  accuracy, ETS, and ARIMA.
- **Advanced & operational forecasting:** Tutorials 10 through 13 for
  dynamic harmonic regression, MinT hierarchical reconciliation, complex
  seasonality, and practical production issues.

## Tutorials

    learnr2::run_tutorial(name = "getting-started",
                         package = "hyndman.forecasting")

- *Getting Started* (“getting-started”). Chapter 1.
- *Time Series Graphics* (“time-series-graphics”). Chapter 2.
- *Time Series Decomposition* (“decomposition”). Chapter 3.
- *Time Series Features* (“time-series-features”). Chapter 4.
- *The Forecaster’s Toolbox* (“forecasters-toolbox”). Chapter 5.
- *Judgmental Forecasts* (“judgmental-forecasts”). Chapter 6.
- *Time Series Regression Models* (“time-series-regression”). Chapter 7.
- *Exponential Smoothing* (“exponential-smoothing”). Chapter 8.
- *ARIMA Models* (“arima-models”). Chapter 9.
- *Dynamic Regression Models* (“dynamic-regression”). Chapter 10.
- *Forecasting Hierarchical and Grouped Time Series*
  (“hierarchical-forecasting”). Chapter 11.
- *Advanced Forecasting Methods* (“advanced-forecasting”). Chapter 12.
- *Some Practical Forecasting Issues* (“practical-issues”). Chapter 13.
