# Türkiye Elektrik Tüketim Tahmini

> **LBLM358 — Makine Öğrenmesi Dersi Projesi**

Hava durumu verileri ve geçmiş tüketim bilgilerini kullanarak Türkiye'nin **günlük toplam elektrik tüketimini** tahmin eden bir makine öğrenmesi projesidir. 2024–2025 yıllarına ait 81 il verisiyle iki model eğitilmiş; eğitilen modeller 20 Şubat 2026 tarihi için gerçek tüketim değeriyle karşılaştırılmıştır.

---

## Sonuçlar

| Model | RMSE (MWh) | R² | 20 Şub 2026 Tahmin Hatası |
|---|---|---|---|
| Doğrusal Regresyon | 22.537 | 0.9399 | %4,29 |
| Random Forest (Grid Search) | 24.660 | 0.9280 | **%1,82** ✓ |

---

## Proje Akışı

Notebook'lar **sırayla (00 → 07)** çalıştırılmalıdır:

```
notebooks/
├── 00_weather_data.ipynb           → 2024-2025 hava verisi çekimi (Meteostat API, 81 il)
├── 01_weather_data_2026.ipynb      → 2026 hava verisi + Türkiye geneli ağırlıklı ortalama
├── 02_preprocessing.ipynb          → Veri birleştirme ve özellik mühendisliği
├── 03_model_linear.ipynb           → Doğrusal Regresyon eğitimi ve değerlendirmesi
├── 04_model_random_forest.ipynb    → Random Forest eğitimi (V1, V2)
├── 05_grid_search.ipynb            → Hiperparametre optimizasyonu (GridSearchCV)
├── 06_forecast_linear.ipynb        → Doğrusal model ile 2026 günlük tahmin
└── 07_forecast_random_forest.ipynb → Random Forest ile 2026 günlük tahmin
```

---

## Klasör Yapısı

```
enerji/
├── notebooks/          # Jupyter notebook'lar (00–07 sırasıyla çalıştırın)
├── data/
│   ├── raw/            # Ham kaynak veriler
│   │   ├── electricity_consumption_2024_2025.csv   → EPIAS gerçek zamanlı tüketim
│   │   ├── province_share_YYYY_MM.csv (24 dosya)   → İl bazlı aylık tüketim oranları
│   │   ├── weather_by_province_2024_2025.csv        → 81 il günlük hava verisi
│   │   ├── public_holidays_2024_2025.csv            → Resmi tatil ve hafta sonu takvimi
│   │   └── electricity_consumption_20260220.xlsx   → 20.02.2026 gerçek tüketim (doğrulama)
│   └── processed/      # İşlenmiş ve model girdisi veri setleri
│       ├── merged_dataset.csv          → Ham verilerin birleştirilmiş hali (il × tarih)
│       ├── training_dataset.csv        → Feature engineering sonrası model eğitim seti
│       ├── weather_by_province_2026.csv          → 2026 il bazlı hava verisi
│       ├── weather_turkey_weighted_2026.csv      → 2026 Türkiye geneli ağırlıklı hava
│       ├── province_daily_consumption.csv        → İl bazlı günlük tüketim toplamları
│       └── daily_consumption_totals.csv          → Türkiye geneli günlük toplamlar
├── models/             # Eğitilmiş model dosyaları (.pkl)
│   ├── best_random_forest_model.pkl   → Grid Search ile optimize RF (üretim modeli)
│   ├── random_forest_model_v1.pkl     → RF ilk sürüm
│   ├── random_forest_model_v2.pkl     → RF ikinci sürüm
│   └── linear_regression_model.pkl   → Doğrusal Regresyon modeli
├── requirements.txt
└── README.md
```

---

## Kullanılan Özellikler (Feature Engineering)

- **Hava:** Sıcaklık (min/max/ort), nem, yağış, kar, rüzgar, basınç, bulutluluk
- **Enerji değişkenleri:** HDD (Isıtma Gün Derecesi), CDD (Soğutma Gün Derecesi)
- **Zaman:** Yıl, ay, gün, haftanın günü, hafta sonu bayrağı
- **Gecikmeli değerler:** lag\_1, lag\_7, lag\_30
- **Hareketli ortalamalar:** rolling\_7, rolling\_30
- **Tatil bayrağı:** isHoliday

---

## Veri Kaynakları

