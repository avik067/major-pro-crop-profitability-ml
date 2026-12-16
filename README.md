
# Comparative Profitability and Business Viability Analysis of Horticulture, Controlled-Environment Agriculture, and Traditional Farming

**MCA Final Year Major Project**

## Overview
This repository contains the data engineering pipeline, statistical evaluation, and supervised machine learning models analyzing the profitability, water footprint, price volatility, and credit risk (NPA) across three agricultural tiers (2010–2024):
- **Tier 1:** Traditional Open-Field Staples (Rice, Wheat, Maize)
- **Tier 2:** Open-Field Commercial Horticulture (Tomato, Onion, Potato, Banana)
- **Tier 3:** Protected & Hydroponic Cultivation (Hydroponic Lettuce, Greenhouse Tomato, Protected Capsicum, Hydroponic Strawberry)

## Repository Structure
- `data/processed/master_crop_profitability.csv` — Unified 825-row multi-country, multi-tier dataset
- `notebooks/base.ipynb` — Global macro resource trends (Population, Arable Land, Freshwater Withdrawals)
- `notebooks/crops.ipynb` — Multi-tier feature engineering, 5-model `scikit-learn` regression benchmarking, and chart exports
- `outputs/` — High-resolution (300 DPI) evaluation and feature importance visualizations

## Key Results
- **Gradient Boosting Regressor** achieved peak predictive performance (**Test R² = 0.9924**, **5-Fold CV R² = 0.8497**, **MAE = $4,498.04/ha**).
- **Initial CAPEX per Hectare**, **Protected/Hydroponic Tier classification**, and **Price Volatility (CV)** emerged as the primary drivers of farm net profitability.

## How to Run
go to notebooks; two modules can be run separately