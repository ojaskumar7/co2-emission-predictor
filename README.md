# CO₂ Emissions Predictor

Predicting CO₂ emissions per capita across countries using socioeconomic and energy data from [Our World in Data](https://github.com/owid/co2-data).

---

## Overview

This project builds a machine learning regression model to estimate a country's CO₂ emissions per capita given its GDP, population, and energy consumption patterns. The analysis covers 150+ countries from 2000 onwards and demonstrates end-to-end ML workflow including data cleaning, leakage detection, feature engineering, model tuning, interpretability, and deployment.

---

## Key Results

| Model | R² | RMSE | MAE |
|---|---|---|---|
| Linear Regression | ~0.58 | ~0.54 | ~0.43 |
| Random Forest | ~0.86 | ~0.31 | ~0.16 |
| XGBoost (Tuned) | ~0.88 | ~0.29 | ~0.17 |

---

## Highlights

- **Data leakage detection** — identified and removed fuel-specific features (coal, oil, gas CO₂) that directly compose the target variable, correcting artificially high R² scores
- **Time-based train/test split** — trained on data before 2018, tested on 2018 onwards to simulate real-world forecasting
- **TimeSeriesSplit cross-validation** — used during hyperparameter tuning to prevent future data from leaking into training folds
- **RandomizedSearchCV tuning** — optimized XGBoost across 5 hyperparameters with 20 iterations
- **SHAP beeswarm analysis** — confirmed energy consumption as the dominant predictor, with GDP and population playing secondary roles
- **Regional error analysis** — computed mean absolute error by continent to identify where the model underperforms
- **Deployment demo** — model serialized with `joblib` and demonstrated on a hypothetical country input

---

## Project Structure

```
co2-emissions-predictor/
│
├── notebook/
│   └── co2_emissions.ipynb        ← full analysis notebook
│
├── models/
│   └── co2_model.pkl              ← serialized XGBoost model
│
├── data/
│   └── README.md                  ← dataset download instructions
│
├── requirements.txt
├── .gitignore
└── README.md
```

---

## Dataset

Download `owid-co2-data.csv` from the [Our World in Data CO₂ repository](https://github.com/owid/co2-data) and place it at `/content/owid-co2-data.csv` if running on Google Colab, or update the path in the notebook accordingly.

---

## Features Used

| Feature | Description |
|---|---|
| `gdp` | Gross domestic product (USD) |
| `population` | Total country population |
| `energy_per_capita` | Primary energy consumption per person |
| `gdp_growth` | Year-on-year GDP percentage change |

---

## Notebook Workflow

1. **EDA** — distribution analysis, scatter plots, correlation matrix, trend over time
2. **Preprocessing** — missing value handling, forward-fill by country, log transformation of target
3. **Feature engineering** — lag feature (`co2_lag1`), GDP growth rate
4. **Leakage detection** — identification and removal of direct sub-components of the target
5. **Modeling** — Linear Regression → Random Forest → XGBoost
6. **Tuning** — RandomizedSearchCV with TimeSeriesSplit (5 folds)
7. **Evaluation** — dynamic results table, model comparison chart, predicted vs actual, residual distribution
8. **Interpretability** — SHAP beeswarm plot, regional error breakdown by continent
9. **Deployment** — joblib serialization and sample prediction on new data

---

## Run

```bash
pip install -r requirements.txt
jupyter notebook notebook/co2_emissions.ipynb
```

Or open directly in Google Colab:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1Q8fGXUd8QQrb2A7_1r-9exH1BRAVk-6y?usp=sharing)

---

## Requirements

```
pandas
numpy
matplotlib
seaborn
scikit-learn
xgboost
shap
pycountry-convert
joblib
```

---

## Key Insights

- **Energy per capita** is the strongest predictor of CO₂ emissions by a large margin — how energy is consumed matters more than how many people consume it
- **GDP** has moderate influence but is not the primary driver once energy is controlled for
- **Non-linear models** significantly outperform linear regression, confirming complex relationships between features and emissions
- **GDP growth** showed negligible SHAP impact and could be dropped in future iterations

---

## Real World Applications

- Estimating emissions for countries with incomplete reporting infrastructure
- Detecting anomalies between reported and predicted emissions
- Simulating the impact of energy policy changes on per-capita emissions
- Supporting climate finance allocation decisions

---

## License

This project uses publicly available data from [Our World in Data](https://ourworldindata.org/co2-and-greenhouse-gas-emissions), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).