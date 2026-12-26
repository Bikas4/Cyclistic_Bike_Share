# Cyclistic_Bike_Share
Cyclistic Bike Share

# Cyclistic Bike-Share Analysis (Kaggle) — Google Data Analytics Capstone

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white) ![Kaggle](https://img.shields.io/badge/Platform-Kaggle-20BEFF?logo=kaggle&logoColor=white) ![Pandas](https://img.shields.io/badge/Library-pandas-150458?logo=pandas&logoColor=white) ![Folium](https://img.shields.io/badge/Geospatial-Folium-77B829?logo=leaflet&logoColor=white)

An end-to-end exploratory and geospatial data analysis of \~1.32 GB of multi-month Divvy/Cyclistic bike-share trip data (2025–2026), built and executed on **Kaggle** using **Python** across all six phases of the **Ask → Prepare → Process → Analyze → Share → Act** framework.

**Author:** Vikash Kumar Sharma (`Bikas4`)\
**Kaggle Notebook:** [Cyclistic Bike-Share Capstone on Kaggle](https://www.kaggle.com/code/vicki4207/notebook8bd92aa7d3)
**Kaggle Dataset:** `https://www.kaggle.com/datasets/vicki4207/cyclistic-bike-share`\
**Stack:** `pandas` · `numpy` · `pathlib` · `matplotlib` · `seaborn` · `folium` · `pyarrow`

---

## Business Task

Analyze historical Cyclistic bike-share trip data to understand how **annual members** and **casual riders** use Cyclistic bikes differently, and deliver three data-backed marketing recommendations to convert casual riders into profitable annual members.

### Key Stakeholders

* **Lily Moreno** — Director of Marketing (project sponsor)
* **Cyclistic Marketing Analytics Team** — Internal analytics peers
* **Cyclistic Executive Team** — Final decision-makers

---

## Data Source & License

* **Dataset:** Monthly Divvy historical trip CSV files (2025–2026, \~1.32 GB combined) attached under `/kaggle/input/`.
* **Schema:** 13 columns including `ride_id`, `rideable_type`, `started_at`, `ended_at`, station names/IDs, `start_lat`, `start_lng`, `end_lat`, `end_lng`, and `member_casual`.
* **License & Attribution:** This dataset contains anonymized public Divvy bike-share historical trip data made available by Motivate International Inc. under the [Divvy Data License Agreement](https://divvybikes.com/data-license-agreement). Source: [Divvy System Data](https://divvybikes.com/system-data). Personally identifiable information (PII) is excluded.
* **Limitation:** Individual riders cannot be linked across trips, so repeat local casual riders cannot be separated from one-time tourists.

---

## Repository Structure

```text
cyclistic-bike-share-kaggle/
├── cyclistic-bike-share-capstone.ipynb  # Complete 6-phase Kaggle notebook
├── outputs/
│   ├── cyclistic_dashboard.png          # 2×2 executive summary dashboard
│   ├── cyclistic_station_map.html       # Interactive Folium station map & heatmap
│   ├── summary_overall.csv              # Member vs. casual aggregate metrics
│   ├── summary_by_day_of_week.csv       # Day-of-week rides and duration stats
│   └── top_10_casual_stations.csv       # Top 10 start stations for casual riders
└── README.md
```

*(Raw CSVs and `cyclistic_cleaned.parquet` are excluded from Git due to file size. Access them via the Kaggle Dataset link or the official Divvy System Data portal.)*

---

## Methodology Overview

1. **Ask:** Defined the business task, primary stakeholder questions, and core KPIs (ride volume, duration, bike type, temporal trends, and station hotspots).
2. **Prepare:** Audited the Divvy CSV schema, licensing, privacy constraints, and ROCCC credibility criteria.
3. **Process:** Loaded CSVs from `/kaggle/input/` using memory-optimized `category` and `float32` dtypes, parsed mixed-format timestamps, deduplicated `ride_id`s, filtered invalid durations (`< 1 min` or `> 1,440 min`), engineered time features (`month`, `hour`, `is_weekend`, ordered `day_of_week`), and cached the cleaned data to `/kaggle/working/outputs/cyclistic_cleaned.parquet`.
4. **Analyze:** Computed ride counts, share %, mean/median/max/95th-percentile durations, mode day of week, bike-type preference, weekday vs. weekend split, and top 10 casual start stations. Exported summary CSVs to `/kaggle/working/outputs/`.
5. **Share:** Built a colorblind-safe 2×2 executive dashboard (`matplotlib`/`seaborn`) and an interactive **Folium** geospatial map (`OpenStreetMap` tiles, no API key required) comparing the top 25 casual vs. member start stations alongside a casual density heatmap.
6. **Act:** Proposed three targeted conversion strategies supported by a 90-day A/B pilot rollout plan.

---

## Key Findings *(Replace placeholders with Cell 8 outputs)*

* **Ride Volume & Share:** Annual members accounted for `[X%]` (`[N_member]`) of rides, while casual riders accounted for `[Y%]` (`[N_casual]`).
* **Ride Duration:** Casual riders took longer trips (median `[C_med]` min, mean `[C_mean]` min) than annual members (median `[M_med]` min, mean `[M_mean]` min).
* **Weekly & Hourly Timing:** Member usage peaks on weekdays during commute hours, while casual usage surges on weekends (`[W%]` of casual trips) and afternoons.
* **Spatial Hotspots:** Casual trips concentrate around leisure and lakefront stations led by `[Station #1]`, `[Station #2]`, and `[Station #3]`.

---

## Visualizations

### Executive Dashboard

![Cyclistic Executive Dashboard](outputs/cyclistic_dashboard.png)

### Interactive Geospatial Station Map

Download or open `outputs/cyclistic_station_map.html` in any browser (or view it in the Kaggle Notebook **Output** tab) to toggle between:

* **Top 25 Casual Start Stations** (orange)
* **Top 25 Member Start Stations** (blue)
* **Casual Density Heatmap** (sampled up to 50,000 points for smooth rendering)

---

## Top 3 Recommendations

1. **Flexible Weekend / Seasonal Membership Bridge** — Offer a lower-cost weekend or summer pass with an automatic 30-day credit toward upgrading to an annual membership.
2. **Geo-Targeted Digital & Dock-Side Campaigns** — Place QR-code signage and run geo-fenced ads around the top 10 casual start stations during peak weekend afternoons.
3. **In-App Cost-Savings Nudges** — Show post-ride membership savings comparisons after long trips (`> 30 min`) or repeat monthly rides, paired with discounted e-bike minutes.

---

## How to Reproduce on Kaggle

1. Open the **Kaggle Notebook** link above and click **Copy & Edit**.
2. Ensure the Divvy/Cyclistic trip CSV dataset is attached under **Input** (`/kaggle/input/`).
3. Click **Save Version → Save & Run All (Commit)** to execute all cells cleanly from top to bottom.
4. Retrieve all generated deliverables (`cyclistic_cleaned.parquet`, summary CSVs, `cyclistic_dashboard.png`, and `cyclistic_station_map.html`) from the **Output** tab (`/kaggle/working/outputs/`).

---

## Contact

* **GitHub:** [github.com/Bikas4](https://github.com/Bikas4)
* **Kaggle:** `https://www.kaggle.com/vicki4207`

