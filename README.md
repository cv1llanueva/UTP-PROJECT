# UTP-PROJECT

Educational project developed for a workshop with **IEEE PES UTP** about how to apply
**Machine Learning to Electrical Engineering** problems.

The repository contains three Jupyter notebooks that show end-to-end ML workflows:
data preprocessing, feature engineering, model training, evaluation, and visualization.

---

## 1. Forecasting Peru's Electrical Demand (COES)

**Notebook:** `DEMANDA.ipynb`  
**Data:** `DemandaCOES.xlsx`, `DemandaCOES.csv`, `DemandaCOES_2.csv`

We use historical demand data from COES to build ML models to forecast short-term
electrical demand in Peru.

Main steps:

- Time series preprocessing and calendar features (day of week, month, holidays, etc.)
- Creation of lag features and moving averages
- Training and comparison of three regressors:
  - Linear Regression  
  - Random Forest Regressor  
  - Gradient Boosting Regressor
- Comparison against a naïve baseline (lag_1)
- Multi-step forecast for the next month using the best model

---

## 2. Fault Location in a Transmission Line (Regression)

**Notebook:** `FAULT_LOCATOR.ipynb`  
**Data:** `DataLine1.csv`

We address the problem of **fault location** along a transmission line using
supervised regression.

Main steps:

- Use phase voltage and current measurements as input features
- Predict the **distance to the fault** (in % of the line or km)
- Train and compare three models:
  - Linear Regression  
  - Support Vector Regression (SVR, RBF kernel)  
  - Random Forest Regressor
- Split the dataset into **train / validation / test** subsets and evaluate performance

---

## 3. Fault Type Classification in a Transmission Line

**Notebook:** `TRANSMISSION_LINE.ipynb`

We build ML models to classify the **type of fault** in a transmission line using
phase voltages and currents.

Models used:

1. Multiclass Logistic Regression  
2. Support Vector Machine (SVM, RBF kernel)  
3. Random Forest

Dataset (per fault scenario) includes:

- `Distance`: fault distance (line length = 100 km)
- `LG`, `LL`, `LLG`, `LLL`: one-hot encoding of the fault type
- `Ia`, `Ib`, `Ic`: phase currents
- `Va`, `Vb`, `Vc`: phase voltages

Data extracted from:  
S. I. Ahmed *et al.*, “Deep Neural Network Based Fault Classification and Location Detection in Power Transmission Line,” ICECE 2022, pp. 252–255, doi: 10.1109/ICECE57408.2022.10088794.

---

## How to Run the Notebooks

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-user>/UTP-PROJECT.git
   cd UTP-PROJECT
