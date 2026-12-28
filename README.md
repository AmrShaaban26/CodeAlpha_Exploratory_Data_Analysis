# 🌍 Global Cities Air Quality & Climate EDA (2022–2026)

[![Python](https://img.shields.io/badge/Python-3.14-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![SciPy](https://img.shields.io/badge/SciPy-Hypothesis%20Testing-8CAAE6?logo=scipy&logoColor=white)](https://scipy.org/)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0%201.0-lightgrey.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

> **An end-to-end Exploratory Data Analysis (EDA) investigating daily particulate matter, trace gases, US/EU Air Quality Indices, and meteorological drivers across 31 global megacities (`48,383` observations from `2022-08-01` to `2026-11-25`).**

---

## 📌 Project Overview

Developed as part of the **CodeAlpha Data Analytics Internship**, this project explores how geography, seasonal cycles, human activity calendars, and weather patterns shape urban air quality across **8 macro-regions** and **26 countries**.

### Core Analytical Pillars
1. **Data Structure & Sanity Auditing:** Schema profiling, summary statistics, missing/duplicate verification, and staggered start-date auditing.
2. **Spatial & Regional Rankings:** Benchmarking the most and least polluted megacities and evaluating regional EPA health-risk distributions.
3. **Temporal & Behavioral Cycles:** Uncovering regional winter haze U-curves and separating **Fri–Sat** vs. **Sat–Sun** weekend traffic troughs.
4. **Meteorological Drivers & Washout Thresholds:** Quantifying temperature-driven ozone formation, wind dispersion, and non-linear rain scavenging.
5. **Intraday Volatility & Index Mechanics:** Contrasting acute hourly pollution spikes against chronic smog and mapping US vs. European AQI scale divergence.
6. **Statistical Hypothesis Testing & Anomaly Detection:** Validating domain assumptions with Welch's t-tests, Pearson significance tests, and IQR outlier detection.

---

## 🔍 Key Findings & Data Insights

### 1. Spatial Pollution Divide
* **Most Polluted Megacities:** **Riyadh** leads all 31 cities with an average daily US AQI of **`264.81`** (*Very Unhealthy*), driven heavily by arid desert dust (`pm10_mean`), followed by **Delhi** (`~177`), **Beijing** (`~158`), and **Jakarta** (`~154`).
* **Cleanest Megacities:** European cities dominate the top tier—**London** (`~44`), **Madrid** (`~46`), **Berlin** (`~47`), and **Paris** (`~49`) are the only cities whose multi-year daily average stays within the EPA **Good (`≤50`)** threshold.
* **Regional Health Burden:** Nearly **70% of observed days in South Asia** fall into *Unhealthy for Sensitive Groups* or worse, whereas **Europe** and **Oceania** record virtually **0%** unhealthy days.

### 2. Seasonal Haze Cycles & Calendar-Aligned "Weekend Effects"
* **Monsoon vs. Winter Inversion U-Curves:** South Asian PM₂.₅ plunges from **`~93 µg/m³` in January** down to **`~30 µg/m³` in July–August** during summer monsoon washouts before surging past **`80 µg/m³`** in November–December.
* **Unmasking Dual Weekend Calendars:** Averaging all 31 cities together masks commuter NO₂ drops because different regions observe different weekends. Separating them reveals distinct calendar-aligned troughs:
  * **Fri–Sat Weekend Cities (`Cairo`, `Riyadh`, `Dubai`):** NO₂ peaks on Monday–Tuesday (`~41–41.5 µg/m³`) and drops to its lowest point on **Friday–Saturday (`~38.6 µg/m³`)**.
  * **Sat–Sun Weekend Cities (`London`, `Paris`, `New York`, `Tokyo`, `Berlin`):** NO₂ drops by **`~9.5%`** from mid-week peaks to its **Sunday low (`25.5 µg/m³`)**.

### 3. Weather Drivers & The Rain Washout Effect
* **Heat Fuels Ground-Level Ozone (`r = +0.4917`):** Daily maximum temperature (`temperature_2m_max`) is the strongest positive driver of `ozone_mean` due to sunlight-triggered photochemical reactions.
* **Wind Clears Combustion Gases, Not Desert Dust:** High `wind_speed_10m_max` disperses CO (`r = -0.32`), PM₂.₅ (`r = -0.30`), and NO₂ (`r = -0.27`), but leaves PM₁₀ nearly unaffected (`r = -0.08`) because strong winds resuspend coarse dust in arid cities.
* **Non-Linear Rain Scavenging:** While linear Pearson correlation flattens zero-inflated rainfall (`r = -0.08`), comparing **Rainy Days (`>1 mm`)** against **Dry Days (`≤1 mm`)** reveals dramatic scavenging:

| Metric | Dry Day (`≤1 mm`) | Rainy Day (`>1 mm`) | % Reduction |
| :--- | :---: | :---: | :---: |
| **Mean PM₁₀ (µg/m³)** | `57.21` | `34.86` | **`-39.1%`** |
| **Mean PM₂.₅ (µg/m³)** | `31.27` | `25.05` | **`-19.9%`** |
| **Mean US AQI** | `95.94` | `81.67` | **`-14.9%`** |

### 4. Intraday Spikes & US vs. EU AQI Divergence
* **Acute Rush-Hour Volatility:** **Mexico City (`1.38`)**, **São Paulo (`1.33`)**, and **Bangkok (`1.29`)** exhibit the highest peak-to-mean AQI ratios (`us_aqi_max / us_aqi_mean`), where basin topography and afternoon traffic spike *Moderate* daily averages into *Unhealthy* hourly peaks.
* **Index Scale Divergence (`>250` US AQI):** US and European AQI scales track linearly below `200` US AQI, but diverge sharply during extreme dust storms—where US AQI surges to **`600–1,000`** while European AQI plateaus between **`150–330`**.

---

## 📊 Statistical Hypothesis Testing Summary

All three core domain hypotheses were validated at `α = 0.05` using `scipy.stats`:

| Hypothesis Tested | Statistical Test | Test Statistic | p-Value | Conclusion |
| :--- | :--- | :---: | :---: | :--- |
| **Rain Washout on PM₁₀** (`≤1 mm` vs. `>1 mm`) | Welch's Two-Sample t-Test | `t = 33.42` | `5.60 × 10⁻²⁴²` | **Reject H₀** (Highly Significant) |
| **Weekend NO₂ Drop** (Mon–Fri vs. Sat–Sun) | Welch's Two-Sample t-Test | `t = 3.90` | `9.73 × 10⁻⁵` | **Reject H₀** (Highly Significant) |
| **Max Temp vs. Ground-Level Ozone** | Pearson Correlation Test | `r = 0.4917` | `< 10⁻³⁰⁰` | **Reject H₀** (Highly Significant) |

---

## ⚠️ Data Audit & Caveats for Downstream ML

1. **Staggered Start Dates & Truncated Years:** While the dataset spans `2022-08-01` to `2026-11-25`, **25 of 31 cities start 4 days later on `2022-08-05`** (`1,574` vs. `1,578` days). Filter strictly to full years (`2023–2025`) for annual comparisons.
2. **Severe Target Class Imbalance:** `Moderate` (**53.30%**) and `Good` (**17.67%**) dominate `aqi_category`, while `Very Unhealthy` (**1.69%**) and `Hazardous` (**0.91%**) are rare. Use stratified splits, class weights, and **Macro-F1 / PR-AUC** for classification tasks.
3. **Extreme Positive Skewness:** Peak dust and rainfall features (`pm10_max`: `9.54`, `pm10_mean`: `8.80`, `us_aqi_max`: `6.29`, `precipitation_sum`: `5.46`) are heavily right-skewed—apply `np.log1p` transforms or tree-based models (LightGBM / Random Forest).

---

## 🗂️ Repository Structure

```text
CodeAlpha_Exploratory_Data_Analysis/
├── Data/
│   ├── global_cities_aqi_climate_2022_2026.csv   # 48,383 daily city-climate records
│   └── README.md                                 # Original dataset schema & documentation
├── eda_analysis.ipynb                            # Complete EDA notebook with visuals & tests
├── requirements.txt                              # Reproducible Python environment dependencies
├── .gitignore                                    # Excludes local venv & Jupyter checkpoints
└── README.md                                     # Project portfolio summary (this file)
```

---

## 🚀 Getting Started

1. **Clone the repository:**
   ```bash
   git clone https://github.com/YOUR_USERNAME/CodeAlpha_Exploratory_Data_Analysis.git
   cd CodeAlpha_Exploratory_Data_Analysis
   ```

2. **Create and activate a virtual environment:**
   ```bash
   # Windows (CMD)
   python -m venv venv
   venv\Scripts\activate.bat

   # macOS / Linux
   python3 -m venv venv
   source venv/bin/activate
   ```

3. **Install dependencies and launch Jupyter:**
   ```bash
   pip install -r requirements.txt
   jupyter notebook eda_analysis.ipynb
   ```

---

## 🙏 Acknowledgments

* **Dataset Source:** Open-Meteo Historical Weather (ERA5) & Air Quality (CAMS/Copernicus) APIs ([CC0 1.0 Public Domain](https://creativecommons.org/publicdomain/zero/1.0/)).
* **Program:** CodeAlpha Data Analytics Internship.
