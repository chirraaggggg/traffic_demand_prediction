# Traffic Demand Prediction

## Approach
1. Loaded train and test datasets.
2. Handled missing values in RoadType, Weather, and Temperature.
3. Extracted hour and minute from timestamp.
4. Created time-based features and interaction features.
5. Trained a CatBoostRegressor model.
6. Evaluated using R² score.
7. Generated submission.csv for final predictions.

## Libraries Used
- Pandas
- NumPy
- Scikit-learn
- CatBoost
- Google Colab