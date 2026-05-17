# Startups Research - Data Analysis
End-to-end exploratory data analysis of startup funding using historical datasets. 
The project cleans and prepares data, segments markets, detects outliers, analyzes funding types and returns, 
and explores time trends to derive investment insights and recommendations.

## Project Overview
A financial firm wants to understand startup funding patterns and evaluate market entry via acquisition and growth. 
This analysis focuses on funding dynamics, segment structure, and return efficiency to inform strategy.

## Technologies Used
- Python
- pandas
- NumPy
- Matplotlib
- Jupyter Notebook

## Data
- `cb_investments.zip` → `cb_investments.csv` (startup profiles and funding details)
- `cb_returns.csv` (returns by funding type, yearly)

## Key Steps
- Data cleaning: missing values, types, date parsing, duplicates
- Feature engineering: funding duration groups, market segmentation
- Outlier analysis: IQR-based detection per segment
- Funding analysis: popularity vs volume vs returns
- Trend analysis: yearly round size, rounds count, growing segments
- Final recommendations based on 2014 dynamics

## Highlights
- Venture funding leads in volume, popularity, and returns.
- Most startups raise only one round, but long-duration fundraising dominates total capital.
- Technology and Medical show the fastest growth in 2014; Manufacturing remains top by volume.

## How to open the project
Open `startups.ipynb` in Jupyter or VS Code.(The datasets are not included in this repo due to licensing.)

## Outputs
- Summary tables
- Visualizations of funding distributions, segment dynamics, and return shares
- Conclusions and investment recommendations
