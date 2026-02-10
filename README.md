# 🏙️ NYC Congestion Pricing Audit (2025)

A high-performance data engineering and analytics pipeline designed to audit the impact of the NYC Congestion Pricing program. This project processes 20M+ taxi records using Dask to evaluate revenue integrity, traffic velocity shifts, and behavioral patterns.

## 🚀 Overview

This repository contains a full-stack data science solution:
1.  **Distributed Pipeline**: Built with **Dask** to handle large-scale NYC TLC datasets (Parquet/CSV).
2.  **Audit Logic**: Detects "Ghost Trips" and measures the "Border Bounce" effect at the Congestion Zone periphery.
3.  **Weather Elasticity**: Correlates taxi demand with precipitation data to assess program resilience.
4.  **Premium Dashboard**: A **Streamlit**-based interactive visualization tool with custom themes and 3D maps.
5.  **Automated Reporting**: Generates high-fidelity **PDF Audit Reports** for executive stakeholders.

## 🛠️ Tech Stack

*   **Logic**: Python 3.12
*   **Data Processing**: Dask, Pandas, PyArrow
*   **Visuals**: Plotly, PyDeck (3D GeoSpatial)
*   **Dashboard**: Streamlit
*   **Reporting**: FPDF
*   **Environment**: Virtualenv with PIP

## 📁 Structure

```text
.
├── ingestion/           # Data fetching and raw storage
├── processing/          # Dask-powered ETL and cleaning
├── visualization/       # Streamlit dashboard (dashboard.py)
├── reports/             # PDF report generator logic and output
├── data/                # Local data lake (raw/processed/audit)
├── pipeline.py          # Main execution entry point
└── requirements.txt     # Dependency list
```

## 🚥 Quick Start

### 1. Installation
Clone the repo and install dependencies:
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pip install statsmodels setuptools  # Required for trendline analysis
```

### 2. Run the Pipeline
Execute the full audit pipeline (Ingestion -> Processing -> Audit):
```bash
python pipeline.py
```

### 3. Launch Dashboard
Start the interactive visualization server:
```bash
streamlit run visualization/dashboard.py
```

## 📊 Key Features

### 📍 Spatial Audit (Border Effect)
Using PyDeck's 3D GeoJsonLayer, we visualize the percentage shift in drop-offs near 60th Street. Red zones indicate a decrease in drop-offs, suggesting passengers are exiting just outside the zone to avoid the $15 surcharge.

### ⚡ Velocity Analysis
Heatmaps compare average speeds (MPH) across different hours and days between 2024 (Baseline) and 2025 (Post-Pricing). This quantifies the program's success in reducing CBD congestion.

### 🌧️ Weather Elasticity
A linear regression analysis between daily trip counts and precipitation (mm). An **Inelastic** score suggests that the surcharge revenue is stable regardless of weather variation.

### 🕵️‍♂️ Ghost Trip Detection
Identifies anomalies where vendors applied surcharges to trips that never entered the designated congestion zones, ensuring financial accountability.

## 📜 License
Internal Audit Prototype - NYC Department of Transportation (DOT) Data Science Task.
# Data-Science
# Data-Science
