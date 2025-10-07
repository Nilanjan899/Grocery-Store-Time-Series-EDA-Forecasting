# 🛒 Grocery Store Sales Forecasting — Time Series Analysis

**Author:** Nilanjan Saha  
**Goal:** Forecast future sales for multiple grocery stores and product families using historical sales, promotions, holidays, and oil price data.  
**Dataset:** [Store Sales - Time Series Forecasting](https://www.kaggle.com/competitions/store-sales-time-series-forecasting/data)

---

## 📁 Project Structure

### 🗃️ Data
Raw datasets from the Kaggle competition:
- holidays_events.csv
- oil.csv
- sample_submission.csv
- stores.csv
- test.csv
- train.csv
- transactions.csv

### 📓 Notebook
Main analysis and modeling work:
- **grocery_notebook.ipynb** → Exploratory Data Analysis (EDA), model building, and predictions  
- **requirements.txt** → List of Python dependencies  
- **submission_for_kaggle.csv** → Final model predictions submitted to Kaggle  

---

### 📊 EDA Plots
Visual insights generated during EDA:
- Average_Onpromotion_by_DayOfWeek.png  
- Average_Onpromotion_by_Family.png
- Average_Onpromotion_by_Month.png
- Average_Onpromotion_By_Store_and_Family.png 
- Average_Onpromotion_by_Store_nbr.png 
- Average_Onpromotion_by_Year.png  
- Average_Sales_by_Day_Of_Week.png  
- Average_Sales_by_Family.png
- Average_Sales_by_Month.png  
- Average_Sales_By_Store_and_Family.png  
- Average_Sales_by_Store_nbr.png  
- Average_Sales_by_Year.png
- Daily_Average_Onpromotion.png  
- Daily_Average_Sales.png  
- Stores_Per_Product_Family.png

---


---

## 🧠 Project Overview

This project aims to **predict daily sales** for each store and product family using multi-dimensional time series data.  
It combines **exploratory data analysis (EDA)**, **feature engineering**, and **machine learning models** (mainly tree-based regressors like XGBoost or LightGBM).

The key steps performed in the notebook "grocery_notebook.ipynb" are as follows:

---

### 1️⃣ Data Understanding and Loading

- Loaded all seven CSV files (train, test, stores, transactions, oil, holidays, etc.).
- Merged them into a unified dataframe indexed by `date`, `store_nbr`, and `family`.
- Converted date columns to `datetime` objects for time-based feature creation.

---

### 2️⃣ Exploratory Data Analysis (EDA)

- Analyzed **sales patterns** across stores, families, months, and years.
- Generated visualizations (saved in `/notebook/EDA_plots/`) such as:
  - `Average_Sales_by_Family.png`
  - `Average_Onpromotion_by_Store_nbr.png`
  - `Daily_Average_Sales.png`
- Observed seasonality and store-level variations.
- Found correlations between oil prices, holidays, and sales trends.

---

### 3️⃣ Feature Engineering

Created new predictive features like:

| Category | Features |
|-----------|-----------|
| Time-based | Day, Month, Year, Day of Week, Week of Year |
| Rolling stats | Moving averages of past sales |
| Promotions | Average promotions per store/family |
| Lag features | Previous `n`-day sales for temporal dependency |
| External | Oil prices, holidays, store type, cluster |

---

### 4️⃣ Model Building

- Selected **XGBoost Regressor** (`XGBRegressor`) for its strong performance on tabular data.
- Split data into **training and validation sets** based on time (no shuffling).
- Tuned hyperparameters using grid/random search.
- Evaluated using **Root Mean Squared Log Error (RMSLE)**, as per competition metric.

---

### 5️⃣ Prediction and Submission

- Generated predictions on `test.csv` using the trained model.
- Saved output as `submission_for_kaggle.csv`.
- Verified submission format against `sample_submission.csv`.

---

### 6️⃣ Results and Insights

- Achieved **~0623 RMSLE training-validation accuracy**
- Key insights:
  - Promotions heavily influence sales spikes.
  - Sales vary significantly by store cluster and family type.
  - Oil price and holidays subtly affect overall demand trends.

---

## ⚙️ Requirements

All dependencies are listed in `requirements.txt`.  
You can install them with:

```bash
pip install -r notebook/requirements.txt
