# Direct Multi-Step Real Estate Forecasting

This project implements a machine learning pipeline to forecast future continuous values across multiple sectors. The primary goal of this project was to learn how to handle time-series forecasting problems, specifically focusing on the challenges of **sparse, zero-inflated continuous data**.
The dataset was sourced from a now close Kaggle Competition containing a rich but messy dataset about China's Real Estate prices and features.


## Core Learnings & Techniques Applied

1. **Data Preprocessing & Cleaning**
   * Handled missing data across a multi-sector panel dataset using mean imputation, forward filling, and zero filling where appropriate to maintain timeline integrity.

2. **Time-Series Feature Engineering**
   * Converted raw timestamps into a supervised learning problem.
   * Engineered historical "memory" into individual rows using **Lag Features** and **Rolling Windows** (means, sums, standard deviations) to prevent data leakage while capturing trends.

3. **AutoML & Model Selection**
   * Utilized AutoML to evaluate baseline performances across various algorithms, identifying **XGBoost** as the superior model for this highly dimensional, tabular dataset.
   * Implemented **Tweedie Regression** within XGBoost to specifically handle the sparse, zero-heavy nature of the target variable.

4. **Direct Multi-Step Forecasting Strategy**
   * Avoided the compounding errors of traditional recursive forecasting.
   * Engineered shifted target variables (`shift(-h)`) to train **12 independent XGBoost models**, each acting as a dedicated "sniper" to predict a specific future horizon (Months 1 through 12).
   * Implemented a two-stage training pipeline: 
     * **Stage 1 (Evaluation):** Time-based train/test split with early stopping to find the optimal number of trees and prevent overfitting.
     * **Stage 2 (Production):** Refitting on 100% of the historical data using the tuned parameters to forecast the actual unknown future.

## Acknowledgments
* Built and conceptualized with coding assistance and architectural guidance from Google's Gemini.
