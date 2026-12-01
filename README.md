# Task 3: Car Price Prediction with Machine Learning

This project trains a regression model to estimate a used car's selling price from its listing details.

## Included files

- `Task3_Car_Price_Prediction.ipynb` — Colab/Jupyter notebook
- `car data.csv` — dataset supplied for the task
- `requirements.txt` — Python packages used

## Run in Google Colab

Upload the notebook and `car data.csv` to Colab. Keep the CSV in the Colab working directory, then choose **Runtime → Run all**. If prompted, upload the CSV when the notebook requests it.

## Model and evaluation

The notebook uses a train/test split and a preprocessing pipeline with one-hot encoding for categorical features and a Random Forest regressor. It reports MAE, RMSE, and R² on held-out test data, and includes actual-versus-predicted and feature-importance charts. `Car_Name` is omitted because it has many individual values and is not needed for the task's core price prediction demonstration.

The estimates are for learning purposes. Results depend on the limited dataset and should not be treated as current market valuations.
