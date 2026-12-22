# Dutch Housing Market Analysis

## Overview

This project investigates the relationship between residential
property characteristics and asking prices in the Netherlands,
using approximately 10,000 property listings.

The analysis focuses on regression modelling, statistical
inference and the assessment of model assumptions.

## Research questions

- How strongly does living area explain asking prices?
- Can logarithmic transformations improve model specification?
- Does apartment type provide additional explanatory power?
- Does price elasticity vary significantly across apartment types?

## Dataset

The dataset was collected from Funda and published on Kaggle
by Yoeri Reumkens.

[Original dataset](https://www.kaggle.com/datasets/yoerireumkens/funda-sold-houses-data-raw-dutch-columns)

The target variable is the last asking price, which may differ
from the actual transaction price.

## Methodology

- Data cleaning and exploratory data analysis
- Linear, log-log and polynomial regression
- Residual analysis and heteroskedasticity diagnostics
- Categorical variables and interaction terms
- Hypothesis testing using HC3 robust covariance estimation

## Key findings

- Living area alone explains 46.2% of the observed variation
  in asking prices under a simple linear model.
- Logarithmic transformation substantially improves residual
  variance stability.
- Accounting for apartment type increases R² from 0.298
  to 0.446 within the apartment sample.
- Allowing category-specific elasticities further increases
  R² to 0.464.
- A robust Wald test rejects the hypothesis of common
  elasticity across apartment types (p < 0.001).

All reported regression metrics are in-sample estimates.
The analysis establishes associations rather than causal effects.

![Price elasticity by apartment type](figures/elasticity_estimates.png)

## Technologies

Python, Pandas, NumPy, SciPy, scikit-learn, Matplotlib, Jupyter.

## Future work

- Out-of-sample validation
- Geographical and energy efficiency characteristics
- Extension to additional property types
- Investigation of more parsimonious model specifications