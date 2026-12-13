

# 📊 Data Analysis Projects

This repository contains my data analysis and machine learning projects built using Python and real-world datasets.

---

## 📌 Introduction

Aspiring data analyst with a focus on statistical modeling and real-world data analysis. This repository showcases my projects in data analysis, visualization, and machine learning.

---

## 🚀 Projects

## 📊 Project 1: Sleep Cycle vs Student Performance

### Description
This project analyzes the relationship between sleep patterns and academic performance using statistical techniques.

### Work Done
- Data cleaning and preprocessing  
- Exploratory Data Analysis (EDA)  
- Data visualization using Python  
- Identified patterns between sleep and performance  

### Tools Used
- Python  
- Pandas  
- Matplotlib  

### Outcome
Identified key patterns showing how sleep duration influences academic performance.
---

## 📁 Project 2: Social Media Mood Analysis Dataset

### Description
Designed and published a dataset on Kaggle, collected via Google Forms, to study the impact of social media usage on mood and behavior.

### Dataset Highlights
- Includes demographics, usage patterns, and emotional states  
- Tracks mood before and after social media usage  
- Captures behavioral factors like distraction, relaxation, and comparison  

### Applications
- Data analysis  
- Statistical modeling  
- Machine learning  

---

## 📈 Project 3: Gold & Silver Price Analysis (2020–2026)

### Description
This dataset provides a simulated timeline of monthly gold and silver prices in India for time-series forecasting and analysis.

### Features
- Monthly price data (2020–2026)  
- Simulated market trends and volatility  
- Preprocessed values for machine learning models  

### Use Cases
- Time-series forecasting (ARIMA, regression)  
- Financial data analysis  
- Machine learning practice  

---

## 🔗 Profiles
Kaggle:
https://www.kaggle.com/greatcool

Datasets:
https://www.kaggle.com/datasets/greatcool/social-media-usage-and-its-impact-on-users
https://www.kaggle.com/datasets/greatcool/gold-and-silver-prices-india-2020-2026

Tableau: 
https://public.tableau.com/app/profile/yamini.s8824/viz/PayDiscrimination_17748009371940/Sheet2
https://public.tableau.com/app/profile/yamini.s8824/viz/unhealthy_machines_17747890963580/Dashboard1

---

## 👤 About Me
Integrated M.Sc. Computational Statistics and Data Analytics student at VIT Vellore  
Interested in Machine Learning, Data Analytics, and real-world problem solving

---

## 📊 Sample Output

### Power BI Dashboard – Sleep Cycle vs Student Performance

<img width="1229" height="680" alt="image" src="https://github.com/user-attachments/assets/716afeaf-6775-47e2-962f-528e0a49d6fb" />

---
**📊 Project 4: Heart Attack Risk Prediction & Data Pipeline**
Description
Developed an end-to-end data science pipeline to predict heart attack risks using the UCI Heart Disease dataset . The dataset was taken from kaggle. This project involved transitioning from raw, messy data to a validated predictive model with nearly 80% accuracy.

**Dataset**
https://www.kaggle.com/datasets/imnikhilanand/heart-attack-prediction
---

**Key Technical Contributions:**
**Advanced Data Cleaning:** Handled missing values (represented as '?') by converting them to numeric types and applying mean imputation to maintain dataset integrity.

**Feature Engineering:** Standardized feature scales using StandardScaler to ensure the model was not biased toward variables with larger ranges like Cholesterol levels.

**Predictive Modeling:** Implemented a regression-based approach to estimate heart attack probability, achieving an R² score of 0.38.

**Model Evaluation:** Developed a Confusion Matrix to visualize classification performance, achieving a final Accuracy of 79.6%.

**Visual Analysis:** Created comparative visualizations (Actual vs. Predicted) to identify patterns in model error and variance.
---

**Tech Stack:**

**Languages:** Python

**Libraries**: Pandas, NumPy, Scikit-Learn (Linear Regression, Train-Test Split), Matplotlib, Seaborn

**Tools:** Jupyter Notebook, Git/GitHub
---

**📊 **Project 5: # Synthetic Housing Data & Regression Pipeline**

## Project Overview
This project demonstrates an end-to-end data science workflow, starting from raw mathematical simulation to predictive machine learning modeling. Instead of using a static, pre-existing dataset, this script dynamically generates a **10,000-sample housing market dataset** based on realistic statistical dependencies. It then trains a Linear Regression model to predict property values based on both structural features and geographic constraints.

