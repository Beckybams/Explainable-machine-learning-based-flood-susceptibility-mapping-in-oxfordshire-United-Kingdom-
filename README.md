# Explainable Machine Learning-Based Flood Susceptibility Mapping in Oxfordshire, United Kingdom, Incorporating Rainfall-Extreme Predictors

## Overview

This repository contains the reproducible geospatial and machine-learning workflow for flood susceptibility mapping in Oxfordshire, United Kingdom.

The revised workflow was designed to reduce spatial leakage, retain an independent spatial test set, evaluate multiple machine-learning algorithms, and provide model interpretation and robustness diagnostics.

## Study area

- Location: Oxfordshire, United Kingdom
- Analysis CRS: British National Grid (EPSG:27700)
- Raster resolution: 30 m
- Historical flood target: 2000-2018
- Primary spatial block size: 5.0 km

## Main methodological features

1. Common 30 m predictor grid.
2. Spatial block-based development and testing.
3. Training-only class balancing.
4. Five-fold spatial group cross-validation.
5. Comparison of eleven machine-learning algorithms.
6. Development-only hyperparameter optimisation.
7. Development-only threshold selection.
8. One-time evaluation on an untouched spatial test set.
9. Grouped permutation importance.
10. SHAP analysis where computationally feasible.
11. Predictor-correlation diagnostics.
12. Spatial block-size sensitivity analysis.
13. External Flood Zone spatial-concordance assessment.
14. Calibration and reliability diagnostics.

## Candidate models

- Extra Trees
- Random Forest
- LightGBM
- XGBoost
- Gradient Boosting
- Multilayer Perceptron
- Support Vector Machine
- K-Nearest Neighbours
- AdaBoost
- Logistic Regression
- Gaussian Naive Bayes

## Spatial validation

Random pixel splitting was replaced with spatial group validation because neighbouring raster cells are spatially dependent.

The primary analysis used 5.0 km blocks.

Sensitivity analyses additionally evaluated:

- 2.5 km blocks
- 5 km blocks
- 10 km blocks

No spatial block was allowed to occur simultaneously in training and validation/test partitions.

## Class balancing

Class balancing was applied only after spatial partitioning and only to training subsets.

Validation and final-test data retained their natural flood prevalence.

## Temporal leakage control

The 2025 rainfall anomaly was excluded from the predictive model because it post-dates the historical flood target.

Flood Zones 2 and 3 were excluded from predictors and used only for post-hoc external spatial-concordance analysis.

## Predictor handling

Continuous predictors were median-imputed within training folds.

Nominal categorical predictors included:

- Land use / land cover
- Bedrock geology
- Superficial geology

Categorical predictors were one-hot encoded within the training workflow.

## Model interpretation

Grouped permutation importance was calculated at the original predictor level.

Spearman correlation diagnostics were used to identify strongly correlated predictors and support cautious interpretation of feature importance.

Where computationally feasible, SHAP was applied directly to the frozen final model rather than to a surrogate model.

## Probability interpretation

Because training used balanced class samples, model outputs are interpreted primarily as relative flood-susceptibility scores rather than automatically as calibrated probabilities.

## Repository structure

```text
.
|-- README.md
|-- DATA_AVAILABILITY.md
|-- CITATION.cff
|-- LICENSE_NOTE.txt
|-- requirements.txt
|-- environment.yml
|-- .gitignore
|-- code/
|-- figures/
|-- tables/
|-- docs/
`-- metadata/
```

## Data availability

Large raw geospatial datasets and processed rasters are not included in this GitHub repository because of file size, licensing, and redistribution considerations.

Users should obtain the original datasets from their respective providers and reproduce the preprocessing workflow locally.

## Important exclusions

This GitHub package intentionally excludes:

- large GeoTIFF rasters
- raw shapefiles
- raw third-party datasets
- trained model binaries
- large Joblib objects
- large intermediate arrays
- temporary files

## Reproducibility

The final analysis was conducted using Python 3.12.

Package versions are provided in `metadata/Software_Package_Versions.csv` when available.

## Disclaimer

The resulting map represents relative modelled flood susceptibility and should not be interpreted as an official regulatory flood-risk product.
