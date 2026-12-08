# ISGS Renewable Energy – Exploratory Data Analysis

An end-to-end data analytics project examining India's renewable energy generation across Inter-State Generating Stations (ISGS), focusing on energy source contributions, generation trends, regional variations, and power plant performance.

## Dataset Overview

- **Source:** India Data Portal
- **Dataset:** ISGS Renewable Energy Generation
- **Period:** September 2019 – April 2025
- **Original Dataset:** 200,234 rows × 12 columns

## Project Methodology

- **Data Exploration:** Dataset structure, descriptive statistics, and data quality assessment.
- **Data Preprocessing:** Missing value treatment, duplicate removal, data standardization, IQR-based outlier capping, and feature engineering.
- **Exploratory Data Analysis:** Univariate, bivariate, and multivariate analysis using statistical and visual methods.
- **Interactive Visualization:** Donut, bar, treemap, violin, and bubble charts using Plotly.
- **Insights & Recommendations:** Generation trends, source performance, seasonal patterns, and data-driven recommendations.

## Key Findings

- Solar and Wind are the dominant renewable energy sources.
- Rajasthan leads in total recorded renewable energy generation.
- Solar generation performs best during summer, while Wind performs best during monsoon.
- March 2025 records the highest monthly generation.
- Installed capacity generally shows a positive relationship with generation.

## Tools & Libraries

- **Python**
- **Pandas & NumPy** – Data manipulation and statistical analysis
- **Matplotlib & Seaborn** – Static visualization
- **Plotly** – Interactive visualization
- **Jupyter Notebook** – Development environment

## Repository Contents

| File | Description |
|---|---|
| `ISGS_Renewable_Energy_Analysis.ipynb` | Complete data analysis and visualization |
| `README.md` | Project documentation |

## Getting Started

1. Clone or download the repository.
2. Install the required libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn plotly jupyter
   ```

3. Download the dataset from India Data Portal and update the dataset path if necessary.
4. Open the Jupyter Notebook and run all cells sequentially.

---

**Author:** Vipin V Lal  
**Project:** Renewable Energy Analytics Using Python
