# Seal Species Classifier with PySpark and MLlib
 
Predicts which **seal species** (family Phocidae) was sighted from **where and when** the sighting happened. The project processes every seal record published on GBIF (4 GB, 2.6M records) with **Apache Spark**, trains a classifier with **MLlib**, and publishes the results in a **Tableau Public** dashboard.
 
**Random Forest: 86.8% accuracy across 15 species, compared with a 46.2% baseline.**
 
📊 **Dashboard:** [Tableau Public](https://public.tableau.com/app/profile/sebastian.perez5262/viz/BigDataAssignment_17939375584560/Dashboard1)
 
![Tableau dashboard](images/dashboard.png)
 
---
 
## Highlights
 
| Stage | Result |
|---|---|
| Raw data | 4.03 GB TSV, **2,589,918 records**, 230 columns |
| Storage | Converted to Parquet with only the useful columns: **4 GB → 71 MB (~98% smaller)** |
| Cleaning | **2,253,505 valid records (87%)**; 208,847 duplicates removed |
| Model | Random Forest (80 trees, depth 14), trained on 1.58M records |
| Test results | **Accuracy 0.868 · F1 0.879 · log-loss 0.473**, compared with a 0.462 baseline |
 
## Dataset
 
**GBIF Occurrence Download, family Phocidae (true seals)**, in Darwin Core Archive format. Each row is one seal record with its species, coordinates, date, country, record type, and 200+ other columns.
 
> GBIF.org (6 November 2026) GBIF Occurrence Download https://doi.org/10.15468/dl.fkfr55
 
The dataset isn't included in this repo because of its size (~7 GB unzipped). The notebook downloads it straight from GBIF.
 
## Pipeline
 
```
GBIF (.zip) → Spark reads the full TSV → Parquet (useful columns only)
  → Cleaning (coordinates, dates, duplicates) → Exploration with Spark SQL
  → Features (location, month, year, country, record type)
  → MLlib (Logistic Regression vs. Random Forest)
  → Evaluation → Predictions → CSV exports for Tableau
```
 
## How the volume was handled
 
| Technique | Why |
|---|---|
| Download directly into Colab with `wget` | Avoids uploading several GB to Google Drive and reading it back slowly |
| `maxPartitionBytes = 128 MB` | Reads the file in parallel blocks |
| No `inferSchema` | Avoids a second full pass over the 4 GB file |
| Parquet with selected columns | The text file is read only once; everything after works on 71 MB |
| `cache()` on reused DataFrames | Cleaning isn't recomputed for every query |
| Window functions for duplicates | Deduplicates in parallel without collecting data to the driver |
| Hyperparameter tuning on a ~400K sample | Tries several configurations fast, then retrains only the best one on the full train set |
 
## Data cleaning
 
Every record gets an exclusion reason instead of being silently dropped, so the data quality can be reported:
 
| Reason | Records |
|---|---|
| Valid | 2,253,505 |
| Duplicate | 208,847 |
| Suspicious coordinates (GBIF flags) | 35,122 |
| No species | 27,838 |
| No coordinates | 24,678 |
| Absence record | 23,792 |
| Imprecise location (>100 km) | 9,263 |
| Invalid date | 6,873 |
 
## Features
 
| Feature | How it's built | Why |
|---|---|---|
| `x, y, z` | Latitude/longitude converted to a point on a sphere | Removes the artificial jump between longitude 180 and −180 |
| `lat`, `lon` | Raw values | Trees split well on ranges |
| `month_sin`, `month_cos` | Month as an angle on a circle | December and January end up next to each other (seasonality) |
| `year` | Year of the record | Captures distribution changes over time |
| Location uncertainty | Log of the uncertainty, plus a missing flag | Coordinate quality |
| Individual count | Log of the number of individuals | Some species are seen in large colonies |
| Country, record type | `StringIndexer` + `OneHotEncoder` | Geographic context; museum vs. observation vs. sensor |
 
The model includes only species with at least 500 valid records (15 species). Training uses **inverse-frequency class weights**, so rare species count more in the loss.
 
## Results
 
| Model | Accuracy | F1 | Precision | Recall | Log-loss |
|---|---|---|---|---|---|
| Baseline (always predict the most common species) | 0.462 | — | — | — | — |
| Logistic Regression | 0.680 | 0.700 | 0.792 | 0.680 | 0.691 |
| **Random Forest** | **0.868** | **0.879** | **0.904** | **0.868** | **0.473** |
 
**Best species:** Hawaiian monk seal (F1 1.00), southern elephant seal (0.94), Weddell seal (0.88).
**Hardest species:** harp seal (0.16), Ross seal (0.20), hooded seal (0.21), leopard seal (0.36).
 
**Takeaway:** the model is reliable for species with their own habitat. Most of its mistakes are between species that share territory, as the confusion matrix in the notebook shows.
 
### Sample predictions on new sightings
 
| Location | Top prediction |
|---|---|
| Antarctic Peninsula, January | Leopard seal (54%) |
| Hawaii, July | Hawaiian monk seal (70%) |
| Baltic Sea (Sweden), May | Grey seal (57%) |
| Monterey Bay, March | Northern elephant seal (84%) |
| Netherlands, August | Harbor seal (62%) |
 
## Tableau dashboard
 
The aggregations run in Spark, and only the final tables are exported to CSV:
 
| File | One row per | Used for |
|---|---|---|
| `especies.csv` | Species | Ranking, year range, countries |
| `mapa_rejilla.csv` | Species × 1° grid cell × decade | Distribution map |
| `tendencia.csv` | Species × year × record type | Records over time |
| `registros_muestra.csv` | Record (sample of up to 300K) | Point map, month filters |
| `metricas_especie.csv` | Species × model | F1 per species |
| `resumen_modelos.csv` | Model | KPIs |
 
## How to run it
 
1. Open `seal_classifier.ipynb` in **Google Colab**.
2. Run all cells. The first cells install Java 17 and PySpark 4.0.1, then download the GBIF data.
3. The CSV exports for Tableau are saved to `/content/tableau` and downloaded as a zip.
With a standard Colab runtime (2 cores), the full Random Forest takes about 23 minutes to train.
 
## Tech stack
 
PySpark 4.0.1 · Spark SQL · Spark MLlib · Parquet · pandas · matplotlib · Tableau Public · Google Colab
 
---
 
**Author:** Sebastian Pérez García · Tecnológico de Monterrey
 
