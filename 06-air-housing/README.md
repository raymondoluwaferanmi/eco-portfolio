# Air Quality & Housing Prices
### A Hedonic Pricing Analysis of PM2.5 Pollution

**Author:** Raymond Oluwaferanmi · **Date:** November 2026 · **Tool:** R

---

## Research question
Does local air pollution (PM2.5) affect residential property values? If so, how much of a "price penalty" do homeowners pay for dirty air?

## Method
**Hedonic Pricing Model:** Housing is a bundle of attributes (size, age, location, environmental quality). We estimate the implicit price of clean air by regressing log house prices on PM2.5 and housing characteristics:
ln(Price_i) = β_0 + β_1 * PM2.5_i + β_2 * SqFt_i + β_3 * Bedrooms_i + β_4 * Age_i + γ_city + ε_i

- **Model 1:** Basic OLS without city fixed effects.
- **Model 2:** Adds city fixed effects (γ_city) to control for unobserved local amenities (schools, crime, etc.).
- **Standard Errors:** Heteroskedasticity-robust.

## Data
Since real estate transaction data is proprietary, this project uses a **simulated dataset** of 5,000 houses across four cities. The data is generated with a known true effect (house prices decrease by $5,000 per unit of PM2.5) to demonstrate the econometric pipeline.

## Key finding
The fixed-effects model (Model 2) recovers the true structural effect: a one-unit increase in PM2.5 is associated with a **1.5% decrease** in house prices (coefficient = -0.0148, p < 0.001).

**Demonstration of Omitted Variable Bias:** The simulation includes an unobserved amenity in "City A" that is positively correlated with high pollution (e.g., better schools and ocean views). 
*   **Model 1 (No City FE):** The coefficient is **biased and flips sign to +0.0096** (p < 0.001). The unobserved amenity completely masks the negative pollution penalty, leading to the false conclusion that pollution *increases* house prices.
*   **Model 2 (With City FE):** The city fixed effects absorb the unobserved amenity and **precisely recover the true -0.0148 effect**, demonstrating that fixed effects are essential for unbiased estimation. Without them, the analysis would be fundamentally flawed.

## Outputs
- `output/hedonic_results.html` — Regression table comparing Model 1 and Model 2.
- `output/pm25_vs_price.png` — Scatter plot of PM2.5 vs. Log House Prices with trend line.