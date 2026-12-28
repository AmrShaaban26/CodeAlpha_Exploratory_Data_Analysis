# Global Cities Air Quality & Climate (2022–2026)

### *Daily Particulate Matter, Trace Gases, US/EU AQI & Meteorological Observations Across 31 Global Megacities*

---

## Overview

This dataset provides **4+ years of aligned daily air quality and weather observations** from **2022-08-01 to 2026-11-25** across **31 major global cities** spanning **Southeast Asia, East Asia, South Asia, Middle East & Africa, Europe, North America, South America, and Oceania**.

All measurements are sourced from **Open-Meteo's keyless public APIs**:
- **Open-Meteo Historical Weather API** (`archive-api.open-meteo.com/v1/archive`) — daily ERA5-based meteorological reanalysis (`temperature_2m_mean`, `temperature_2m_max`, `temperature_2m_min`, `precipitation_sum`, `wind_speed_10m_max`, `relative_humidity_2m_mean`).
- **Open-Meteo Air Quality API** (`air-quality-api.open-meteo.com/v1/air-quality`) — hourly CAMS/Copernicus air quality concentrations (`pm2_5`, `pm10`, `nitrogen_dioxide`, `ozone`, `carbon_monoxide`, `sulphur_dioxide`, `us_aqi`, `european_aqi`), aggregated to daily means and daily maxima.

---

## Cities Covered (31 Cities, 25 Countries, 8 Regions)

- **Southeast Asia:** Jakarta, Surabaya, Singapore, Bangkok, Manila, Kuala Lumpur
- **East Asia:** Tokyo, Seoul, Beijing, Shanghai
- **South Asia:** Delhi, Mumbai, Dhaka
- **Middle East & Africa:** Cairo, Dubai, Riyadh, Nairobi, Lagos, Johannesburg
- **Europe:** London, Paris, Berlin, Madrid, Rome
- **North America:** New York, Los Angeles, Chicago, Toronto, Mexico City
- **South America:** Sao Paulo
- **Oceania:** Sydney

---

## Schema Dictionary (`global_cities_aqi_climate_2022_2026.csv`)

| Column | Type | Unit / Format | Description |
| :--- | :--- | :--- | :--- |
| `city` | `string` | Name | City name (31 global cities). |
| `country` | `string` | Name | Country name. |
| `region` | `string` | Name | Macro-geographical region. |
| `latitude` | `numeric` | Decimal degrees | City latitude (WGS84). |
| `longitude` | `numeric` | Decimal degrees | City longitude (WGS84). |
| `date` | `datetime` | `YYYY-MM-DD` | UTC observation date (`2022-08-01` to `2026-11-25`). |
| `year` | `numeric` | Integer | Calendar year (2022–2026). |
| `month` | `numeric` | Integer (1–12) | Calendar month. |
| `day_of_week` | `string` | Weekday name | Day of the week (`Monday`–`Sunday`). |
| `temperature_2m_mean` | `numeric` | °C | Daily mean air temperature at 2m above ground. |
| `temperature_2m_max` | `numeric` | °C | Daily maximum air temperature at 2m above ground. |
| `temperature_2m_min` | `numeric` | °C | Daily minimum air temperature at 2m above ground. |
| `precipitation_sum` | `numeric` | mm | Total daily precipitation (rain + snow). |
| `wind_speed_10m_max` | `numeric` | km/h | Daily maximum wind speed at 10m above ground. |
| `relative_humidity_2m_mean` | `numeric` | % | Daily mean relative humidity at 2m above ground. |
| `pm2_5_mean` | `numeric` | µg/m³ | Daily mean fine particulate matter (PM2.5). |
| `pm2_5_max` | `numeric` | µg/m³ | Daily peak hourly PM2.5 concentration. |
| `pm10_mean` | `numeric` | µg/m³ | Daily mean coarse particulate matter (PM10). |
| `pm10_max` | `numeric` | µg/m³ | Daily peak hourly PM10 concentration. |
| `nitrogen_dioxide_mean` | `numeric` | µg/m³ | Daily mean nitrogen dioxide (NO2). |
| `ozone_mean` | `numeric` | µg/m³ | Daily mean ground-level ozone (O3). |
| `carbon_monoxide_mean` | `numeric` | µg/m³ | Daily mean carbon monoxide (CO). |
| `sulphur_dioxide_mean` | `numeric` | µg/m³ | Daily mean sulphur dioxide (SO2). |
| `us_aqi_mean` | `numeric` | Index (0–500+) | Daily mean US EPA Air Quality Index. |
| `us_aqi_max` | `numeric` | Index (0–500+) | Daily peak hourly US EPA Air Quality Index. |
| `european_aqi_mean` | `numeric` | Index (0–100+) | Daily mean European Air Quality Index. |
| `european_aqi_max` | `numeric` | Index (0–100+) | Daily peak hourly European Air Quality Index. |
| `aqi_category` | `string` | EPA Category | Derived US EPA category from `us_aqi_mean`: `Good` (<=50), `Moderate` (51–100), `Unhealthy for Sensitive Groups` (101–150), `Unhealthy` (151–200), `Very Unhealthy` (201–300), `Hazardous` (>300). |

---

## Research & ML Use Cases

1. **Multivariate Air Quality Forecasting:** Predict next-day `us_aqi_mean` or `pm2_5_mean` using lagged pollutants and meteorological covariates (`wind_speed_10m_max`, `precipitation_sum`, `temperature_2m_mean`).
2. **Cross-City Climate & Pollution Clustering:** Compare seasonal haze cycles across South/Southeast Asia, Europe, and North America.
3. **Health Risk Classification:** Classify `aqi_category` episodes from weather patterns and temporal features.

---

## License

Released under **CC0 1.0 Universal (Public Domain Dedication)**. Upstream meteorological and air quality data provided by **Open-Meteo** (ERA5 & CAMS).
