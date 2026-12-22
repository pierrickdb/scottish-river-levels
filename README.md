# Scottish River Levels

**Which Scottish rivers flood together, and can gauge readings alone predict high water a day ahead?**

Group project for *Machine Learning in Python*, University of Edinburgh, 2026. We analysed twelve years of daily water levels from 392 monitoring stations.

<img src="figures/cluster_map.png" alt="Map of Scotland with 277 river stations in three clusters" width="520">

*Three regions found by k-means. The model never saw where the stations are.*

## Results

**Rivers form three broad regions: south and centre, east, and north-west.** We clustered stations only by how their levels rise and fall together. Even so, 88% of a station's five nearest neighbours fall in the same cluster, against 37% expected by chance. The boundaries are gradual (silhouette 0.18), so these are overlapping patterns rather than sharp groups.

**A simple rule beat our machine learning models at next-day prediction.** The rule says that tomorrow will be high if today was. We compared it with logistic regression and gradient boosting on a held-out period from May 2025 to October 2026:

| Method | Average precision | Precision | Recall | New events detected |
|---|---:|---:|---:|---:|
| Persistence (tomorrow = today) | **0.407** | **50.2%** | **50.2%** | 0% |
| Gradient boosting | 0.270 | 30.1% | 36.6% | **14.3%** |
| Logistic regression | 0.232 | 27.6% | 34.1% | 12.3% |

The rule has one blind spot: it can never detect the *first* day of an event. Boosting catches some of these, at the cost of more false alerts.

## Cleaning the data

Much of the work was deciding which readings to trust:

- **Gaps:** we kept stations with readings on at least 90% of days in a common period, and did not fill in missing values.
- **Sensor errors:** some readings reached 190,475 m. We removed 255 extreme values after checking that neighbouring rivers showed nothing unusual.
- **Tide gauges:** 24 series turned out to measure the sea. We found them by their 14.8-day spring–neap tidal cycle and their weak correlation with nearby rivers.

This left 277 river stations and 963,683 station-days.

<img src="figures/river_check.png" alt="Tide gauges separate clearly from rivers by tidal cycle and neighbour correlation" width="520">

## Limitations

- "High water" means a station's own top 5% of days. It is not an official flood warning level.
- The models use only past gauge readings. Rainfall forecasts and upstream levels would be the obvious next inputs.
- Cleaning rules were set using the full record. Repeating them on training data only did not change the ranking of the two main methods.

## Who did what

| Author | Contribution |
|---|---|
| **Pierrick de Boer** | Data cleaning pipeline (including tide-gauge detection), clustering, and assembling the final notebook |
| **Goodness Balogun** | Preprocessing for the prediction task |
| **Richard Mugisha** | Next-day prediction models and evaluation |
| **Nuha Hamada** | Data exploration |

The notebook includes a statement on how we used generative AI.

## Running the notebook

```bash
pip install -r requirements.txt
jupyter lab river_levels.ipynb
```

The data files were provided by the course and are based on [riverlevels.uk](https://riverlevels.uk/). They are not included here. Place `avg_river_levels.csv`, `min_river_levels.csv`, `max_river_levels.csv` and `monitoring_locations.csv` in `data/`. The full run takes several minutes.

The notebook shows the outputs of the original run. In a rerun with scikit-learn 1.8, everything matched except gradient boosting, which changed marginally (average precision 0.271 instead of 0.270) and does not affect the conclusions.
