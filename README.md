# CPCB Air-Quality Forecast & Health-Risk Alert System

An end-to-end environmental analytics pipeline built on **Central Pollution Control Board (CPCB)** data using **Python (Meta Prophet)** and a **4-page interactive Power BI dashboard**. The project shifts air-quality monitoring from reactive daily reporting to **7-day predictive health-risk advisories** mapped to official CPCB 6-tier AQI breakpoints and benchmarked against a 7-day Naive Persistence baseline.

**Tech Stack:** Python 3.10 · Pandas · NumPy · Meta Prophet · Scikit-learn · Power BI Desktop · DAX · Jupyter Notebook

---

## Problem Statement

Municipal bodies and schools typically react to severe air pollution episodes only after monitoring stations breach hazardous thresholds. In India, pollution spikes affect not only northern metros like Delhi, but also localized coastal and port corridors such as Visakhapatnam. This project builds an automated analytics workflow to:

1. Identify current localized pollution hotspots across Andhra Pradesh monitoring stations.
2. Compare multi-pollutant exposure profiles side by side on a unified sub-index scale.
3. Forecast city-level AQI 7 days ahead with uncertainty bounds, honestly validate predictions against a naive baseline, and trigger dynamic color-coded health and school advisories.

---

## Data Sources

| Dataset | Scope & Rows | Timeframe | Role |
| :--- | :--- | :--- | :--- |
| **`DATASET1.csv`** (CPCB real-time feed via data.gov.in) | 144 raw rows (137 clean after dropping 7 nulls); **21 stations** across **17 Andhra Pradesh cities** (**20 stations** report PM2.5) | Single snapshot pulled **Dec 19, 2026 at 7:00 PM IST** | Live hotspot map, Top 10 PM2.5 ranking, 7-pollutant heatmap matrix, and station advisories (Pages 1–2) |
| **`AQI_2020_to_2025_October.csv`** (CPCB historical daily AQI) | 378,328 rows; 0 missing values; **304 Indian cities** | **Jan 1, 2020 – Oct 31, 2025** | National seasonal baseline and 7-day Prophet vs. Naive forecasting across 7 focus cities (Page 3) |

**Key Data Notes:**
* Values in `DATASET1.csv` (`pollutant_avg`) represent **CPCB AQI Sub-Indices (0–500 scale)** rather than raw µg/m³ or mg/m³ concentrations, explaining why `CO` reads up to `106` in Visakhapatnam and placing all 7 pollutants (`CO`, `NH3`, `NO2`, `OZONE`, `PM10`, `PM2.5`, `SO2`) on one comparable scale.
* Because `DATASET1.csv` is a single timestamp pull, Pages 1–2 label readings as **Latest Sub-Index (Dec 19, 2026)** rather than multi-day averages.
* `popular_cities_weather.csv` was evaluated and excluded due to missing meteorological fields (e.g., 100% null wind speed) and no target pollutant columns.

---

## Methodology & Architecture

```text
Raw CPCB CSVs ──► Python / Jupyter ETL & Validation ──► Processed CSVs (output/) ──► 4-Page Power BI Dashboard (DAX) ──► Executive Policy Brief
```

1. **ETL & Rule Engine (`scripts/AQI_Pipeline.ipynb`):** Standardized timestamps, dropped 7 incomplete live readings, mapped Indian Meteorological Department (IMD) seasons, aggregated station hotspots, and assigned unified **CPCB 6-tier AQI health-risk rules**.
2. **Forecasting & Baseline Validation:** Trained **Meta Prophet** (`weekly_seasonality=True`, `yearly_seasonality=True`, `daily_seasonality=False`) across 7 focus cities (`Delhi`, `Mumbai`, `Bengaluru`, `Chennai`, `Kolkata`, `Visakhapatnam`, `Vijayawada`). Evaluated accuracy on a **7-day holdout window** using MAE and RMSE against a **7-day Naive Persistence baseline** (carrying the last observed day forward across all 7 forecast days), then generated a 7-day forecast for **Nov 1–7, 2025**.
3. **Power BI & DAX Layer (`dashboard/CPCB_AQI_Dashboard.pbix`):** Built a 4-page report with custom DAX measures (`Worst City`, `Stations Above 100`, `Peak 7-Day Forecast AQI`, `Active Alert Banner`, `Alert Color`) and dynamic contrast rules (black text on green/yellow banners; white text on orange/red/maroon banners).

### Unified CPCB 6-Tier AQI Breakpoints

