# Indian Unemployment Rate Analysis

## Data Science Internship Project — Code Alpha

### Project Overview
This repository analyzes unemployment trends in India before and during the COVID-19 pandemic. It combines multiple unemployment datasets to explore time series patterns, COVID impact, regional disparities, and correlations with economic indicators.

### Key Objectives
- Load and clean India unemployment datasets
- Explore national, regional, rural, and urban unemployment trends
- Visualize time series behavior from 2019 to 2020
- Measure the impact of COVID-19 on unemployment rates
- Perform correlation analysis with related labor indicators
- Present findings with visual reports and summary statistics

## Dataset
The analysis uses two datasets stored in the `dataset/` folder:
- `Unemployment_in_India.csv`
- `Unemployment_Rate_upto_11_2020.csv`

These datasets include unemployment rate values along with metadata such as geography, month, and labor participation measures.

## Analysis Summary
The main analysis is implemented in `unemployment_rate_analysis.ipynb`, which performs the following:
- Data cleaning and preparation
- Descriptive statistics for overall unemployment and area-based comparisons
- Time series analysis of monthly unemployment trends
- COVID-19 impact assessment using pre-COVID and post-COVID periods
- Correlation and scatter analysis between unemployment and labor participation
- Monthly pattern visualization and regional comparisons

## Key Findings
- Average unemployment rate was around 11.9% from May 2019 to Nov 2020
- Urban unemployment was higher than rural unemployment during the analyzed period
- COVID-19 caused a sharp rise in unemployment, with increases near 8% across rural and urban areas
- Regional variation was significant, with some states showing substantially higher rates
- The analysis highlights the pandemic’s strong effect on labor markets and unemployment volatility

## Figures and Visual Reports
This repository includes generated visualizations:
- `correlation_analysis.png`
- `covid_impact_analysis.png`
- `monthly_patterns.png`
- `unemployment_time_series_analysis.png`

These images illustrate the correlation, COVID impact, month-by-month patterns, and time series trends.

## How to Use
1. Open `unemployment_rate_analysis.ipynb` in Jupyter Notebook or JupyterLab.
2. Install required Python packages such as `pandas`, `numpy`, `matplotlib`, and `seaborn`.
3. Run the notebook cells sequentially to reproduce the data loading, cleaning, analysis, and visualizations.

## Repository Structure
- `README.md` — Project overview and usage guide
- `unemployment_rate_analysis.ipynb` — Main analysis notebook
- `dataset/` — Source CSV files used for analysis
- `LICENSE` — Repository license information
- `*.png` — Generated visualization images

## License
See `LICENSE` for licensing details.
