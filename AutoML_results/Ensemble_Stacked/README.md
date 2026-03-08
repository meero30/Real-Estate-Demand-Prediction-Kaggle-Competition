# Summary of Ensemble_Stacked

[<< Go back](../README.md)


## Ensemble structure
| Model                   |   Weight |
|:------------------------|---------:|
| 58_CatBoost             |        3 |
| 65_LightGBM_Stacked     |       13 |
| 8_Default_NeuralNetwork |        1 |
| Ensemble                |       24 |

### Metric details:
| Metric   |          Score |
|:---------|---------------:|
| MAE      | 1046.7         |
| MSE      |    1.32213e+07 |
| RMSE     | 3636.11        |
| R2       |    0.996138    |
| MAPE     |    0.0491014   |



## Learning curves
![Learning curves](learning_curves.png)
## True vs Predicted

![True vs Predicted](true_vs_predicted.png)


## Predicted vs Residuals

![Predicted vs Residuals](predicted_vs_residuals.png)



[<< Go back](../README.md)