| AQI / Sub-Index | Category | Color | Automated Advisory Trigger |
| :---: | :--- | :---: | :--- |
| **0–50** | Good | `#00B050` | Normal operations; minimal health impact. |
| **51–100** | Satisfactory | `#92D050` | Normal operations; minor discomfort to sensitive people. |
| **101–200** | Moderate | `#FFFF00` | Sensitive groups should limit prolonged outdoor exertion. |
| **201–300** | Poor | `#FF7E00` | Public Health Advisory: Wear masks; reduce outdoor sports. |
| **301–400** | Very Poor | `#FF0000` | **SCHOOL ADVISORY:** Suspend outdoor PE & assemblies; consider hybrid classes. |
| **401–500+** | Severe | `#7E0023` | **EMERGENCY ALERT:** School closures, construction ban & WFH advisory. |

---

## Key Findings

### 1. Localized Port-Corridor Hotspots (AP Live Snapshot — Dec 19, 2026)
Across 20 monitoring stations reporting PM2.5 (mean sub-index: **75.85**), **3 stations exceeded the Satisfactory limit of 100**:
* **Kailasapuram, Visakhapatnam (Port Authority):** `143` (Moderate)
* **Malkapuram, Visakhapatnam (Port Authority):** `135` (Moderate)
* **Anand Kala Kshetram, Rajamahendravaram (APPCB):** `107` (Moderate)

Both top readings sit inside Visakhapatnam's port and industrial corridor (city PM2.5 sub-index average: `139.00`; CO sub-index: `106.00`), pointing to port logistics and heavy diesel freight as priority targets for NCAP dust-control enforcement.

### 2. National Seasonal AQI Cycle (2020–2025, 304 Cities)
* **Winter (Dec–Feb):** `149.2` avg AQI
* **Post-Monsoon (Oct–Nov):** `135.0` avg AQI
* **Summer (Mar–May):** `109.9` avg AQI
* **Monsoon (Jun–Sep):** `69.1` avg AQI

### 3. Forecast Validation: Prophet vs. 7-Day Naive Baseline (Nov 1–7, 2025 Window)

Prophet outperformed the 7-day Naive persistence baseline in **3 of 7 cities**, with an average Prophet MAE of **38.36** (RMSE **43.26**) versus **24.12** average Naive MAE:

| City | Prophet MAE | Prophet RMSE | Naive Baseline MAE | Beats Naive? |
| :--- | :---: | :---: | :---: | :---: |
| **Vijayawada** | **11.38** | 13.67 | 24.29 | **Yes** |
| **Kolkata** | **45.72** | 53.61 | 49.43 | **Yes** |
| **Delhi** | **35.80** | 51.47 | 36.43 | **Yes** |
| Bengaluru | 16.03 | 16.33 | **4.14** | No |
| Chennai | 22.84 | 27.25 | **18.43** | No |
| Visakhapatnam | 67.43 | 70.92 | **18.14** | No |
| Mumbai | 69.33 | 69.60 | **18.00** | No |

* **Operational Alert Examples:** For Nov 1–7, 2025, **Delhi** forecasts `~335–365` predicted AQI (upper bound rising above `400`), automatically triggering a **red School Advisory** banner, while **Visakhapatnam** forecasts `~114–121`, triggering a **yellow Moderate** banner.
* **Key Insight:** The highest-pollution coastal hub in Andhra Pradesh (Visakhapatnam) is also one of the hardest cities to forecast purely from historical AQI (`MAE 67.43` vs. Naive `18.14`), highlighting the value of combining weather regressors with historical data.

---

## Limitations & Phase 2 Roadmap

* **Single Live Snapshot:** Pages 1–2 reflect one CPCB pull (`Dec 19, 2026, 7:00 PM IST`), not a continuous streaming feed.
* **Historical Forecast Window:** The historical dataset ends `Oct 31, 2025`, so the 7-day forecast illustrates `Nov 1–7, 2025`.
* **Geographic Scope Split:** Pages 1–2 focus on Andhra Pradesh stations, while Page 3 models 7 major Indian cities (`Visakhapatnam` and `Vijayawada` plus 5 national metros).
* **No Meteorological Regressors:** Sudden coastal wind shifts and port spikes likely explain why Naive persistence beat Prophet in Mumbai, Visakhapatnam, and Chennai; integrating real-time IMD weather features (wind speed, humidity, precipitation) and a hybrid model-selection rule is planned for Phase 2.

---

