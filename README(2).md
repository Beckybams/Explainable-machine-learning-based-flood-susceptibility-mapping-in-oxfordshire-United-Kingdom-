# Explainable Machine Learning-Based Flood Susceptibility Mapping in Oxfordshire, United Kingdom, Incorporating Rainfall-Extreme Predictors

## Publication

This repository accompanies the research article published in *Applied Geomatics*, volume 18, article 174 (9 November 2026).

**Authors:** Becky Peremoboere Bamiekumo, Desmond Rowland Eteh, Tarinabo William, Oyinkuro Emmanuel Kalama, Elijah Ige Ohimain, Franklin N. Okeke, Sampson Owei Doutimiyerin and Ifunanya Osondu.

## Overview

This repository contains supporting materials for the geospatial and machine-learning workflow for flood susceptibility mapping in Oxfordshire, United Kingdom.

The published workflow was designed to reduce spatial leakage, retain an independent spatial test set, evaluate multiple machine-learning algorithms, and provide model interpretation and robustness diagnostics.

## Study area

- Location: Oxfordshire, United Kingdom
- Analysis CRS: British National Grid (EPSG:27700)
- Raster resolution: 30 m
- Historical flood target: 2000–2018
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

## Published results

Random Forest was selected as the final model. Approximately 20% of the study area was reserved as an untouched spatial test region using complete 5 km blocks.

| Held-out test metric | Reported value |
| --- | ---: |
| Test cells | 621,698 |
| Flood prevalence | 7.76% |
| ROC AUC | 0.867 (95% CI: 0.865–0.869) |
| Average precision | 0.490 (95% CI: 0.485–0.495) |
| Balanced accuracy | 0.758 |
| Matthews correlation coefficient | 0.463 |

Performance declined as spatial block size increased. Grouped permutation importance and model-specific SHAP identified elevation, geology, rainfall and watercourse-related variables as major controls.

External comparison with Environment Agency Flood Zones yielded an AUC of 0.785; 75.9% of Flood Zone cells were classified as High or Very High susceptibility. This comparison measures spatial concordance, not independent validation against observed flood events.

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

## Temporal leakage and external benchmark controls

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

| Directory | Purpose |
| --- | --- |
| `code/` | Analysis code and computational workflow |
| `figures/` | Research figures |
| `tables/` | Research and model evaluation tables |
| `docs/` | Supporting documentation |
| `metadata/` | Dataset and software metadata |

## Data availability

Large raw geospatial datasets and processed rasters are not included in this GitHub repository because of file size, licensing, and redistribution considerations.

See [DATA_AVAILABILITY.md](DATA_AVAILABILITY.md) for further information. Users should obtain the original datasets from their respective providers and reproduce the preprocessing workflow locally.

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

### Environment setup

Clone or download this repository and open a terminal in its root directory. If using Conda, create the environment from the supplied specification:

```bash
conda env create -f environment.yml
conda env list
```

Activate the environment using the name specified in `environment.yml`.

Alternatively, with Python 3.12 installed, create a virtual environment and install the listed dependencies (Windows PowerShell):

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Use one environment setup method, not both. Review the documentation in `docs/` and the workflow in `code/` before running the analysis. Obtain the required datasets, configure local input and output paths, and follow the preprocessing and modelling sequence described in the accompanying materials. Full reproduction requires access to the original inputs and compatible dependencies.

## Citation

If you use this workflow or its supporting materials, please cite the accompanying article:

Bamiekumo, B. P., Eteh, D. R., William, T., Kalama, O. E., Ohimain, E. I., Okeke, F. N., Doutimiyerin, S. O., & Osondu, I. (2026). Explainable machine learning-based flood susceptibility mapping in Oxfordshire, United Kingdom, incorporating rainfall-extreme predictors. *Applied Geomatics, 18*, Article 174.

See [CITATION.cff](CITATION.cff) for machine-readable citation metadata.

## Licensing

See [LICENSE_NOTE.txt](LICENSE_NOTE.txt) for licensing information. Public access to this repository does not by itself grant permission to reuse or redistribute all included materials. Third-party datasets remain subject to their respective providers’ terms and conditions.

## Disclaimer

The resulting map represents relative modelled flood susceptibility, not calibrated flood-event probabilities or an official regulatory flood-risk product. It is intended as a county-scale screening tool that complements, rather than replaces, statutory flood-risk mapping and site-specific hydraulic assessment.
