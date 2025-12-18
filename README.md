## Walmart Weekly Sales – Model Comparison on Tabular Data

### Overview

This notebook explores the Walmart Weekly Sales dataset and focuses on comparing different regression models on real-world tabular data.
The goal is not to build a complex forecasting system, but to understand how different modeling assumptions (linear vs non-linear) affect performance on retail sales data.

The workflow follows a standard machine learning process: basic exploration, feature engineering, baseline modeling, model comparison, and evaluation.

### Exploratory Data Analysis (EDA)

The EDA was kept simple and focused:
 • Pairwise plots were generated to observe relationships between numerical variables.
 • These plots showed no strong global linear relationships, suggesting that a simple linear model might struggle.
 • Sales were analyzed across:
 • Months
 • Days of the month
 • Stores
 • Year–month combinations

This revealed clear seasonality, with higher sales in late-year months, and strong differences between stores.

#### Feature Engineering
 • The Date column was converted to a datetime type.
 • Three new features were extracted:
 • year
 • month
 • day
 • These features were added to capture temporal patterns in the data.

 ### Baseline

Before training models, a mean baseline was computed:
 • All predictions were set to the mean of Weekly_Sales.
 • Mean Absolute Error (MAE) from this baseline was used as a reference point.

This baseline helped determine whether trained models were learning meaningful patterns or simply matching the average.

### Models Trained

Three regression models were trained and compared:

1. Linear Regression
 • Used as a simple baseline model.
 • Performance was close to the mean baseline.
 • This indicated that a single global linear relationship is insufficient for this dataset.

2. Random Forest Regressor
 • A non-linear, tree-based ensemble model.
 • Significantly reduced MAE compared to linear regression.
 • Captured interactions, thresholds, and seasonal effects automatically.

3. LightGBM Regressor
 • A gradient boosting model designed for tabular data.
 • Achieved the best performance among the tested models.
 • Provided a good balance between accuracy and efficiency.

#### Key Takeaways
• Linear models are not suitable for this dataset due to strong nonlinearity and seasonal effects.
 • Tree-based and boosting models are far more effective for retail sales prediction.
 • Model choice has a much larger impact on performance than scaling or minor preprocessing changes.
 • Simple baselines are essential for understanding whether a model is actually learning useful patterns.
