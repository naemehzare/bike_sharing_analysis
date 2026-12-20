# 🚲 Bike Sharing Demand — Exploratory Data Analysis

An exploratory data analysis (EDA) project on the **Bike Sharing Demand** dataset using Python, Pandas, Matplotlib, and Seaborn.

## ✨ What's Covered

- 📥 Loading and inspecting the dataset (`train.csv`)
- 🧹 Checking data types, missing values, and duplicates
- 📊 Summary statistics (`describe`, `info`)
- 📈 Distribution analysis of bike rental counts
- 🔍 Feature exploration (season, weather, temperature, humidity, etc.)

## 📋 Prerequisites

- Python 3.8+
- Jupyter Notebook / JupyterLab

## 🚀 Installation & Run

### 1. Clone the project

```bash
git clone https://github.com/USERNAME/bike-sharing-analysis.git
cd bike-sharing-analysis
```

### 2. Create a virtual environment (optional but recommended)

```bash
python -m venv venv
# Windows
venv\Scripts\activate
# Linux/macOS
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Add the dataset

Place `train.csv` in the project root directory (or update the path in the notebook).

### 5. Run the notebook

```bash
jupyter notebook bike_sharing_analysis.ipynb
```

## 🗂️ Dataset

The dataset contains hourly bike rental data with the following columns:

| Column | Description |
|--------|-------------|
| `datetime` | Date and time of the record |
| `season` | Season (1 = spring, 2 = summer, 3 = fall, 4 = winter) |
| `holiday` | Whether the day is a holiday |
| `workingday` | Whether the day is a working day |
| `weather` | Weather situation (1–4) |
| `temp` | Temperature (normalized) |
| `atemp` | "Feels like" temperature (normalized) |
| `humidity` | Relative humidity |
| `windspeed` | Wind speed |
| `casual` | Number of non-registered users |
| `registered` | Number of registered users |
| `count` | Total number of bike rentals (target) |
