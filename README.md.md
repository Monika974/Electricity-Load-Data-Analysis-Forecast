# PJM Electricity Load Forecasting

## Project Overview
This project forecasts hourly electricity demand using the PJM hourly electricity consumption dataset.

The notebook covers data loading, preprocessing, feature engineering, model training, prediction, evaluation, visualization, and saving/loading the trained model.

## Dataset

The notebook uses:

`PJM_Load_hourly.csv`

Expected columns:

- `Datetime`
- `PJM_Load_MW`

The dataset contains hourly electricity load observations.

## Project Workflow

1. Load the electricity consumption dataset
2. Inspect the dataset
3. Prepare datetime-based features
4. Create lag-based features
5. Split the data into training and testing sets
6. Scale the input features
7. Train an `MLPRegressor`
8. Generate electricity-load predictions
9. Evaluate the predictions
10. Compare actual vs predicted load
11. Save and reload the trained model

## Machine Learning Model

The forecasting model used in the notebook is:

**MLPRegressor (Multi-Layer Perceptron)**

Configuration used in the notebook:

- Hidden layers: `(100, 50, 25)`
- Activation: `relu`
- Solver: `adam`
- Maximum iterations: `1000`
- Random state: `42`

## Features

The notebook uses time-based and lag-related information, including features such as:

- Hour
- Day
- Month
- Weekday
- Lagged electricity load

## Evaluation

The notebook evaluates the forecasting model using:

- R² score
- MAPE (Mean Absolute Percentage Error)

It also visualizes actual vs predicted electricity demand.

## Saved Model Files

The project can include the following trained artifacts:

```text
electricity_forecasting_model.pkl
electricity_forecasting_scaler.pkl
```

The model file stores the trained MLPRegressor, while the scaler stores the preprocessing transformation used for the model inputs.

## Project Structure

```text
PJM-Electricity-Load-Forecasting/
│
├── PJM_Electricity_Load_Forecasting.ipynb
├── PJM_Load_hourly.csv
├── electricity_forecasting_model.pkl
├── electricity_forecasting_scaler.pkl
└── README.md
```

> If the dataset is too large for GitHub, keep it out of the repository and provide instructions in the README for obtaining it.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Joblib
- Jupyter Notebook / Google Colab

## Installation

```bash
pip install pandas numpy matplotlib scikit-learn joblib jupyter
```

## Run the Project

1. Clone the repository.
2. Place `PJM_Load_hourly.csv` in the project directory if it is not included.
3. Open `PJM_Electricity_Load_Forecasting.ipynb`.
4. Run the notebook cells in order.

## Loading the Trained Model

```python
import joblib

model = joblib.load("electricity_forecasting_model.pkl")
scaler = joblib.load("electricity_forecasting_scaler.pkl")
```

Use the same feature order and preprocessing used during training when making new predictions.

## Future Improvements

- Use time-series specific train/test splitting
- Compare additional forecasting algorithms
- Tune neural-network hyperparameters
- Add RMSE and MAE evaluation
- Add longer historical lag features
- Build an interactive forecasting dashboard
- Deploy the forecasting model as an API or web application

## Author

**Monica Thombre**

AI & Data Science Engineering Student