- **EPIAS Şeffaflık Platformu** — Gerçek zamanlı tüketim verileri (2024–2025)  
  https://seffaflik.epias.com.tr/transparency/tuketim/gerceklesen-tuketim/gercek-zamanli-tuketim.xhtml

- **Meteostat** — 81 il için günlük hava durumu istatistikleri  
  https://meteostat.net | Python: `pip install meteostat`

---

## Kurulum

```bash
pip install -r requirements.txt
```

Notebook'ları sırayla Jupyter Lab / Jupyter Notebook ile çalıştırın (00 → 07).

---
---

# Turkey Electricity Consumption Forecasting

> **LBLM358 — Machine Learning Course Project**

A machine learning project that predicts Turkey's **daily total electricity consumption** using weather data and historical consumption records. Two models were trained on 81-province data from 2024–2025 and validated against the actual consumption on February 20, 2026.

---

## Results

| Model | RMSE (MWh) | R² | Feb 20, 2026 Forecast Error |
|---|---|---|---|
| Linear Regression | 22,537 | 0.9399 | 4.29% |
| Random Forest (Grid Search) | 24,660 | 0.9280 | **1.82%** ✓ |

---

## Workflow

Notebooks must be run **in order (00 → 07)**:

```
notebooks/
├── 00_weather_data.ipynb           → Fetch 2024-2025 weather data (Meteostat API, 81 provinces)
├── 01_weather_data_2026.ipynb      → Fetch 2026 weather + compute Turkey-wide weighted averages
├── 02_preprocessing.ipynb          → Merge datasets & feature engineering
├── 03_model_linear.ipynb           → Train & evaluate Linear Regression
├── 04_model_random_forest.ipynb    → Train Random Forest (V1 & V2)
├── 05_grid_search.ipynb            → Hyperparameter tuning with GridSearchCV
├── 06_forecast_linear.ipynb        → 2026 daily forecast using Linear model
└── 07_forecast_random_forest.ipynb → 2026 daily forecast using Random Forest
```

---

## Repository Structure

```
enerji/
├── notebooks/          # Jupyter notebooks (run 00–07 in order)
├── data/
│   ├── raw/            # Source data files
│   │   ├── electricity_consumption_2024_2025.csv   → EPIAS real-time consumption
│   │   ├── province_share_YYYY_MM.csv (24 files)   → Monthly province consumption shares
│   │   ├── weather_by_province_2024_2025.csv        → Daily weather for 81 provinces
│   │   ├── public_holidays_2024_2025.csv            → Public holidays & weekends calendar
│   │   └── electricity_consumption_20260220.xlsx   → Actual consumption Feb 20, 2026 (validation)
│   └── processed/      # Processed & model-ready datasets
│       ├── merged_dataset.csv          → Raw data merged (province × date)
│       ├── training_dataset.csv        → Feature-engineered model training set
│       ├── weather_by_province_2026.csv          → 2026 province-level weather
│       ├── weather_turkey_weighted_2026.csv      → 2026 Turkey-wide weighted weather
│       ├── province_daily_consumption.csv        → Province daily consumption totals
│       └── daily_consumption_totals.csv          → Turkey-wide daily totals
├── models/             # Trained model artifacts (.pkl)
│   ├── best_random_forest_model.pkl   → Grid-search optimized RF (production model)
│   ├── random_forest_model_v1.pkl     → RF first version
│   ├── random_forest_model_v2.pkl     → RF second version
│   └── linear_regression_model.pkl   → Linear Regression baseline
├── requirements.txt
└── README.md
```

---

## Features Used

- **Weather:** Temperature (min/max/avg), humidity, precipitation, snow depth, wind speed, pressure, cloud cover
- **Energy variables:** HDD (Heating Degree Days), CDD (Cooling Degree Days)
- **Time:** Year, month, day, day-of-week, weekend flag
- **Lag features:** lag\_1, lag\_7, lag\_30
- **Rolling averages:** rolling\_7, rolling\_30
- **Holiday flag:** isHoliday

---

## Data Sources

- **EPIAS Transparency Platform** — Real-time electricity consumption data (2024–2025)  
  https://seffaflik.epias.com.tr/transparency/tuketim/gerceklesen-tuketim/gercek-zamanli-tuketim.xhtml

- **Meteostat** — Daily weather statistics for 81 Turkish provinces  
  https://meteostat.net | Python: `pip install meteostat`

---

## Setup

```bash
pip install -r requirements.txt
```

Run notebooks sequentially in Jupyter Lab / Jupyter Notebook (00 → 07).
