# Influenza Forecasting (Time Series in R)

Time series forecasting of influenza prevalence built as part of a Statistical Analysis course.  
This project clusters seasonal influenza patterns, then forecasts influenza patient percentage four weeks ahead.

## Goal

* Understand seasonal structure in influenza prevalence data
* Cluster influenza seasons using multivariate similarity
* Forecast near-term influenza prevalence using classical statistical time series models
* Evaluate comparative forecasting performance

## Methods

* **Language:** R
* **Clustering:** Multidimensional Scaling (MDS) + PAM Clustering  
* **Forecasting models evaluated:**
  * Holt-Winters Exponential Smoothing
  * ARIMA (Autoregressive Integrated Moving Average)
* **Core tasks:** seasonal pattern discovery, model fitting, forward forecasting, error comparison  
* Deliverables include the original RMarkdown analysis and the final report PDF artifact.

## Repo Structure

```
.
├─ notebooks/          # source exploratory + modeling work (Rmd)
├─ data/               # influenza dataset used in modeling
└─ reports/            # final PDF

```

## Deliverables

* Notebook / source analysis → `notebooks/`
* Final report → `reports/`

## Result Summary

Seasonal influenza patterns cluster meaningfully under MDS + PAM, and both ARIMA + Holt-Winters are able to forecast short-term influenza prevalence. The project compares both model classes using multiple evaluation measures to assess forecast quality.
