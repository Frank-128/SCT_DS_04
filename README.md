# Traffic Accident Pattern Analysis Dashboard - Task 4

## Overview

This project focuses on analyzing traffic accident data to identify patterns related to accident severity, weather conditions, visibility, time of day, and accident hotspots.

The analysis was performed using Python for data preprocessing and exploratory data analysis (EDA), while Tableau was used to develop an interactive dashboard for visual storytelling and accident pattern exploration.

The primary objective of the project was to transform raw traffic accident data into meaningful analytical insights that can support traffic safety awareness and data-driven decision-making.

---

# Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Tableau
- Google Colab / Jupyter Notebook

---

# Project Structure

```bash
TASK_4/
│
├── dashboard/
│   └── task4.twbx
│
├── data/
│   └── cleaned_accidents.csv
│
├── images/
│   ├── analytics_section.png
│   ├── dashboard.png
│   ├── hotspot_map.png
│   └── kpi.png
│
├── notebook/
│   └── SCT_DS_04.ipynb
│
└── README.md
```

---

# Problem Statement

Traffic accidents are influenced by several environmental and temporal factors such as weather conditions, visibility levels, and traffic density.

This project aims to analyze traffic accident trends and uncover insights related to:

- Accident severity distribution
- Peak accident hours
- Weather-related accident patterns
- Day vs night accident trends
- Geographic accident hotspots
- Visibility impact on accident severity

---

# Data Cleaning & Preprocessing

Several preprocessing steps were applied before analysis:

- Handling missing values
- Selecting relevant analytical features
- Datetime conversion and feature extraction
- Extracting hourly accident patterns
- Preparing geographic coordinates for spatial analysis

Additional engineered features included:

- Hour of accident occurrence
- Day of week
- Day/Night categorization

---

# Exploratory Data Analysis (EDA)

Several visualizations were developed to better understand accident patterns and contributing factors.

The analysis included:

- Accident severity distribution
- Accidents by hour of day
- Weather condition analysis
- Day vs night accident comparison
- Visibility vs severity analysis
- Geographic hotspot analysis

---

# Dashboard Preview

## Full Interactive Dashboard

![Dashboard](images/dashboard.png)

---

# KPI Overview

The dashboard includes key accident metrics such as:

- Total accidents
- Average accident severity
- Most common weather condition
- Peak accident hour

![KPI Section](images/kpi.png)

---

# Accident Hotspot Analysis

A geospatial hotspot map was created using latitude and longitude coordinates to visualize accident-prone regions.

The map highlights regions with higher accident concentrations and severity levels.

![Hotspot Map](images/hotspot_map.png)

---

# Analytical Visualizations

The dashboard also includes several analytical visualizations for temporal and environmental analysis.

These visualizations help identify:

- Rush-hour accident trends
- Weather-related accident frequencies
- Day vs night accident distribution
- Severity distribution patterns

![Analytics Section](images/analytics_section.png)

---

# Interactive Tableau Dashboard

An interactive Tableau dashboard was developed to allow dynamic exploration of accident trends and environmental factors.

Dashboard features include:

- Interactive filtering
- Weather-based analysis
- Severity-based exploration
- Geospatial hotspot visualization
- Temporal accident analysis

---

# Key Insights

- Accident frequency peaks during high-traffic daytime hours.
- Weather conditions such as light rain and overcast environments contribute significantly to accident occurrences.
- Most accidents fall within moderate severity levels.
- Daytime accidents occur more frequently than nighttime accidents.
- Reduced visibility conditions are associated with increased accident severity.
- Geographic hotspot regions indicate areas with higher accident concentration and potential traffic risk.

---

# How To Run The Project

## 1. Clone Repository

```bash
git clone https://github.com/Frank-128/SCT_DS_04
```

---

## 2. Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn
```

---

## 3. Open Jupyter Notebook

```bash
jupyter notebook
```

---

## 4. Run Notebook

Navigate to:

```bash
notebook/SCT_DS_04.ipynb
```

and run all notebook cells.

---

# Tableau Dashboard

Open the Tableau dashboard file:

```bash
dashboard/task4.twbx
```

using Tableau Desktop or Tableau Public.

---

# Dataset

Dataset Used:

- US Traffic Accident Dataset

Dataset Source:

https://www.kaggle.com/datasets/sobhanmoosavi/us-accidents

---

# Author

Frank Ndagula  
Data Science Intern