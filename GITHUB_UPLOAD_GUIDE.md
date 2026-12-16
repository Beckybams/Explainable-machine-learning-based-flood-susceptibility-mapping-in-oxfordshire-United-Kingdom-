# GitHub upload guide

## 1. Create the repository

On GitHub, create a new repository using:

**Repository name:** `oxfordshire-flood-susceptibility-ml`

**Description:** Explainable machine-learning workflow for spatial flood susceptibility mapping in Oxfordshire, UK, incorporating rainfall-extreme predictors and spatial validation.

Do not initialise the repository with a README, .gitignore, or licence if you plan to upload the prepared repository contents directly, because these files are already present.

## 2. Extract the prepared ZIP

Extract:

`Oxfordshire_Flood_Susceptibility_GitHub.zip`

Open the extracted `11_GitHub_Repository` directory and upload its contents to the root of the GitHub repository.

The repository root should contain:

```text
README.md
DATA_AVAILABILITY.md
CITATION.cff
LICENSE_NOTE.txt
requirements.txt
environment.yml
.gitignore
code/
figures/
tables/
docs/
metadata/
```

## 3. Add repository topics

Recommended topics:

- `flood-susceptibility`
- `machine-learning`
- `explainable-ai`
- `geospatial`
- `gis`
- `oxfordshire`
- `flood-risk`
- `spatial-cross-validation`
- `rainfall-extremes`
- `random-forest`
- `xgboost`
- `lightgbm`
- `shap`
- `remote-sensing`
- `python`

## 4. Update CITATION.cff

After the GitHub repository has been created, open `CITATION.cff` and replace:

`ADD_GITHUB_REPOSITORY_URL_HERE`

with the final repository URL.

For example:

`https://github.com/YOUR_USERNAME/oxfordshire-flood-susceptibility-ml`

## 5. Choose a software licence

The package currently contains `LICENSE_NOTE.txt` rather than automatically assigning a licence.

Select an appropriate software licence only after checking your institutional requirements and the redistribution terms of any material included in the repository.

## 6. Check figures

Open the `figures/` directory on GitHub and confirm that the final Oxfordshire flood-susceptibility map and other publication figures display correctly.

## 7. Check tables

Open representative CSV files under `tables/` and verify that GitHub renders the columns correctly.

## 8. Check reproducibility files

Confirm that the repository contains:

- `requirements.txt`
- `environment.yml`
- software-version metadata
- reproducibility records
- data-availability documentation

## 9. Do not upload excluded data

The public repository should not contain:

- raw GeoTIFF datasets
- raw shapefiles
- third-party datasets with restricted redistribution
- Joblib model binaries
- PKL files
- NPY/NPZ intermediate arrays
- local temporary files
- passwords, tokens, API keys, or other credentials

## 10. Final repository review

Before sharing the GitHub URL in the manuscript, open the repository in a private/incognito browser window and verify that README links, figures, tables and citation information are visible without relying on local files.
