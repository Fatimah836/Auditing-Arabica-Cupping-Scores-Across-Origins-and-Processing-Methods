# Auditing-Arabica-Cupping-Scores-Across-Origins-and-Processing-Methods
SE 291 project analyzing Arabica coffee cupping scores across origins and processing methods using data preparation, regression, and clustering.
# Auditing Arabica Cupping Scores Across Origins and Processing Methods

**Course:** ISE 291: Introduction to Data Science  
**Term:** 261, 2026

## Project Overview

This project studies Arabica coffee cupping records to understand how sensory ratings relate to the holistic **Cupper Points** score. It also examines whether prediction errors differ across countries of origin and processing methods.

The model predictions are used as references for reviewing completed scorecards. A difference between a predicted and recorded score does not prove that the original score is wrong.

## Project Questions

- How well can sensory ratings estimate the Cupper Points score?
- Does adding numeric production information improve the estimates?
- Do model errors vary across origins or processing methods?
- Can clustering identify useful groups of similar sensory profiles?

## Dataset

The project uses the Arabica coffee quality data from the [Coffee Quality Database on Kaggle](https://www.kaggle.com/datasets/volpatto/coffee-quality-database-from-cqi).

The raw dataset contains **1,312 records and 53 fields**. After removing one record with all ten sensory ratings set to zero, the prepared analysis contains **1,311 records**.

The target is **Cupper Points**. Candidate inputs include nine sensory ratings—Aroma, Flavor, Aftertaste, Acidity, Body, Balance, Uniformity, Clean Cup, and Sweetness—and five numeric lot details. Country of Origin and Processing Method are used to compare prediction errors across groups.

## Analysis

The notebook documents the main project steps:

1. Inspecting variable types, missing values, repeated records, and data quality
2. Cleaning and preparing the data, including parsing mixed-format measurements and treating questionable moisture values as missing
3. Exploring relationships among sensory ratings, production details, and Cupper Points
4. Comparing Linear Regression, Ridge, and Lasso using five-fold cross-validation and held-out test data
5. Comparing sensory-only Ridge with Ridge that also uses numeric production details
6. Comparing K-Means and agglomerative clustering on the sensory ratings
7. Reviewing model errors by origin and processing method

Fields derived from the target score are excluded from the predictors to reduce target leakage.

## Main Findings

- **Lasso** had the lowest cross-validation MSE among the three regression models. Its held-out test RMSE was **0.2286**, MAE was **0.1367**, and R² was **0.6669**.
- A mean-only baseline had a test RMSE of **0.3966**.
- Sensory-only Ridge had a slightly lower test RMSE (**0.2269**) than Ridge with numeric production context (**0.2307**) on this test split.
- Agglomerative clustering at *k* = 2 had the highest silhouette score, but its groups contained 1,309 and 2 records. The two-record group is treated as an unusual-profile flag, not a reliable market segment.

## Limitations and Responsible Use

The results come from one train-test split and may not generalize to other cupping panels or coffee records. The dataset has missing metadata and unequal representation across origins. Group-level comparisons based on small samples should be interpreted carefully.

Predictions and unusual-profile flags should prompt human review, not automatic score corrections or pricing decisions. Final scoring decisions should remain with trained cuppers.

## Files

- `ISE291_Coffee_Quality_Project_Enhanced.ipynb` — notebook containing the analysis
- `arabica_ratings_raw.csv` — raw dataset required to run the notebook

Keep both files in the same folder when running the notebook. Open the notebook in Jupyter and run the cells in order.

## References

- Volpatto. (n.d.). *Coffee Quality Database from CQI* [Dataset]. [Kaggle](https://www.kaggle.com/datasets/volpatto/coffee-quality-database-from-cqi).
- jldbc. (n.d.). *Coffee Quality Database*. [GitHub](https://github.com/jldbc/coffee-quality-database).
- King Fahd University of Petroleum & Minerals. (2026). *ISE 291: Introduction to Data Science* course materials, Topics 2–9.

## Contributors

Add your group members and their contributions here.
