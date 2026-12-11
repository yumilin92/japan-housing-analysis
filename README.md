# Japan Residential Property Market, 2005–2024

What drives residential property prices in Japan, and where is the market heading? Five notebooks work through 1.3 million government-recorded transactions: exploratory analysis and a price model, a search for transactions that sold well below the model's estimate, a three-year price forecast, an interactive prefecture map, and a look at how prices moved around COVID-19.

## Data

[Japanese Housing Prices 2005–2024](https://www.kaggle.com/datasets/brianmcgloughlin/japanese-housing-prices-2005-2024) on Kaggle, originally from the Ministry of Land, Infrastructure, Transport and Tourism (MLIT). 1,339,147 transactions, 32 columns, all 47 prefectures.

Cleaning drops prices below ¥1M (entry errors such as ¥100 sales) and the top 1% (above ¥74M), leaving 1,316,373 rows (98.3%).

## Notebooks

| Notebook | What it does |
|---|---|
| [01 EDA and price prediction](01_eda_and_price_prediction.ipynb) | Trends, regional spread, cleaning, linear regression vs random forest vs XGBoost |
| [02 Undervalued properties](02_undervalued_properties.ipynb) | Transactions priced at least 20% below the model's prediction |
| [03 Price forecast 2025–2027](03_price_forecast.ipynb) | Quarterly median price forecast with Prophet for Japan, Tokyo and the Tokyo metro area |
| [04 Regional price map](04_regional_price_map.ipynb) | Folium choropleth of prefecture medians ([map](visuals/japan_price_map.html)) |
| [05 COVID impact](05_covid_impact_analysis.ipynb) | Prices before, during and after the pandemic, by prefecture |

## Approach

- **Price model (01).** 19 features: floor area, plot area, building age, time to station, zoning ratios, region flags, a Tokyo-metro flag, year and quarter. Anything derived from the price, such as price per m², is excluded. Random 80/20 split. XGBoost was tuned with RandomizedSearchCV on a 200K-row sample to keep the search cheap.
- **Undervalued transactions (02).** The tuned model predicts every transaction; a sale is flagged when the actual price is at least 20% below the prediction.
- **Forecast (03).** Quarterly median price, last (incomplete) quarter dropped, Prophet with yearly seasonality, 12 quarters ahead.
- **COVID (05).** Period medians, a 2018–2019 vs 2020–2021 comparison by prefecture, and an index with 2019 = 100.

## Results

**Price model (20% hold-out, 263,275 rows)**

| Model | R² | RMSE | Train time |
|---|---|---|---|
| Linear regression | 0.445 | ¥16.32M | 0.2s |
| Random forest | 0.641 | ¥13.13M | 44.2s |
| XGBoost (default) | 0.654 | ¥12.89M | 1.5s |
| XGBoost (tuned) | 0.661 | ¥12.76M | 5.5s |

Tuning added little over the defaults. XGBoost is both the most accurate and much faster than the random forest.

Top features by importance: `IsTokyoArea` (27%), `TotalFloorArea` (13%), `PropertyAge` (12%), `Region_Kanto` (10%), `AverageTimeToStation` (5%). Location dominates.

![Feature importance](visuals/feature_importance.png)

**Market trend.** Median prices fell from 2005 to about 2012, in line with the long post-1991 correction, then levelled off. 2020 shows a short rise.

![Median price by year](visuals/price_trend.png)

**Regions.** Tokyo has the highest median (¥44.0M). Okinawa is second (¥37.0M), but on only 519 transactions, so its figures move a lot from year to year.

**Undervalued transactions.** 32.5% of sales are at least 20% below the model's prediction, and 23.9% at least 20% above. The undervalued share is highest in rural prefectures (Wakayama, Toyama, Fukui) and grows from about 23% in 2005 to about 38% in 2024. With an R² of 0.66, a ±20% band catches a lot of ordinary model error, so the flagged sales are candidates that need checking.

**Forecast (annual average of quarterly forecasts, ¥M)**

| Region | 2025 | 2026 | 2027 |
|---|---|---|---|
| Japan | 27.1 | 27.1 | 26.9 |
| Tokyo metro | 40.7 | 41.8 | 42.3 |
| Tokyo | 56.5 | 58.8 | 60.2 |

The national median is flat. Tokyo continues its trend and reaches 2.2 times the national median by 2027.

![Regional forecast](visuals/regional_forecast.png)

**COVID.** The national median was ¥27M in 2020–2021 against ¥25M for 2005–2019. Against a 2018–2019 baseline, the biggest rises were in smaller prefectures such as Kagawa (about +29%). By 2023 Tokyo was about 20% above its 2019 level, while Osaka was the only region in the comparison below its 2019 level in 2024.

## Limitations and next steps

- Location is only known at prefecture and region level. District-level location is the most likely way to raise R² above 0.66.
- The model is trained on raw price, so expensive properties dominate the error. A log target is worth testing.
- The train/test split is random across years. A time-based split would show how the model does on future sales.
- Notebook 02 scores the same rows the model was trained on, so most gaps are in-sample residuals. Out-of-fold predictions would be fairer. The largest gaps (about 98%) are all sales just above the ¥1M cleaning floor and need manual checks.
- The Prophet forecasts have no backtest yet. Holding out 2022–2024 against a seasonal naive forecast is the first check to add.
- Medians mix property types, so a change in what sells can move them without any change in like-for-like prices.
- The COVID notebook shows price patterns, not migration. Testing the remote-work explanation would need buyer-origin or migration data. The chart label "Post-COVID (2022–2023)" covers 2022–2024 in the code.

## How to run

Download the Kaggle CSV into `data/` (not committed because of its size). Run the notebooks in order: 01 writes `data/df_clean.csv` and the model in `models/`, which the later notebooks read. Notebook 04 downloads prefecture boundaries from the [dataofjapan/land](https://github.com/dataofjapan/land) repository.

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost joblib prophet folium requests jupyter
jupyter notebook
```

Python 3.12.

## Repository structure

```
01_eda_and_price_prediction.ipynb
02_undervalued_properties.ipynb
03_price_forecast.ipynb
04_regional_price_map.ipynb
05_covid_impact_analysis.ipynb
models/    xgb_housing_model.pkl (tuned XGBoost), features.pkl (feature list)
visuals/   charts and the interactive map (japan_price_map.html)
data/      raw and intermediate CSVs, not committed
```

## Author

Yulia Vovk · Tokyo · [Kaggle](https://kaggle.com/yuliavovk) · [GitHub](https://github.com/yumilin92)
