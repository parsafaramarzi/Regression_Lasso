# Lasso Regression (L1 Regularization)

Lasso regression on the diamonds dataset from seaborn, predicting price and using the L1 penalty for automatic feature selection.

## Dataset

The diamonds dataset has ~54,000 observations with numerical features (carat, depth, table, x, y, z) and categorical ones (cut, color, clarity). Categoricals are one-hot encoded and all features are standardized with StandardScaler before fitting. Standardization is necessary here — without it the regularization penalty would unfairly shrink coefficients corresponding to large-scale features just because of their units, not their actual relevance.

## Lasso vs Ridge

Ridge (L2) shrinks coefficients toward zero but never reaches it. Lasso (L1) uses the sum of absolute values as its penalty, which geometrically tends to push coefficients all the way to exactly zero — effectively removing features from the model. This makes Lasso a built-in feature selector, which is useful when you suspect a number of predictors aren't contributing.

The optimal α is selected by sweeping a log-spaced grid and picking the value that minimizes RMSE on a held-out test set.

![Performance vs alpha](output/LassoReg_Performance_vs_Alpha.png)

![Coefficient path as alpha increases](output/LassoReg_Coefficient_Path.png)

The coefficient path shows that carat dominates across all α values while most other features shrink quickly to zero. This matches the reality of diamond pricing — carat weight is the primary driver, and the other features matter much less.

## Diagnostics

![Residuals](output/LassoReg_Residual_Plot.png)

The residual plot shows a clear fanning pattern — variance grows with predicted price. This is heteroscedasticity, and it indicates the model is less reliable at higher price points. A log transform of the target would likely address this.
