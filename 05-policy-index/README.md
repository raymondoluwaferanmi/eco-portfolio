# Simulated Climate Policy Stringency & Economic Growth
### A pipeline demonstration for modeling environmental policy and economic development.

**Author:** Raymond Oluwaferanmi · **Date:** November 2026 · **Tool:** Python

---

## Research question
This project is a **methodological demonstration** of how to build a data pipeline to analyze the relationship between economic growth (GDP per capita) and environmental policy stringency.

## Method
1. **Data Engineering:** Utilized Python (`requests`, `pandas`) to programmatically query the World Bank API and extract GDP per capita data for **208 sovereign economies**.
2. **Index Construction:** Because the real OECD Environmental Policy Stringency (EPS) index is proprietary, I created a **simulated** proxy index (0–6 scale) as a function of GDP per capita plus noise. This allows me to demonstrate the full data engineering and regression pipeline without violating data licenses.
3. **Analysis:** Ran an Ordinary Least Squares (OLS) regression using `statsmodels` to validate the pipeline.

## Data
| Source | Variable | Method |
|--------|----------|--------|
| World Bank API | GDP per Capita | `requests` (JSON API) |
| Simulated | Policy Stringency Index | Generated in Python (0–6 scale) |

**Data Cleaning Note:** The pipeline explicitly queries the World Bank Country Metadata API (`region != "Aggregates"`) to ensure only sovereign economies are included. The final sample consists of **208 sovereign economies**, excluding regional aggregates like "World" or "Sub-Saharan Africa." 

## Important Note on Interpretation
Because the Policy Stringency Index is simulated as a function of GDP, the regression's statistically significant positive coefficient is **built-in by design**. This is not an empirical finding about the real world—it is a proof-of-concept that the data pipeline and OLS estimator are functioning correctly. If I had access to the real OECD EPS data, I could swap it into this exact same pipeline to generate a true empirical result.

## Outputs
- `policy_analysis.ipynb` — The full Python Jupyter Notebook.
- `policy_index_plot.png` — Scatter plot of GDP vs. Simulated Policy Stringency.