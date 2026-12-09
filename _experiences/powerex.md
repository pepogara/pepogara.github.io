---
layout: job
title: rotational analyst @ powerex
company: Powerex
position: Rotational Analyst, Quantitative Analytics
location: Vancouver, BC
start_date: 2025-05-01
skills: [Python, LightGBM, SQL, Snowflake, dbt, Git, Optimization]
---

## Overview

Powerex is an energy trading company that trades electricity across WECC in the day-ahead and real-time markets, along with natural gas and environmental credits. I joined as a Quantitative Energy Analyst co-op in summer 2025 and came back in August 2026 as a Rotational Analyst on the Quantitative Analytics team. My work sits between data engineering and machine learning: building forecasting models and the pipelines and tools that put them in front of traders.

---

## Technical Contributions

### Run-of-River Generation Forecast

- Built an hourly, week-ahead generation forecast for the run-of-river hydro facilities in BC, using plant actuals and weather forecasts as inputs.
- Chose **LightGBM** (gradient-boosted trees) because it handles tabular weather features well and is quick to retrain as new data comes in.
- The current model cuts forecast error (MAE) by about **50%** compared with the existing benchmark forecast. Work on it is ongoing.

### Automation

- Replaced a multi-model Excel workflow with a **Python** pipeline, reducing a roughly 3-day process to about 40 minutes, and presented the results to stakeholders for sign-off.

### Data Platform

- Moved model training and data cleaning for large grid datasets onto cloud compute, built as **dbt** models on **Snowflake** so that each step is versioned, code-reviewed in **Git**, and reproducible.
- Built AI tooling on top of the data platform to make it easier to find and query data. It started as a side project and is now being rolled out to the team.

### Trader Tools

- Shipped Python tools and dashboards, usually in 1–2 days, that traders use daily.
- As a co-op, built a custom optimization solver to size battery capacity by region.

---

## Key Skills & Tools

- **Machine learning:** LightGBM, time-series forecasting, Python.
- **Data:** SQL, Snowflake, dbt, Git-based code review.
- **Optimization:** custom solver for regional battery sizing.

---

[Visit Powerex Official Website](https://www.powerex.com/){: .btn .btn-sm .z-depth-1 target="_blank"}
