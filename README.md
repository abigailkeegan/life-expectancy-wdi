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
- **Validation:** 5-fold cross-validation that keeps all of a country's years together, so every model is tested on
  countries it has never seen.
- **Health efficiency:** we regressed life expectancy on GDP per capita, used the residual as an efficiency score,
  and grouped countries with K-Means.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook notebooks/life_expectancy.ipynb
```

The first run downloads the data from the World Bank and saves it, so later runs are faster.

## Data

World Bank, [World Development Indicators](https://databank.worldbank.org/source/world-development-indicators).
