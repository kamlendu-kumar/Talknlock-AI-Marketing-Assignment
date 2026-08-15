<div align="center">
  <h1>🚀 Talknlock AI Marketing Intelligence System</h1>
  <p><i>Predicting Social Media Reach Before Hitting 'Publish'</i></p>

  ![Python](https://img.shields.io/badge/Python-3.9+-blue?logo=python&logoColor=white)
  ![Scikit-Learn](https://img.shields.io/badge/Scikit_Learn-Model_Training-orange?logo=scikit-learn&logoColor=white)
  ![Pandas](https://img.shields.io/badge/Pandas-Data_Engineering-darkblue?logo=pandas&logoColor=white)
  ![Status](https://img.shields.io/badge/Status-Completed-success)
</div>

---

## 📌 The Context
This repository contains my technical submission for the **Talknlock AI/ML Intern Assignment**. I chose to tackle the problem of **Content Performance Prediction**. 

Instead of just training a model for the sake of accuracy, I focused on solving the core business problem: stopping media buyers from wasting ad budgets on posts that are mathematically likely to fail organically.

## 🛠️ What's Inside?

| File | What does it do? |
| :--- | :--- |
| 📄 **`marketing_dataset.csv`** | A custom 600-row synthetic dataset. Built with real-world marketing rules (e.g., Reels get higher reach, B2B Tech works better on LinkedIn). |
| 📓 **`Talknlock_Data_Analysis.ipynb`** | The main Jupyter Notebook. Includes data cleaning, EDA, model training, feature importance, and the final prototype UI. |

## 🧠 Technical Highlights

* **Data Leakage Handled:** I deliberately excluded 'Likes', 'Comments', and 'Shares' from the training data. We do not have these numbers *before* posting, so including them would cause severe data leakage in production.
* **Target Variable:** Predicted `Reach` using a **Random Forest Regressor** because social media algorithms are highly non-linear.
* **Explainability:** Built a Feature Importance chart so non-technical managers can actually understand *why* the model made a specific prediction.
* **Working UI Prototype:** Used `ipywidgets` to create a functional form right inside the notebook to test live inputs and output actionable business advice.

## 🚀 How to View & Run

1. Simply click on `Talknlock_Data_Analysis.ipynb` above to view the code, logic, and graphs directly on GitHub.
2. To run the UI prototype yourself, download this repository, open it in Jupyter Notebook or Google Colab, run all cells, and use the interactive dropdowns at the very bottom.

---
<div align="center">
<b>Designed & Developed by Kamlendu Kumar</b> <br>
<i>Master of Computer Applications Student | Full-Stack Builder</i>
</div>
