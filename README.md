# Talknlock Marketing Intelligence System
**Author:** Kamlendu Kumar

## Project Overview
This repository contains a complete machine learning and data engineering pipeline built for the Talknlock technical assignment. The primary objective of this project is to predict the 'Reach' of a social media post *before* it goes live. By leveraging historical data and predictive modeling, this system allows marketing teams to optimize their content strategy proactively and minimize wasted ad spend.

## Files Included
* **`marketing_dataset.csv`**: A synthetically generated dataset of 600 social media records. It embeds real-world business logic and marketing patterns (e.g., video formats yielding higher impressions, platform-specific conversion rates).
* **`Talknlock_Data_Analysis.ipynb`**: The core Jupyter Notebook containing:
  1. Exploratory Data Analysis (EDA) outlining actionable business insights.
  2. Predictive Model Training (Random Forest Regressor) with strict measures to prevent Data Leakage.
  3. Model Explainability (Feature Importance mapping).
  4. An interactive UI Prototype built with `ipywidgets` to test the model logic in real-time.

## Tech Stack
* **Language:** Python
* **Data Processing:** Pandas, Numpy
* **Machine Learning:** Scikit-Learn (Random Forest Regressor)
* **Visualization:** Matplotlib, Seaborn
* **Prototyping:** Ipywidgets
