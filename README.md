# Web ForeCast

Internet traffic, told like the weather. Web ForeCast predicts how busy each part of Milan will be in the next hour and shows it on an interactive map with a spoken "network forecast".

**Live demo:** `https://zarintasnimripti-code.github.io/web-forecast/start.html`

![Map screenshot](images/map.png)

## What it does
- Forecasts hourly internet activity for 10,000 grid squares of Milan
- Labels each square low, normal or high and suggests an action
- Shows the results on a map with a presenter, weather icons and voice

## Pipeline
Load → clean and aggregate → explore → baselines → LightGBM → LSTM → labels → recommendations → export → web map

## Data split
One week (4 to 10 November 2013), split by time and never shuffled: train Monday to Thursday, validate Friday, test Saturday and Sunday. Monday only supplies past values for LightGBM and the LSTM.

## Results (next-hour forecast, NRMSE, lower is better)
| Model | Friday | Weekend |
|---|---|---|
| Last hour (baseline) | 0.382 | 0.342 |
| LightGBM, log target | 0.351 | 0.439 |
| **LightGBM, predicting the change** | **0.247** | **0.349** |
| LSTM | 0.256 | 0.382 |

The chosen model is clearly better than the baseline on Friday and roughly equal on the weekend.

- Load label accuracy on the weekend: 94.0% (baseline 93.4%)
- Recall of "high" load: 93.8%
- Accuracy in the hours where the label changed (6.6% of hours): 42.6%

## Limitations
- One week of data, and the model never trained on a weekend.
- The data counts connection activity, not megabytes or speed. "Busy" does not prove the internet is slow.
- The data is from 2013 Milan and does not describe today's networks.
- **Dates in the app are for demonstration.** Each date replays the same weekday from the 2013 week. Only weekends show model forecasts. Nothing is live.
- Recommendations assume capacity, because real tower capacity is not available.

## Run it locally
1. Clone this repository.
2. Open the folder in VS Code and install the Live Server extension.
3. Right-click `start.html` and choose **Open with Live Server**.

An internet connection is needed for the basemap.

## Repository layout
    start.html, index.html   web app
    data/                    grid.geojson, traffic.json
    notebooks/               Kaggle notebooks 01 to 09
    images/                  screenshots and plots

## Data and references
1. G. Barlacchi, M. De Nadai, R. Larcher, A. Casella, C. Chitic, G. Torrisi, F. Antonelli, A. Vespignani, A. Pentland and B. Lepri, "A multi-source dataset of urban life in the city of Milan and the Province of Trentino," *Scientific Data* 2, 150055 (2015). https://doi.org/10.1038/sdata.2015.55 (CC BY 4.0)
2. C. Zhang and P. Patras, "Long-Term Mobile Traffic Forecasting Using Deep Spatio-Temporal Neural Networks," *ACM MobiHoc 2018*, pp. 231-240. https://arxiv.org/abs/1712.08083. Used as background and for the NRMSE metric. Their scores use 10-minute data and are not directly comparable with these.
3. Telecom Italia Big Data Challenge data, released under the Open Database License (ODbL). Grid: https://doi.org/10.7910/dvn/QJWLFU
4. One-week copy used: https://www.kaggle.com/datasets/ocanaydin/italian-telecom-data-2013-1week
5. Reference code explored: https://github.com/Elliebababa/MobileTrafficPrediction

The files in `data/` are derived from the Telecom Italia data and are shared under the ODbL.

## Credits
Map: MapLibre GL JS, OpenFreeMap, © OpenMapTiles, data © OpenStreetMap contributors, Natural Earth. 

## Author
Zarin Tasnim, Military Institute of Science and Technology, zarintasnimripti@gmail.com