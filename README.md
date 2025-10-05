# Titanic Survival EDA & Prediction 

This project performs **exploratory data analysis (EDA)** and builds a **Logistic Regression model** to predict survival of passengers aboard the Titanic. It demonstrates data cleaning, visualization, feature engineering and model building with Scikit-learn.

---

## Project Overview

* Cleaned and explored the Titanic dataset
* Analyzed survival trends by age, class, gender, and fare
* Engineered features and built preprocessing pipelines
* Trained and evaluated a **Logistic Regression** model

---

## Project Structure

```
├── eda.ipynb            # Main analysis notebook
├── Titanic-Dataset.csv  # Dataset (not included here)
└── README.md            # Project documentation
```

---

## Requirements

Install dependencies before running:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

---

## How to Run

1. Clone this repo:

   ```bash
   git clone https://github.com/your-username/titanic-eda.git
   cd titanic-eda
   ```
2. Open the notebook:

   ```bash
   jupyter notebook eda.ipynb
   ```
3. Run all cells to reproduce the analysis.

---

## Key Insights

* Women and children had **higher survival rates**.
* 1st class passengers had **better chances** of survival.
* **Fare** showed a mild positive correlation with survival.
* Dataset distributions showed **right-skewness** in *Age* and *Fare*.

