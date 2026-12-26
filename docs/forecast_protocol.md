
# Forecasting Protocol

## Pre-Season Forecast

The primary objective is to predict the entire 2027 Formula 1
season before its first competitive session.

Only information available at the declared forecast cutoff
may be used to generate the initial predictions.

The original pre-season forecast will be preserved.

## Rolling Forecast

A separate forecasting model may update championship
predictions as the 2027 season progresses.

Updated forecasts must not overwrite the original
pre-season predictions.

## Data Leakage Prevention

- Maintain chronological training and testing splits.
- Construct historical features using only information
  available before the relevant prediction cutoff.
- Do not use actual future race results or starting grids
  as inputs to pre-season predictions.
- Fit preprocessing transformations on training data only.

## Model Evaluation

Candidate evaluation metrics:

- Mean Absolute Error for championship points.
- Spearman rank correlation for championship standings.
- Brier score or log loss for probabilistic predictions.
- Historical season backtesting against actual outcomes.

## Uncertainty

Championship predictions will be probabilistic.

Simulation results should communicate uncertainty,
assumptions and model limitations.
