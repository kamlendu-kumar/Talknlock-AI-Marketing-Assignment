<div align="center">

# 📈 Talknlock Marketing Intelligence System
*A Data-Driven Approach to Predictive Content Performance*

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Pandas](https://img.shields.io/badge/Pandas-2C2D72?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=Jupyter&logoColor=white)](https://jupyter.org/)

</div>

---

## 🎯 Project Overview
This repository houses a complete data engineering and machine learning pipeline developed for the **Talknlock Technical Assignment**. The primary business objective is to accurately predict the **'Reach'** of a social media post *before* it is published.

By shifting from guesswork to predictive modeling, this system enables marketing agencies to optimize content strategies proactively, maximize engagement, and significantly reduce wasted ad spend.

---

## 🗂️ Repository Structure

| File Name | Description |
| :--- | :--- |
| 📊 **`marketing_dataset.csv`** | A synthetically engineered dataset comprising 600 social media records. It strictly embeds real-world marketing logic (e.g., video formats yielding higher reach, platform-specific B2B conversion rates). |
| 📓 **`Talknlock_Data_Analysis.ipynb`** | The core execution environment containing the entire analytical and modeling pipeline. |

---

## ⚙️ Core Technical Features

* **Exploratory Data Analysis (EDA):** Deep-dive visual analysis extracting actionable business insights from raw engagement metrics.
* **Robust Predictive Modeling:** Utilizes a `RandomForestRegressor` perfectly tailored for highly non-linear marketing data.
* **Strict Data Leakage Prevention:** Strategic feature selection ensuring metrics only available *after* publishing (like saves, shares, likes) are excluded from the training phase.
* **Model Explainability:** Implements Feature Importance mapping to translate complex mathematical weights into non-technical business reasoning.
* **Interactive UI Prototype:** A built-in `ipywidgets` dashboard allowing users to input campaign parameters and receive instant reach predictions alongside actionable scheduling recommendations.

---

<div align="center">
<b>Built with 💻 by Kamlendu Kumar</b>
</div>
