# Energy-Demand-Prediction-using-Decision-tree
Energy Demand Forecasting Using Decision Tree Regression

This project focuses on forecasting energy demand (IT_load) using historical solar generation and time-based features. A Decision Tree Regressor is used to model the relationship between energy load and influencing factors such as hour, day, month, and solar production.

Project Workflow
1. Data Loading

Dataset used: TimeSeries_TotalSolarGen_and_Load_IT_2016.csv

Loaded using pandas.read_csv()

2. Data Cleaning

Converted utc_timestamp column to datetime format

Checked for missing values

Handled missing values using forward fill (ffill) for:

IT_load_new

IT_solar_generation

Ensured dataset was clean before modeling

3. Exploratory Visualization

Plotted:

Energy Load over time

Solar Generation over time

Helped understand seasonal and daily variations

4. Feature Engineering

Extracted time-based components from the timestamp:

hour

day

month

day_of_week

Final feature set included:

Solar generation

Time-based features

Target variable:

IT_load_new (energy demand)

5. Train-Test Split

Used 80/20 manual time-based split (to preserve temporal order)

Ensures realistic forecasting evaluation

6. Model Training

Model used: DecisionTreeRegressor

Trained on historical features to predict future load

7. Model Evaluation

Calculated performance metrics:

Mean Absolute Error (MAE)

Mean Squared Error (MSE)

Root Mean Squared Error (RMSE)

Plotted:

Actual vs predicted load

Error trends

Key Libraries Used

pandas – data preprocessing

numpy – numeric operations

matplotlib – line plots & trend visualization

sklearn.tree – DecisionTreeRegressor

sklearn.metrics – error evaluation

Result Summary

The Decision Tree model successfully captured energy demand patterns using solar generation and time features, providing a baseline forecasting model for time-series energy analytics.
