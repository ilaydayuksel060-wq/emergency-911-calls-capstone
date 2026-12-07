# 911 Emergency Calls: Temporal Patterns, Call-Volume Prediction and Geospatial Hotspots

An end-to-end data science project on more than 660,000 emergency (911) calls. The project looks at **when** calls happen, **why** people call, **where** calls cluster, and how well daily call volume can be **predicted** from calendar features alone.

## Research questions

1. How does call volume vary by hour, weekday, month and season?
2. Which call reasons (EMS, Fire, Traffic) dominate, and do their patterns differ?
3. Can daily call volume be predicted from calendar information?
4. Are there geographic hotspots with a high concentration of calls?

## Data

| | |
|---|---|
| File | `911.csv` (not included in this repository because of its size) |
| Source | Emergency 911 Calls dataset, Montgomery County, Pennsylvania (Kaggle) |
| Size | 663,522 calls × 9 columns |
| Key columns | `timeStamp`, `title` (reason: description), `lat`, `lng`, `twp` (township), `zip` |
| Missing values | `zip`: 80,199 · `twp`: 293 · all other columns complete |

To run the notebooks, download the dataset and place it at `Data/911.csv`.

## Methods

| Notebook | Content |
|---|---|
| `01_data_cleaning.ipynb` | Parse timestamps; derive Year, Month, Day, Hour and DayOfWeek; extract the call **Reason** from `title` (e.g. `EMS: BACK PAINS` → `EMS`); check missing values |
| `02_EDA_911_calls.ipynb` | Call counts by reason, hour, weekday and month |
| `03_visualizations.ipynb` | Heatmaps (weekday × hour), time-series plots and seasonal decomposition |
| `04_ML_Call_Volume_Prediction.ipynb` | Aggregate calls to **daily counts**; predict them with a **Random Forest Regressor** (200 trees) using Year, Month, Day, DayOfWeek and WeekOfYear |
| `05_Geospatial_Hotspot_Clustering.ipynb` | **K-Means clustering (k = 5)** on call coordinates to identify high-density regions |

### Evaluation design

The train/test split is **chronological** (last 20% of days held out, no shuffling). This avoids using future information to predict the past, which is the realistic setting for forecasting.

## Key results

- **EMS** is the most frequent call reason.
- Call volume peaks during **working hours (about 7 AM – 5 PM)** and shows clear weekly and monthly patterns.
- **Daily call-volume prediction** (test set): **MAE ≈ 74.6 calls/day**, **RMSE ≈ 109.2 calls/day**. The gap between RMSE and MAE suggests a few days with unusually high volume that calendar features alone cannot explain.
- **Geospatial clustering** groups calls into **5 regions**, with call volume concentrated in a few of them.

## Limitations and next steps

- **No baseline yet:** compare the Random Forest with a simple benchmark (e.g. the average for the same weekday) to show how much the model adds.
- **Choice of k:** select the number of clusters with the elbow method or silhouette scores instead of fixing k = 5.
- **Spikes in volume:** days with extreme volume (e.g. storms) could be explained with external data such as weather or holidays.
- **Econometric extension:** a count-data regression (Poisson / negative binomial) with weekday and month effects would give interpretable effects alongside the predictive model.

## Tools

Python · pandas · NumPy · Matplotlib · Seaborn · scikit-learn · Jupyter Notebook

## Repository structure

```
├── Data/                         # place 911.csv here (not tracked)
├── 01_data_cleaning.ipynb
├── 02_EDA_911_calls.ipynb
├── 03_visualizations.ipynb
├── 04_ML_Call_Volume_Prediction.ipynb
├── 05_Geospatial_Hotspot_Clustering.ipynb
└── README.md
```

## Author

İlayda Yüksel
