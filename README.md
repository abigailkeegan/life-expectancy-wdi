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

## Notebooks

| Notebook | What it is |
|---|---|
| `notebooks/life_expectancy.ipynb` | Revised version. Start here. |
| `notebooks/life_expectancy_2025_original.ipynb` | The original Fall 2025 version, unchanged |

## What we did

- **Data:** nine predictors from the World Development Indicators, 2000 onward, countries only. They cover GDP,
  fertility, urbanization, population, CO2, health spending, physicians, drinking water and education.
- **Models:** OLS, Ridge, LASSO, Elastic Net, Random Forest, and support vector regression (SVR) with an RBF kernel.
- **Health efficiency:** we regressed life expectancy on GDP per capita, used the residual as an efficiency score,
  and grouped countries with K-Means.

## Original results (2025)

| Model | Validation MAE (years) | Validation R² |
|---|---|---|
| OLS | 2.51 | 0.81 |
| Ridge | 2.50 | 0.81 |
| Random Forest | 1.10 | 0.95 |
| SVR (RBF) | 1.29 | 0.91 |

Random Forest had the lowest validation error. We chose SVR because the gap between its training and validation
error was smaller. (Our abstract, written earlier, describes Ridge.)

## What changed in the revised version

The original split the data at random by row. Each country has several years of data, so the same country could be in
both training and validation, which probably makes the scores above too optimistic. The revised notebook:

- keeps all of a country's years on the same side of the split, and shows both kinds of split next to each other
- averages over five folds instead of using one split
- scales the features for SVR, which the original did not do
- downloads the data itself

## Run it

```bash
pip install -r requirements.txt
jupyter notebook notebooks/life_expectancy.ipynb
```

The first run downloads the data from the World Bank and saves it, so later runs are faster.

## Data

World Bank, [World Development Indicators](https://databank.worldbank.org/source/world-development-indicators).
