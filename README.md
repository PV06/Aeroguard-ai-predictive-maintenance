# Aeroguard-ai-predictive-maintenance
End-to-end AI/ML predictive maintenance platform for aircraft engine Remaining Useful Life prediction using NASA C-MAPSS sensor data, XGBoost, LSTM, SHAP, FastAPI, Streamlit, and MLflow.

## Results

### RUL Regression Results

| Model | RMSE | MAE | R² |
|---|---:|---:|---:|
| Random Forest Regressor | 14.78 | 9.86 | 0.8745 |
| XGBoost Regressor | 16.75 | 11.79 | 0.8388 |
| LightGBM Regressor | 17.07 | 11.61 | 0.8326 |
| LSTM Regressor | 17.42 | 13.10 | 0.8262 |
| CNN Regressor | 17.05 | 13.83 | 0.8336 |
| Transformer Regressor | 17.24 | 11.92 | 0.8297 |

### Health Classification Results

| Model | Accuracy | Macro F1 |
|---|---:|---:|
| Random Forest Classifier | 0.8106 | 0.8183 |
| XGBoost Classifier | 0.7764 | 0.7851 |
| LightGBM Classifier | 0.7627 | 0.7721 |

### Best Models

The best regression model was the **Random Forest Regressor**, achieving an R² score of **0.8745**, RMSE of **14.78**, and MAE of **9.86**.

The best health classification model was the **Random Forest Classifier**, achieving **81.06% accuracy** and **0.8183 macro F1-score**.
