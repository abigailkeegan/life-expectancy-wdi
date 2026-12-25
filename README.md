# Predicting Life Expectancy from World Development Indicators

We used World Bank data to ask two questions: how well can machine learning predict a country's life expectancy,
and which countries do better or worse than their GDP suggests?

Presented at Seidenberg Annual Research Day 2025 (Pace University, December 5, 2025), poster A-17, where it received
an Excellent Poster Presentation Award. [Read the abstract.](https://csis.pace.edu/~scha/SARD2025/Abstract/a17.pdf)

## Authors

- Yekaterina Donegal
- Harika Etikela
- Abigail Keegan ([@abigailkeegan](https://github.com/abigailkeegan))

Faculty advisor: Dr. Krishna M. Bathula, Seidenberg School of Computer Science and Information Systems, Pace University

## What we did

- **Data:** nine predictors from the World Development Indicators, 2000 onward, countries only. They cover GDP,
  fertility, urbanization, population, CO2, health spending, physicians, drinking water and education.
- **Models:** OLS, Ridge, LASSO, Elastic Net, Random Forest, and support vector regression (SVR) with an RBF kernel.
- **Validation:** 5-fold cross-validation that keeps all of a country's years together, so training and testing
  always use different countries.
- **Health efficiency:** we regressed life expectancy on GDP per capita, used the residual as an efficiency score,
  and grouped countries with K-Means.

## Results

Scores are averaged over five folds, with different countries used for training and testing (1,786 country-years,
167 countries).

| Model | Mean absolute error (years) | R² |
|---|---|---|
| **SVR (RBF)** | **2.31** | **0.81** |
| Ridge | 2.53 | 0.79 |
| Elastic Net | 2.53 | 0.79 |
| OLS | 2.54 | 0.79 |
| LASSO | 2.55 | 0.79 |
| Random Forest | 2.60 | 0.76 |

SVR had the lowest error, about 2.3 years on average. Its lead is modest next to how much the scores vary from fold to
fold. Random Forest fit the training data almost perfectly (R² 0.99) but had the highest error in testing.

![Error by model](figures/model_error.png)

![Predicted and actual life expectancy for the SVR model](figures/predicted_vs_actual.png)

### Health efficiency

Costa Rica, Albania and Chile live the furthest above what their GDP predicts. Chad, Eswatini and Zambia fall the
furthest below. Luxembourg also scores low, mostly because a straight line expects too much from its very high GDP.

![Countries furthest above and below expectation](figures/top_bottom_countries.png)

![Health efficiency and GDP by country](figures/health_efficiency.png)

This part covers the 131 countries with at least five years of complete data.

### Good to know

- The poster and abstract used an earlier way of splitting the data, so their numbers and model choice may differ.
- World Bank data includes some extreme single-year values, such as 14.7 years for the Central African Republic in 2009.
  We kept them as published.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook notebooks/life_expectancy.ipynb
```

The first run downloads the data from the World Bank and saves it, so later runs are faster.

## Data

World Bank, [World Development Indicators](https://databank.worldbank.org/source/world-development-indicators).
