# Final Data Science Capstone Presentation
**Author:** Adarsh  
**Topic:** California Residential Property Valuation & Market Drivers Analysis

---

## Slide 1: Problem Statement & Objectives
- **Business Problem:** Accurately estimate median residential property values across California neighborhoods and quantify key pricing drivers.
- **Target Variable:** `MedHouseVal` (median house value in \$100,000s).
- **Success Metrics:** Minimize RMSE and MAE while maximizing $R^2$ on unseen census block groups.

## Slide 2: Dataset & Scope
- **Source:** California Housing Census Dataset (`20,640` block groups, `9` features).
- **Features:** `MedInc`, `HouseAge`, `AveRooms`, `AveBedrms`, `Population`, `AveOccup`, `Latitude`, `Longitude`.

## Slide 3: Data Cleaning & Feature Engineering
- Audited missing values (`0` nulls), duplicates (`0` exact duplicates), and extreme occupancy/room outliers.
- Filtered extreme `AveOccup > 20` and `AveRooms > 30` anomalies to stabilize linear baselines while preserving coastal/urban variance.
- Engineered `BedroomsPerRoom` and `RoomsPerPopulation` ratios.

## Slide 4: Geospatial & Exploratory Insights
- Strongest linear predictor: `MedInc` (median income).
- Clear coastal price premium around the Bay Area and Southern California coast (`Latitude`, `Longitude`).

## Slide 5: Modeling Strategy
- Leak-free `Pipeline` (`StandardScaler` for linear models) + 80/20 train-test split (`random_state=42`) + 5-fold cross-validation.
- Compared **Linear Regression**, **Ridge Regression**, **Random Forest**, and **HistGradientBoostingRegressor**.

## Slide 6: Results & Model Comparison
- **HistGradientBoostingRegressor** achieved the lowest RMSE and highest $R^2$ on holdout test data by capturing non-linear geospatial interactions.

## Slide 7: Recommendations, Limitations & Future Scope
- **Recommendations:** Prioritize coastal/income-growth corridors for valuation models; incorporate neighborhood-level geospatial features.
- **Limitations:** 1990 census target cap at `5.00001` (\$500k) and lack of recent macroeconomic/interest-rate features.
- **Future Scope:** Integrate current MLS/Zillow feeds, school-district ratings, and spatial kriging.