## Dashboard Views

### Page 1 — Hotspots (AP Monitoring Stations)
*KPI cards (20 PM2.5 stations, Visakhapatnam peak 143, 3 stations > 100), CPCB category-colored bubble map, and Top 10 PM2.5 station bar chart with a dashed red Satisfactory Limit (100) reference line.*

![Page 1 - Hotspots](images/page1_hotspots.png)

### Page 2 — Pollutants Heatmap & Advisories
*City × Pollutant sub-index heatmap matrix replacing cluttered grouped bars, dropdown slicers, and station-level CPCB 6-tier advisories.*

![Page 2 - Pollutants](images/page2_pollutants.png)

### Page 3 — 7-Day Forecast & Health-Risk Alerts
*Dynamic color-coded DAX alert banner, 7-day Prophet forecast with upper/lower confidence bounds, 5-column Prophet vs. Naive validation table, and 3/7 win-rate takeaway.*

**Delhi (Very Poor >300 — Red School Advisory, White Text):**
![Page 3 - Forecast Delhi](images/page3_forecast_delhi.png)

**Visakhapatnam (Moderate 101–200 — Yellow Advisory, Black Text):**
![Page 3 - Forecast Visakhapatnam](images/page3_forecast_vizag.png)

### Page 4 — Executive Insights & Methodology
*Policy recommendations targeted at APPCB and District Education Officers alongside transparent data and methodology documentation.*

![Page 4 - Executive Insights](images/page4_insights.png)

---

## Repository Structure

```text
cpcb-aqi-forecast-alerts/
├── data/
│   ├── DATASET1.csv                     # CPCB live snapshot (Dec 19, 2026)
│   └── AQI_2020_to_2025_October.csv     # Historical daily AQI (included if <100 MB)
├── scripts/
│   └── AQI_Pipeline.ipynb               # 3-cell ETL, hotspots & Prophet/Naive notebook
├── output/
│   ├── cleaned_live_aqi.csv             # 137 clean rows + 6-tier alerts
│   ├── top_hotspots.csv                 # 20 PM2.5 stations ranked
│   ├── city_season_pollutants.csv       # City × season pivot table
│   ├── aqi_7day_forecast.csv            # 49 rows (7 cities × 7 days)
│   └── forecast_accuracy.csv            # Prophet MAE/RMSE vs. Naive_MAE
├── dashboard/
│   └── CPCB_AQI_Dashboard.pbix          # 4-page interactive Power BI report
├── images/                              # Dashboard PNG screenshots
├── docs/
│   └── Policy_Brief.pdf                 # Executive Policy Brief for APPCB
├── requirements.txt
├── .gitignore
└── README.md
```

---

## How to Reproduce Locally

1. Clone this repository and enter the directory:
   ```bash
   git clone [https://github.com/Sreenithe/cpcb-aqi-forecast-alerts.git](https://github.com/Sreenithe/cpcb-aqi-forecast-alerts.git)
   cd cpcb-aqi-forecast-alerts
   ```
2. Create a Python 3.10 Conda environment and install dependencies with `pip`:
   ```bash
   conda create -n aqi_env python=3.10 -y
   conda activate aqi_env
   pip install -r requirements.txt
   ```
3. Launch Jupyter Notebook inside `aqi_env` and run `scripts/AQI_Pipeline.ipynb` cells 1–3 sequentially (adjust relative paths to `../data/` and `../output/` if launching directly inside `scripts/`).
   *(Note: `Importing plotly failed. Interactive plots will not work.` is a harmless warning because charts are built in Power BI.)*
4. Open `dashboard/CPCB_AQI_Dashboard.pbix` in **Power BI Desktop** (Windows), update the CSV folder paths in **Transform data → Data source settings** to match your local machine, and click **Home → Refresh**.

---

## Deliverables & Policy Brief

Because Power BI Service restricts public web publishing to work/school accounts, the interactive report is distributed as **`dashboard/CPCB_AQI_Dashboard.pbix`** alongside full high-resolution screenshots above and **`docs/Policy_Brief.pdf`** (a concise brief summarizing hotspot compliance gaps, seasonal exposure cycles, model limitations, and 48-hour advance School Advisory protocols for APPCB and district education authorities).

## Author

**Sreenithe Venkatraman** · Final-Year B.E. Computer Science & Engineering, Anjalai Ammal-Mahalingam Engineering College (Class of 2027)  
GitHub: [@Sreenithe](https://github.com/Sreenithe)
