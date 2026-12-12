# 🦠 Flu Syndrome Prediction

Machine learning on Brazilian public health data (OpenDataSUS) to predict daily flu syndrome cases with Support Vector Regression. My Computer Systems thesis project at UFF.

**Stack:** Python · pandas · NumPy · scikit-learn · matplotlib · seaborn · Jupyter

---

## Overview

Flu syndromes (*síndromes gripais*: COVID-19, influenza and similar) come in seasonal waves that strain health systems. This notebook uses the 2022 mild flu syndrome notifications for the state of Minas Gerais to build daily series of infected and deceased cases, smooth them with moving averages and train a regression model that predicts future case counts.

## Model & Results

| Metric | Value |
|--------|-------|
| Algorithm | Support Vector Regression (SVR) |
| R² | 0.7208 |
| Mean Absolute Error | 0.4466 |
| RMSE | 0.5284 |

The SVR model explains about 72% of the variance in daily case counts, a solid result for an epidemiological time series. Errors are on standardised values.

## Project Structure

```
pred_sindromes_gripais/
└── Pred. Sindromes Gripais/
    ├── Predição de óbitos por gripe via datasus.ipynb   # loading, cleaning, charts, training, evaluation
    └── README.md                                        # data download notes (PT)
```

## Getting Started

1. Download the CSV files for your state from [OpenDataSUS · Notificações de Síndrome Gripal 2022](https://opendatasus.saude.gov.br/dataset/notificacoes-de-sindrome-gripal-leve-2022). The notebook uses the four Minas Gerais files.
2. Save them in the `Pred. Sindromes Gripais/` folder.
3. Install and run:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
jupyter notebook "Pred. Sindromes Gripais/Predição de óbitos por gripe via datasus.ipynb"
```

## Data

- **Source:** OpenDataSUS, the Brazilian Ministry of Health's open data portal
- **Target:** daily flu syndrome case notifications (infected and deceased series)

## Tech Stack

| Tool | Purpose |
|------|---------|
| Python | Core language |
| pandas, NumPy | Data cleaning and aggregation |
| scikit-learn | SVR model, pipelines and metrics |
| matplotlib, seaborn | Charts |
| Jupyter Notebook | Development environment |

---

## 🇧🇷 Português

Projeto de TCC (Sistemas de Computação, UFF): machine learning sobre as notificações de síndrome gripal do OpenDataSUS (Minas Gerais, 2022) para prever casos diários com SVR. R² de 0,72. Os dados são baixados no link acima e salvos na pasta do projeto antes de executar o notebook.

---

## 👤 Author

**João Pedro de Oliveira** · Full-Stack Developer · Porto, Portugal
[Portfolio](https://dropedev.vercel.app) · [LinkedIn](https://www.linkedin.com/in/dropedev)
