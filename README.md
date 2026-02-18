## Author

Sélim Longdoz  
MSc Mathematical Sciences – Data Scientist  

- LinkedIn: https://linkedin.com/in/selim-longdoz  
- GitHub: https://github.com/SelimLgz

# House Prices Prediction – Kaggle Competition

End-to-end machine learning project based on the Ames Housing dataset.

🔗 Competition: https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques

---

## Objective

Predict house sale prices using advanced regression techniques and robust feature engineering.

Evaluation metric: Root Mean Squared Log Error (RMSLE)

---

## Project Approach

### Data Preprocessing
- Missing value handling (median / categorical encoding)
- Ordinal encoding for ordered quality features
- One-hot encoding for nominal features
- Custom feature engineering

### Feature Engineering
- Log-transformations (LotArea, GrLivArea, etc.)
- Interaction features (OverallQual × Living Area)
- Total surface and bathroom aggregation features
- Binary "has_feature" indicators

Implemented using a custom `CombinedAttributesAdder` transformer integrated into a scikit-learn `Pipeline`.

### Model Selection

Models evaluated:
- Linear Regression
- Ridge
- Random Forest
- XGBoost

Hyperparameter tuning performed using GridSearchCV and RandomizedSearchCV.

---

## Final Results

- Best public leaderboard score: **0.12822 RMSLE**
- Final ranking: **1048 / ~4000+ participants (Top 30%)**

---

## Key Skills Demonstrated

- End-to-end ML pipeline design
- Feature engineering
- Custom scikit-learn transformers
- Cross-validation strategy
- Hyperparameter tuning
- Model comparison

## Learning Insights

- Log-transforming skewed numerical features significantly improved linear models.
- Ridge regression showed strong cross-validation performance but weaker leaderboard generalization.
- XGBoost provided the best bias-variance tradeoff.

## Future Improvements

- Model ensembling
- Target encoding
- Advanced feature selection
- Stacking