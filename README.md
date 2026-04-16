# Soda Tax and Consumption: Difference-in-Differences Analysis

## Overview

This project analyzes the impact of a soda tax on consumption across cities using panel data and a difference-in-differences (DiD) framework. The goal is to estimate how the tax affects soda consumption while addressing key empirical challenges such as seasonality and anticipation effects.

The analysis is conducted entirely in Python within a reproducible Jupyter Notebook.

---

## Research Question

How does a soda tax, announced on January 1, 2023 and implemented on July 1, 2023, affect soda consumption?

---

## Data

The analysis uses four datasets:

- `median_hh_income.csv`  
  Median household income by city

- `baseline_data.csv`  
  Baseline soda prices and consumption (September 2020)

- `price_and_quantity_data.csv`  
  Monthly normalized soda prices and quantities

- `treated_data.csv`  
  Indicator for whether a city is subject to the soda tax

All data cleaning and merging are performed within the notebook.

---

## Methodology

The primary empirical strategy is a **two-way fixed effects difference-in-differences model**:

- City fixed effects control for time-invariant differences across cities  
- Time fixed effects control for common shocks, including seasonality  

### Extended Specification

The model explicitly accounts for **anticipation effects**:

- Consumers increase purchases between announcement and implementation (front-running behavior)
- The model separates:
  - Announcement effect (January 2023 onward)
  - Implementation effect (July 2023 onward)

This allows for a more accurate estimate of the policy’s impact.

---

## Key Steps

1. Data cleaning and merging  
2. Construction of treatment and timing variables  
3. Exploratory data analysis and visualization  
4. Estimation of DiD models with fixed effects  
5. Interpretation of results and identification assumptions  

---

## Results (Summary)

- Evidence of **anticipation behavior**, with increased consumption following the announcement  
- A **decline in consumption after implementation**, consistent with the tax reducing demand  
- Strong seasonal patterns, addressed using time fixed effects  

---

## Identification and Assumptions

The analysis relies on the **parallel trends assumption**, supported by:

- Visual inspection of pre-treatment trends  
- Stability of treated vs control behavior prior to announcement  

Potential limitations include:
- Anticipation effects
- Unobserved time-varying city-level shocks

---

## Reproducibility

All results are generated in: analysis.ipynb

To reproduce:
1. Place all CSV files in the same directory
2. Open the notebook in VS Code or Jupyter
3. Run all cells sequentially

No external data or hidden dependencies are used.

---

## Tools

- Python  
- pandas  
- numpy  
- matplotlib  
- statsmodels  

---

## Notes

This project is designed to mirror an applied research workflow, with emphasis on:
- clear identification strategy  
- transparent data work  
- interpretable econometric results
