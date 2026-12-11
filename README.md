# Plant_Biodiversity_Project.
Biological data analysis project
## Description
Projet du TP1 : recherche reproductible avec Git, GitHub et Jupyter. Le travail porte sur l'analyse exploratoire d'un jeu de données biologiques végétales.

## Dataset
Le jeu de données contient 240 observations et 7 variables :
- `Species` : espèce végétale
- `Site` : site d'échantillonnage
- `Temperature` : température
- `Rainfall` : précipitations
- `Height` : hauteur de la plante
- `Leaf_area` : surface foliaire
- `Biomass` : biomasse

Le fichier original Excel est conservé dans `data/plants_tp1_original.xlsx`. Une copie CSV est disponible dans `data/plant_data.csv`.

## Structure
```text
Plant_Biodiversity_Project/
├── data/
│   ├── plants_tp1_original.xlsx
│   ├── plant_data.csv
│   └── plant_data_cleaned.csv
├── notebooks/
│   └── analyse.ipynb
├── figures/
│   ├── leaf_area_vs_biomass.png
│   ├── biomass_by_species.png
│   └── rainfall_vs_biomass.png
├── results/
│   ├── missing_values_report.csv
│   ├── cleaning_report.csv
│   ├── descriptive_statistics.csv
│   ├── biomass_by_species.csv
│   ├── biomass_by_site.csv
│   └── correlation_matrix.csv
└── README.md
```

## Cleaning
- Exact duplicate rows are removed.
- Rows with missing `Biomass` are removed because biomass is a main response variable in the analyses.
- Missing values in other variables are retained; Pandas excludes them from calculations that require those variables. No missing values are artificially invented.

## How to run
Install the required packages:
```bash
pip install -r requirements.txt
```
Open `notebooks/analyse.ipynb` in Jupyter and run all cells from top to bottom.

## Main analyses
- Descriptive statistics for numeric variables
- Mean and median biomass by species and by site
- Pearson correlation matrix
- Scatter plots and biomass distribution by species

## Important note
Correlation does not imply causation. Interpretations are limited to the observed dataset.
