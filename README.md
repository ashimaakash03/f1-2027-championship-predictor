
# F1 2027 Championship Predictor

An end-to-end Machine Learning and probabilistic season simulation
project designed to predict the complete 2027 Formula 1 World Drivers'
and World Constructors' Championship standings.

## Project Objectives

- Predict complete Drivers' Championship standings.
- Predict complete Constructors' Championship standings.
- Predict Grand Prix and Sprint finishing positions.
- Estimate driver and constructor championship points.
- Estimate championship-winning probabilities.
- Analyse historical driver, constructor and circuit performance.
- Deploy an interactive web application for public access.

## Proposed Methodology

1. Historical data acquisition
2. Exploratory data analysis
3. Data preprocessing and validation
4. Feature engineering
5. Baseline model development
6. Advanced Machine Learning modelling
7. Historical season backtesting
8. Monte Carlo season simulation
9. Model explainability
10. Application development and deployment

## Technology Stack

### Current Development Stack

- Python 3.13.9
- Conda
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebooks
- Git and GitHub

### Development Environment

The project is currently developed using a dedicated
Conda environment named `f1-predictor`.

- Python: 3.13.9
- Scikit-learn: 1.7.2
- Jupyter kernel: Python (F1 Predictor)

The development environment was migrated from Python 3.14.7
(venv) to Conda after Windows Smart App Control prevented
a compiled scikit-learn extension from loading.

The Conda environment has been successfully verified using
linear regression training and prediction.

### Proposed Deployment Stack

- FastAPI
- ReactJS
- Deployment platform to be determined

## Project Directory Structure

| Directory | Purpose |
|---|---|
| data/raw | Original datasets |
| data/processed | Processed datasets |
| notebooks | Analysis and experimentation |
| src/f1_predictor | Reusable Python modules |
| configs | Project and model configurations |
| artifacts | Trained models and generated outputs |
| tests | Automated tests |
| docs | Project documentation |

## Development Principles

- Reproducibility
- Prevention of data leakage
- Objective and unbiased modelling
- Model interpretability
- Transparent evaluation and limitations

## Project Status

Under active development.

Historical data acquisition for the 2014–2026 Formula 1
seasons has been completed.

Exploratory data analysis is currently in progress, with
descriptive statistics, univariate analysis, bivariate
analysis and multivariate analysis completed.

No final championship predictions have been generated.

## Author

Ashim Aakash Roy

Big Data Analytics — FORE School of Management

## License and Disclaimer

The original project code is licensed under the MIT License.
Third-party datasets remain subject to their respective terms.

This is an independent, educational project and is not affiliated
with Formula 1, the FIA or any Formula 1 team. Predictions are
probabilistic estimates and do not guarantee actual outcomes.
