# ⚾ MLB Fan Engagement Predictive Model

## 🎯 Project Goal & Business Value

This project develops a **Predictive Model** using 2020-2024 MLB game data to forecast **High-Impact** fan engagement events. The methodology is designed to simulate data science efforts relevant to the National Baseball Hall of Fame's goal of **optimizing membership marketing** and **visitor satisfaction**.

## 🚀 Key Achievements

* **Feature Engineering:** Engineered a custom target variable (`High_Impact`) defined by games that are **High Scoring (Top 25%) AND Close (≤ 1 run difference)**.
* **Predictive Modeling:** Built a **Logistic Regression** classifier to predict this binary outcome.
* **Actionable Insight:** The strongest predictor of a High-Impact game was **Total Game Outs**, suggesting that long, dramatic, and extra-inning events drive the highest fan enthusiasm.

## 🛠️ Technology Stack

| Tool/Method | Purpose |
| :--- | :--- |
| **Python** (Pandas, NumPy) | Data Wrangling, Cleaning, and Feature Engineering |
| **Scikit-learn** | Logistic Regression Model Training, Evaluation, and Scaling |
| **Google Colab** | Cloud-based collaborative development and execution |

## 📈 Model Summary

| Metric | Result | Interpretation |
| :--- | :--- | :--- |
| **Overall Accuracy** | 95.51% | High accuracy due to class imbalance (implying the model is very good at identifying low-impact games). |
| **Key Predictor** | Total Game Outs (0.357 Coeff.) | **Actionable insight:** Longer, more dramatic games (extra innings, high scores) are most predictive of high fan engagement. |

## 🔗 Project Links

* **Live Executable Notebook:** https://colab.research.google.com/drive/1yOGyIdDXXfyBES1FHGIWMP0O7fdYl11W?usp=sharing 
* **Model Results:** https://github.com/ananyaparibrajak/MLB_Fan_Engagement_Prediction/blob/main/NBHoF_Model_Results_FINAL.csv 