## Key Components

* **Algorithmic Data Generation:** Generates synthetic features using `numpy` probability distributions. Features include structural variables (`Square_ft`, `Bedrooms`), environmental infrastructure (`Water_Supply`), and geographic tiers (`Location`).
* **Feature Dependency Logic:** Mimics real-world market mechanics by establishing mathematical correlations between variables (e.g., bedroom count directly scales the living area footprint; location dictates the baseline price per square foot).
* **Data Preprocessing & Pipeline:** 
  * Implements **One-Hot Encoding** (`pd.get_dummies`) to translate categorical features into a machine-readable format while utilizing `drop_first=True` to avoid the dummy variable trap.
  * Applies **Standardization** (`StandardScaler`) to scale numeric inputs, ensuring stable model optimization.
* **Predictive Modeling:** Splits the structured data into 70/30 train/test partitions, fits an `sklearn` `LinearRegression` architecture, and evaluates predictive accuracy using $R^2$ Score and Mean Squared Error (MSE).
* **Visual Validation:** Generates a scatter plot mapping Predicted vs. Actual home values against an ideal reference line to visually diagnose model variance and residuals.

## Tech Stack
* **Language:** Python
* **Data Manipulation:** `pandas`, `numpy`
* **Machine Learning:** `scikit-learn`
* **Data Visualization:** `matplotlib`
---

**📊 **Project 6: **
# Clean Time-Series Market Simulation Data & Forecasting

An end-to-end data analysis and predictive modeling project that simulates financial market asset price dynamics and evaluates time-series characteristics using classical statistical models. This project utilizes an algorithmically generated, noise-controlled synthetic stock dataset representing a full 365-day trading timeline for the year 2025.

---

## 📈 Project Overview

Predicting and modeling financial time-series data requires navigating non-stationary structures and stochastic trends. This project sets up a reliable, computationally reproducible simulation environment to benchmark statistical forecasting frameworks. 

The pipeline includes:
1. **Data Generation**: Sequencing asset closing prices using an additive trend and noise framework.
2. **Feature Engineering**: Computing dynamic indicators including rolling trends and asset risk scales.
3. **Stationarity Testing**: Applying rigorous statistical inference methods to check for unit roots.
4. **Predictive Modeling**: Fitting linear autoregressive integrated moving average architectures to project price movements.

---

## 🧬 Data Architecture & Generation Methodology

The asset dataset is generated programmatically without dependencies on live financial providers, ensuring deterministic reproducibility (locked with a fixed random seed of 42). 

### Underlying Framework
The daily asset prices are sequentially calculated using an **Additive Random Walk with Drift**. In this framework, the price at any given day is determined by taking the previous day's price, adding a fixed daily increment (the deterministic drift trend), and adding a random shock (stochastic white noise). This random noise component is independent, identically distributed, and drawn from a stable normal distribution centered perfectly at zero with a tightly controlled scale.

### Feature Schema
| Feature Column | Data Type | Description |
| :--- | :--- | :--- |
| **`Date`** | DateTime | Continuous daily calendar timeline running from `2025-01-01` to `2025-12-31`. |
| **`Closed_price`** | Float | Simulated daily closing price of the asset based on the random walk model. |
| **`Daily_Return`** | Float | Percentage price change calculated from the previous market day. |
| **`Ma_20`** | Float | Rolling 20-day Simple Moving Average (SMA) tracking short-term trend dynamics. |
| **`daily_volatility`** | Float | Rolling 14-day standard deviation of daily returns mapping historical asset risk scales. |

---

## 🛠️ Tech Stack & Key Libraries

* **Language**: Python 3.12+
* **Data Manipulation**: `Pandas`, `NumPy`
* **Statistical Analysis**: `Statsmodels` (Augmented Dickey-Fuller Test, ARIMA processing)
* **Visualization**: `Matplotlib`
* **Model Diagnostics**: `Sklearn` (Evaluation metrics)

---

## 🚀 Analysis Workflow & Implementation

