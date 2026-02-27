# 🌊 Water Temperature Prediction — CalCOFI Dataset

![Python](https://img.shields.io/badge/Python-3.8-blue?logo=python)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.0-orange?logo=scikit-learn)
![R2 Score](https://img.shields.io/badge/R²%20Score-0.99999-brightgreen)
![RMSE](https://img.shields.io/badge/Best%20RMSE-0.0143°C-green)
![Platform](https://img.shields.io/badge/Platform-Local%20/%20Kaggle-lightgrey)

---

## 📌 Overview

This project investigates the relationship between **ocean water salinity and water temperature** using the **CalCOFI dataset** — one of the longest and most complete oceanographic time series in the world (1949–present, 864,863 samples).

**Research Question**: *Is there a relationship between water salinity and water temperature? Can we accurately predict water temperature based on salinity and other oceanographic features?*

**Answer: Yes — with near-perfect accuracy using Polynomial Regression.**

---

## 📊 Results

| Model | RMSE | MSE | R² Score |
|---|---|---|---|
| Multiple Linear Regression | 0.3065°C | 0.0939 | — |
| Polynomial Regression + Ridge | **0.0143°C** | **0.000204** | **0.99999 ✅** |

> Best hyperparameters found via GridSearchCV: `degree=3`, `alpha=1.0`

---

## 🗂️ Dataset — CalCOFI

The **California Cooperative Oceanic Fisheries Investigations (CalCOFI)** dataset is the longest oceanographic time series in the world.

| Property | Value |
|---|---|
| Time span | 1949 – present |
| Total samples | 864,863 |
| Files used | `bottle.csv`, `cast.csv` |
| Target variable | `T_degC` (Water Temperature in °C) |
| Key feature | `Salnty` (Salinity in PSU) |

🔗 [Dataset on Kaggle](https://www.kaggle.com/datasets/sohier/calcofi)

---

## 🔍 Project Pipeline

1. **Data Loading** — Load `bottle.csv` and `cast.csv`
2. **EDA** — Statistical summary, NaN visualization, distribution analysis
3. **Data Cleaning** — Drop irrelevant columns, remove duplicates, handle missing values
4. **Feature Selection** — Keep oceanographic features relevant to temperature
5. **Scaling** — StandardScaler applied before model fitting
6. **Modeling**:
   - Multiple Linear Regression (baseline)
   - Polynomial Regression (degree=3) + Ridge Regularization + GridSearchCV
7. **Evaluation** — MSE, RMSE, R² Score, Predicted vs Actual plots

---

## 🏗️ Models Used

### 1. Multiple Linear Regression
- Baseline model
- RMSE: **0.3065°C**
- Already a strong result given the scale of the data

### 2. Polynomial Regression + Ridge + GridSearchCV
- Pipeline: `PolynomialFeatures → Ridge`
- Hyperparameter search over degree `[1, 2, 3, 4, 5]` and alpha `[0.1, 1.0, 10.0, 100.0]`
- Best config: `degree=3`, `alpha=1.0`
- RMSE: **0.0143°C** — near perfect predictions
- R²: **0.99999**

---

## 🚀 How to Run

1. **Clone the repository**
```bash
git clone https://github.com/your-username/calcofi-water-temperature-prediction.git
cd calcofi-water-temperature-prediction
```

2. **Install dependencies**
```bash
pip install -r requirements.txt
```

3. **Download the dataset** from Kaggle and place the files under:
```
data/
├── bottle.csv
└── cast.csv
```

4. **Open the notebook**
```bash
jupyter notebook predicting_the_water_temperature_based_on_salinity.ipynb
```

> ⚠️ The dataset is large (~864K rows). Running GridSearchCV with high polynomial degrees may cause MemoryErrors on machines with less than 16GB RAM. Use a data sample for faster iteration.

---

## 🛠️ Tech Stack

- Python 3.8
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

---

## 📈 What I'd Improve Next

- Investigate why higher polynomial degrees fail — likely memory constraints during GridSearch
- Try tree-based models (Random Forest, XGBoost, LightGBM) for comparison
- Add a **temporal analysis**: how has the salinity-temperature relationship changed from 1949 to present?
- Use data sampling for faster visualization without MemoryErrors
- Deploy as a simple web app using Streamlit

---

## 📬 Contact

📧 mouadmeziane28@gmail.com
