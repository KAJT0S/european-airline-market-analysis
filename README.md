# European Air Routes Analysis & Price Prediction

## Project Overview
This project provides a deep dive into the European airline market using a dataset of over 40,000 flight routes. The goal is to identify patterns in ticket pricing, segment the market, and build a predictive model for flight costs. 

Unlike standard ML projects, this analysis incorporates advanced statistical testing to validate market differences across countries.

## Key Features & Methodology
* **Exploratory Data Analysis (EDA):** Visualizing price distributions and identifying market trends in Europe.
* **Advanced Statistics:** * **ANOVA & Tukey’s HSD:** Comparing average ticket prices across top European markets to find statistically significant differences.
    * **MANOVA:** Testing the joint impact of departure countries on both price and flight duration.
* **Factor Analysis (EFA):** Using **Varimax rotation** to uncover latent structures in flight data (e.g., distinguishing between "Logistics/Scale" and "Economy" factors).
* **Unsupervised Learning:** Route segmentation using **K-Means Clustering** and the Elbow Method to identify distinct flight categories (e.g., short-haul budget vs. long-haul premium).
* **Supervised Learning:** Building price prediction models using **Linear Regression** and **Random Forest Regressor**, achieving high R2 scores.
* **Feature Importance:** Identifying that flight duration and country of origin are the primary drivers of European ticket prices.

## Tech Stack
* **Language:** Python
* **Statistics:** `scipy.stats`, `statsmodels`, `factor_analyzer`
* **Machine Learning:** `scikit-learn`
* **Data Manipulation:** `pandas`, `numpy`
* **Visualization:** `seaborn`, `matplotlib`

## How to Run
1. Clone the repo.
2. Install dependencies: `pip install -r requirements.txt`
3. Execute the notebook in the `notebooks/` directory.