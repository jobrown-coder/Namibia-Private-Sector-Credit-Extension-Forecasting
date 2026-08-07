# Private Sector Credit Extension (PSCE) Time Series Analysis for Namibia (2006–2026)

## Overview

This repository presents a comprehensive time series and econometric analysis of **Private Sector Credit Extension (PSCE)** in Namibia using monthly data from **January 2006 to June 2026**. The study examines how private sector credit has evolved over two decades, explores the role of monetary policy and inflation, and evaluates both the short-run and long-run dynamics of credit extension.

The analysis integrates descriptive statistics, exploratory data analysis, structural break detection, time series decomposition, econometric modelling, forecasting, and model validation within a fully reproducible **Quarto** workflow.

The project demonstrates the application of modern quantitative techniques commonly used in central banking, financial institutions, and economic research.

---

## Research Objectives

The study aims to:

- Examine long-term trends in Namibia's Private Sector Credit Extension.
- Analyse the composition of business and household credit over time.
- Investigate the relationship between private sector credit, inflation, and monetary policy.
- Determine whether a long-run equilibrium relationship exists among the variables.
- Estimate a Vector Error Correction Model (VECM).
- Evaluate short-run and long-run responses of credit to macroeconomic shocks.
- Assess the forecasting performance of the estimated model.
- Identify structural changes in Namibia's credit market.

---

## Full Document

-https://jobrown-coder.github.io/Namibia-Private-Sector-Credit-Extension-Forecasting/

---

## Dataset

**Source**

- Bank of Namibia

**Frequency**

- Monthly

**Period**

- January 2006 – June 2026

### Variables

- Private Sector Credit Extension (PSCE)
- Business Credit
- Household Credit
- Repo Rate
- Prime Lending Rate
- Consumer Price Index (CPI)

---

## Methodology

The analysis follows a complete econometric workflow consisting of:

### Data Preparation

- Data cleaning and transformation
- Missing value assessment
- Descriptive statistics
- Exploratory Data Analysis (EDA)

### Time Series Analysis

- Trend analysis
- Credit composition analysis
- STL time series decomposition
- Structural break detection (Bai–Perron)

### Econometric Analysis

- Augmented Dickey-Fuller (ADF) Test
- KPSS Stationarity Test
- Phillips-Perron (PP) Test
- Lag Length Selection
- Johansen Cointegration Test
- Vector Error Correction Model (VECM)

### Dynamic Analysis

- Impulse Response Functions
- Forecast Error Variance Decomposition
- Granger Causality Tests

### Forecasting

- Out-of-sample forecasting
- Forecast accuracy evaluation
- Multi-period forecasting

### Model Validation

- Residual diagnostics
- Stability testing
- Robustness checks using alternative lag specifications

---

## Technologies

- **R**
- **Quarto**
- **tidyverse**
- **ggplot2**
- **forecast**
- **vars**
- **urca**
- **tsDyn**
- **strucchange**
- **tseries**
- **zoo**

---

## Repository Structure

```
PSCE-Time-Series-Analysis/
│
├── README.md
├── LICENSE
├── .gitignore
│
├── Namibia PSCE Forecasting.qmd
├── index.html
├── 
│
├── data/

```

---

## Key Findings

The empirical analysis produced several important findings:

- Private Sector Credit Extension increased steadily between 2006 and 2026, although growth slowed after 2016.
- Household credit remained the largest contributor to total private sector credit throughout the study period.
- Business lending gradually shifted from overdrafts toward longer-term financing products.
- All variables were integrated of order one (I(1)) and exhibited long-run cointegration.
- The VECM confirmed that private sector credit adjusts towards a stable long-run equilibrium.
- Short-run changes in interest rates and inflation were not statistically significant drivers of private sector credit.
- Impulse response analysis showed that interest rate and inflation shocks reduce credit gradually over time.
- A significant structural break was identified in **December 2016**, marking a transition from a high-growth to a lower-growth credit regime.
- The VECM demonstrated strong forecasting performance with a **Mean Absolute Percentage Error (MAPE) of 1.49%** on the final 24 months of out-of-sample test data.

---

## Applications

The methodology presented in this project is applicable to:

- Central bank policy analysis
- Monetary policy transmission studies
- Financial sector monitoring
- Banking risk management
- Macroeconomic forecasting
- Econometric research
- Time series modelling

---

## Author

**Jo-Brown Tjatindi**

Data Science | Econometrics | Business Intelligence

*"Stronger insights, smarter decisions."*
