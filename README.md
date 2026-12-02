# Egypt Solar Siting Analytics

**A machine-learning pipeline to support solar-farm site selection across Egypt.**

Egypt targets 42% renewable electricity by 2030. This project uses NASA POWER satellite/reanalysis data
(277 grid cells covering Egypt, daily, 2015-2025, about 1.1 million rows) to answer one practical question:
**where is solar energy most promising?**

> Educational project. It is a screening aid, **not** a feasibility study: it ignores land use, grid proximity, cost and permitting.

- Full report: [`project_report.pdf`](project_report.pdf)
- Executable notebook (Google Colab): [Open in Google Colab](https://colab.research.google.com/drive/1nCelyeHJ4fg-mM_08P_DzGv9cCSrgx6Y?usp=sharing)

![Solar suitability across Egypt](results/10_suitability_map.png)

*Predicted probability that a site is suitable for solar PV (blue star: Benban solar park).*

## What the project does

| Task | Model | Question | Main result |
|---|---|---|---|
| Regression | Linear Regression | Predict daily solar irradiance (GHI) from weather and location | R2 = 0.930, RMSE = 0.436 kWh/m2/day on unseen spatial blocks (baseline RMSE 1.65) |
| Classification | Logistic Regression and Decision Tree | Is a site-year suitable for solar PV? | Logistic Regression: accuracy 0.923, precision 0.959, recall 0.852, ROC-AUC 0.983. Decision Tree: recall 0.939, precision 0.880 |
| Clustering | K-Means (K = 4) | Which climate / energy zones does Egypt split into? | Silhouette = 0.408; four geographically coherent zones found **without using latitude/longitude** |

Sanity check: the grid cell nearest the Benban solar park falls in the highest-irradiance zone with a predicted suitability of 0.77.

## Data

- **Source:** [NASA POWER](https://power.larc.nasa.gov/) daily point API (free, no key), communities `RE` and `AG`.
- **Grid:** 0.5 deg latitude x 0.625 deg longitude (about 55 km), filtered with an approximate land mask: 277 sites.
- **Period:** 2015-01-01 to 2025-12-31.
- **Variables:** GHI (`ALLSKY_SFC_SW_DWN`), clear-sky GHI, clearness index, air temperature (mean/max/min), relative humidity, cloud amount, precipitation, surface pressure, wind speed at 10 m and 50 m, elevation, latitude, longitude.
- The notebook downloads and caches the data automatically; no manual download is needed.

## Methodology highlights

- **Cleaning:** no missing values were found; precipitation was capped at its 99.9th percentile; other extremes are physical and were kept.
- **Encoding:** one-hot encoded `region` (nominal), cyclical (sin/cos) encoding of month.
- **Leakage control:** clearness index and clear-sky irradiance are excluded from the regression features; GHI and temperature are excluded from the classification features because they define the label.
- **Spatial split:** train/test split (80/20) is done by **spatial blocks (about 2 x 2 degrees)** so test sites are not immediate neighbours of training sites.
- **Suitability label (assumption):** a simplified PV yield proxy `GHI x (1 - 0.004 x (T_cell - 25)) x 0.80`, with `T_cell` approximated as air temperature + 20 C. A site-year is *suitable* if it is in the top 40%. A sensitivity analysis over other thresholds is included.
- **Clustering:** features are the 12-month GHI profile plus temperature, cloud, humidity, precipitation, wind and elevation; K chosen with the elbow method and silhouette score.

## Repository structure

```
ML-CapstoneProject/
├── data/
│   ├── egypt_solar_daily_clean.parquet   # cleaned daily dataset
│   └── sites_summary.csv                 # one row per site: zone, mean GHI, suitability probability
├── notebooks/
│   └── Egypt_Solar_Siting_Capstone.ipynb
├── results/                              # figures (.png) and metrics (.json / .csv)
├── README.md
└── project_report.pdf
```

## How to run

**Option 1 - Google Colab (recommended).** Open the Colab link above and choose *Runtime -> Run all*.
The notebook mounts Google Drive, creates the project folders, downloads the data from NASA POWER (the first run takes a few minutes; later runs reuse the cached files) and runs the whole pipeline.

**Option 2 - Locally.**

```bash
python -m venv venv
source venv/bin/activate            # Windows: venv\Scripts\activate
pip install pandas numpy scikit-learn matplotlib seaborn jupyter requests shapely tqdm pyarrow
jupyter notebook notebooks/Egypt_Solar_Siting_Capstone.ipynb
```

When running locally, the notebook uses `./ML-CapstoneProject` as its base folder.

## Limitations

- The irradiance data are coarser than the sampling grid: only 103 distinct mean-GHI values exist across 277 sites, so neighbouring sites are not independent.
- The suitability label is a proxy built from assumptions, not measured plant output.
- The land mask is approximate and the grid cannot resolve the Nile valley.
- Zones 3 and 4 are small (12 and 19 sites), so their boundaries are less stable.

## Next steps

Random Forest / Gradient Boosting, repeated spatial cross-validation (mean and standard deviation), PCA for cluster visualisation, distance-to-grid and land-use data, and validation against real plant output.

## Acknowledgements

Data: NASA Prediction Of Worldwide Energy Resources (POWER) Project.