### 1. Data Ingestion
The dataset is fetched dynamically via raw file streams from the repository to avoid runtime storage dependency overheads:
```python
import pandas as pd

url = "[https://raw.githubusercontent.com/Yamini2005-go/Data-Analysis-Projects/main/Stock_data%20(1).xlsx?raw=true](https://raw.githubusercontent.com/Yamini2005-go/Data-Analysis-Projects/main/Stock_data%20(1).xlsx?raw=true)"
df = pd.read_excel(url)

---


### 📊 Project 7: Synthetic Financial Transactions & Fraud Detection

#### Description
This project focuses on analyzing customer financial transactions and detecting fraudulent activities using machine learning. The dataset contains 10,000 synthetic transaction records designed to simulate real-world payment behavior, risk metrics, and class imbalance in fraud detection.

#### Work Done
* **Data Preprocessing & Cleaning:** Cleaned and structured 10,000 transaction records, handling categorical encoding for payment channels, account types, and device interfaces.
* **Exploratory Data Analysis (EDA):** Analyzed user transaction distributions, spending limits across merchant categories, and device channel trends.
* **Risk & Fraud Evaluation:** Investigated transaction risk scores (`0.31` to `89.24`) relative to ground-truth fraud occurrences.
* **Class Imbalance Management:** Handled minority class modeling challenges given the highly imbalanced dataset (1.26% fraud rate).
* **Code & Pipeline:** Built modular scripts in `new_code.py` to streamline dataset loading, inspection, and baseline modeling.


---
# Project - 8
# City- and Season-Aware Multi-Pollutant Air Quality Assessment and Forecasting Framework for Indian Cities

An end-to-end pipeline that estimates daily air quality for 101 Indian cities, explains which pollutant drives it in each season, and forecasts next-day AQI, next-day AQI category and 3-day high-risk (AQI > 200) days.

> **Important:** The AQI here is a *six-pollutant estimated AQI* using the CPCB sub-index method. NH3 and Pb are unavailable, so it is **not the official CPCB AQI**. O3 and CO 8-hour values come from Open-Meteo/CAMS-based estimates, not ground-station readings. Cause explanations are rule-based suggestions, not source attribution.

## What it does
1. **Data validation** of 146,147 city-days (Aug 2022 – Jul 2026), plus hourly O3/CO retrieval to compute 8-hour maxima.
2. **Estimated AQI** (CPCB sub-index method), dominant pollutant, and a 101 × 4 City × Season summary.
3. **Rule-based explanations and advice** linking weather and pollutant patterns to possible causes.
4. **Leakage-safe features** (lags, rolling statistics, calendar, interactions), tested chronological split, train-only scaling.
5. **Models:** persistence baseline, Ridge / Logistic Regression, Random Forest, XGBoost, and 30-day sequence models (LSTM, GRU, 1D-CNN, CNN-LSTM, Bi-LSTM with attention).
6. **Evaluation:** block-bootstrap uncertainty, feature-group ablation, K-Means regimes, permutation/SHAP/occlusion explainability, high-risk alerts, case studies.

## Key findings (test period)
- Next-day AQI: the GRU reduced RMSE from 48.7 (persistence) to 43.8, a clear improvement; deep and classical models were statistically indistinguishable.
- 3-day high-risk warning: all learned models reached PR-AUC of about 0.91–0.92 vs 0.72 for persistence.
- Category classification: no model clearly beat persistence.
- The test period has no post-monsoon days, so seasonal conclusions are limited.

## Repository contents
- `aqi.ipynb` – the full 7-part pipeline (run Parts 1–7 in order)
- `figures/` – final figures
- `results/` – summary tables (model comparison, ablation, bootstrap, City × Season tables)

Large data files (raw hourly data, processed features, models) are not included; they are regenerated by running the notebook. [Add download link here if you host them.]

## How to run
1. Open `aqi.ipynb` in Google Colab (GPU runtime recommended for Part 6).
2. Run the first cell to mount Google Drive, then run Parts 1–7 in order.
3. Input: `AQI_Dataset_2022_2026_Clean.xlsx` [add source/link].

## Tech stack
Python, pandas, NumPy, scikit-learn, XGBoost, TensorFlow/Keras, SHAP, matplotlib. Seed 42 throughout.


-----

#Project - 9
# Stochastic Immuno-Queuing: CAR-T Cell Exhaustion and Tumour Suppression Thresholds

A seeded discrete-event simulation that models CAR-T cells attacking a growing tumour as a queueing system, and asks which bottleneck shifts the 30-day tumour-escape threshold the most: **receptor availability**, **CAR-T killing efficiency**, or **CAR-T speed alone**.

> All results are model-conditional and use synthetic inputs. The tipping point is model-conditional and should not be interpreted as a universal clinical threshold.

## Idea

- Each cancer cell is a **server** with a limited number of receptor slots.
- Each CAR-T cell is a **customer**: it arrives, travels to the tumour, waits in a FIFO queue, binds, attacks, then kills or returns to the queue (serial killing). It can abandon the queue or die naturally.
- The tumour grows logistically and supplies new servers.
- **N_c** = initial cancer-cell count at which P(tumour survives at day 30) = 0.50. Higher N_c means stronger tumour control.

## What is in the notebook

`CART_immuno_queuing.ipynb` (executed, with outputs):

1. **Discrete-event simulator**: priority-queue event calendar, 7 event types, 30-day horizon, exact cancer-cell balance check.
2. **Part A, Poisson arrivals**: 2,880 fifteen-minute intervals; Kruskal-Wallis, Mann-Whitney, chi-square tests; Poisson MLE with CI; goodness of fit.
3. **Part B, input validation**: 5,000 samples per input, moments, Spearman correlations, MLE / boundary-aware Triangular estimation, KS tests.
4. **Part C, scenario study**: 12 scenarios x 12 loads x 50 replicates plus supplemental and boundary runs (8,500 simulations in total), Wilson intervals, logistic-regression N_c with 300-resample bootstrap CI, log-load interpolation, "not identifiable" rule.
5. **Verification**: 12 automated checks plus a data audit.
6. **8 required figures**, an extra speed figure, and written interpretation, limitations and conclusion.

## Scenarios

| Strategy | Arms |
|---|---|
| Baseline | 3 slots, killing Tri(30, 75, 180) min, mean speed 8.96 um/min |
| Receptor availability | 1, 2, 3, 4, 5, 6 slots |
| Killing efficiency | slow (1.5x longer), baseline, fast (2x shorter) |
| CAR-T speed alone | slow (0.5x), fast (2x) |

## Headline results (this run)

| Scenario | N_c | vs baseline |
|---|---|---|
| Baseline | 1,433 (95% CI 1,412-1,453) | n/a |
| 1 slot | 36 | -97.5% |
| 2 slots | 445 | -69.0% |
| 4 slots | 3,356 | +134.2% |
| 5-6 slots, fast killing | not identifiable (no 0.5 crossing up to 20,000 cells) | n/a |
| Slow killing | 393 | -72.6% |
| Slow / fast speed | about 1,453 / 1,458 | +1.4% / +1.8% (within replicate noise) |

Receptor availability gives the largest identifiable shift. Killing efficiency also matters. Speed alone has no detectable effect, because it only changes a travel time of a few minutes against a 30-day horizon. The strongest arms saturate the endpoint, so they cannot be ranked against each other. The arms are one-factor-at-a-time steps of different sizes, so "which matters more" depends on step size.

## Repository layout

```
CART_immuno_queuing.ipynb
README.md
notebook_outputs/
  A_arrivals/              Part A tables and Figures 1-2
  B_inputs/                Part B tables and diagnostics
  C_baseline/              simulation_runs.csv, survival tables, Figures 3 and 7
  D_receptor_scenarios/    receptor arms, Figure 4
  E_killing_scenarios/     killing arms, Figure 5
  F_comparison/            final_tipping_point_summary.csv, evidence_register.csv, Figures 6 and 8
  G_verification/          verification_checks.csv, audit_checks.csv
  H_speed_scenarios/       speed arms
  run_record.json          package versions, runtime, SHA-256 of every output
```

## How to run

```bash
pip install numpy scipy pandas matplotlib jupyter
jupyter notebook CART_immuno_queuing.ipynb
```

The full sweep (8,500 runs) takes roughly 25-30 minutes on one CPU. The notebook loads `notebook_outputs/C_baseline/simulation_runs.csv` if it exists and only runs missing jobs. If you delete that file, it regenerates everything from scratch with the same seeds (seed rule: `seed_start + 1_000_000*r + N0`; Parts A and B use seed 777).

## Limitations

- Synthetic inputs; no distribution is fitted to real CAR-T data.
- One-factor-at-a-time design; interactions are not explored.
- Logistic-growth artifact near K = 20,000 (boundary runs are reported separately and excluded from the fit).
- No antigen escape or spatial structure.
- "Slots" are a proxy for effective binding accessibility, not a measured receptor count.
- Modelling choices not fixed by the brief (for example, a slot is held during the binding delay) are listed in the notebook.


