# Summary of Ensemble

[<< Go back](../README.md)


## Ensemble structure
| Model                             |   Weight |
|:----------------------------------|---------:|
| 20_LightGBM                       |        1 |
| 56_NeuralNetwork                  |        1 |
| 58_CatBoost                       |        9 |
| 61_Xgboost                        |        1 |
| 63_LightGBM                       |        2 |
| 7_Default_CatBoost                |        5 |
| 7_Default_CatBoost_GoldenFeatures |       11 |
| 8_Default_NeuralNetwork           |        2 |

### Metric details:
| Metric   |          Score |
|:---------|---------------:|
| MAE      | 1096.08        |
| MSE      |    1.46774e+07 |
| RMSE     | 3831.12        |
| R2       |    0.995713    |
| MAPE     |    0.0526327   |



## Learning curves
![Learning curves](learning_curves.png)
## True vs Predicted

![True vs Predicted](true_vs_predicted.png)


## Predicted vs Residuals

![Predicted vs Residuals](predicted_vs_residuals.png)



[<< Go back](../README.md)
