# Supplemental Materials and Resources

This folder contains background readings and technical documentation to help students understand the purpose of the case study and complete the time-series forecasting analysis.

## 1. Background: Understanding PM2.5

**Source:** U.S. Environmental Protection Agency (EPA) – Particulate Matter (PM) Basics

**Link:** [https://www.epa.gov/pm-pollution/particulate-matter-pm-basics](https://www.epa.gov/pm-pollution/particulate-matter-pm-basics)

**Purpose:** This resource introduces particulate matter, explains the difference between PM2.5 and other particle sizes, and discusses where particle pollution comes from and how it can affect human health.

**How to use it:** Read this resource before beginning the project to understand why monitoring and predicting PM2.5 concentrations matters.

## 2. Technical Documentation: ARIMA Modeling

**Source:** Statsmodels – ARIMA Model Documentation

**Link:** [https://www.statsmodels.org/stable/generated/statsmodels.tsa.arima.model.ARIMA.html](https://www.statsmodels.org/stable/generated/statsmodels.tsa.arima.model.ARIMA.html)

**Purpose:** This documentation explains the ARIMA model implementation in Python's Statsmodels library, including its parameters and model specifications.

**How to use it:** Refer to this documentation when developing and fitting ARIMA models. Pay particular attention to the order parameter which specifies the autoregressive (p), differencing (d), and moving average (q) components.

## 3. Additional Reference: EPA AirData

**Source:** U.S. Environmental Protection Agency – AirData

**Link:** [https://www.epa.gov/outdoor-air-quality-data](https://www.epa.gov/outdoor-air-quality-data)

**Purpose:** Provides access to publicly available air quality measurements and information about EPA air quality monitoring data.

**How to use it:** Use this resource alongside the instructions in the Data folder when accessing the original PM2.5 measurements.

## Suggested Reading Order

1. Read the EPA PM2.5 resource to understand the environmental context
2. Review the Data folder instructions and explore the EPA AirData source
3. Consult the Statsmodels ARIMA documentation when beginning the forecasting portion of the project
