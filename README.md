# Time Series Forecasting — Sales Demand Prediction Portfolio
## End-to-End Forecasting Pipeline with Experiment Tracking & Model Artifacts

![Time Series](https://img.shields.io/badge/Time%20Series-Forecasting-blue)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Regression%20%7C%20Forecasting-green)
![MLOps](https://img.shields.io/badge/MLOps-W%26B%20%7C%20Artifacts-orange)


---

**Author:** Tirumala Teja Yegineni  
 

---

## 📌 Overview

This repository demonstrates an **end-to-end time series forecasting workflow** for **sales demand prediction**, covering the **complete ML lifecycle**:

- Raw data ingestion
- Train/validation splits
- Model training and evaluation
- Best-model selection
- Experiment tracking with **Weights & Biases (W&B)**
- Model artifact persistence

The project emphasizes **real-world forecasting practices**, not just model fitting.

---

## 📂 Repository Structure

```
Time_series_forecasting-main/
│
├── raw_sales_data.csv                    # Original raw sales data
├── data_ingestion.ipynb                  # Data cleaning & preprocessing
├── train.csv                             # Training split
├── validation.csv                        # Validation split
├── best_model_bundle.pth                 # Best trained model artifact
│
├── artifacts/
│   ├── raw-sales-data-v0/
│   └── processed-sales-data-v0/          # Versioned processed datasets
│
├── wandb/                                # Weights & Biases experiment logs
│   ├── run-*/                            # Metrics, configs, summaries
```

---

# 🧪 Project Components 

---

## 1️⃣ Data Ingestion & Preprocessing

**Notebook:** `data_ingestion.ipynb`

### Objective
Prepare raw time series data for forecasting.

### Work Performed
- Loaded raw sales data
- Handled missing values and inconsistencies
- Created clean train/validation splits
- Persisted processed datasets as versioned artifacts

### Concepts Demonstrated
- Time series data cleaning
- Train/validation splitting for temporal data
- Data versioning for reproducibility

---

## 2️⃣ Dataset Versioning & Artifacts

**Directory:** `artifacts/`

### Objective
Ensure reproducibility of datasets across experiments.

### Work Performed
- Stored raw and processed datasets with versioning
- Enabled rollback and comparison between dataset versions

### Concepts Demonstrated
- Artifact-based data management
- Reproducible data pipelines
- MLOps best practices

---

## 3️⃣ Model Training & Selection

**Artifact:** `best_model_bundle.pth`

### Objective
Train multiple forecasting models and select the best-performing one.

### Work Performed
- Trained forecasting models on training data
- Evaluated performance on validation set
- Selected and saved the best model artifact

### Concepts Demonstrated
- Model evaluation for time series
- Validation-based model selection
- Model persistence

---

## 4️⃣ Experiment Tracking with Weights & Biases

**Directory:** `wandb/`

### Objective
Track experiments, metrics, and configurations.

### Work Performed
- Logged training runs to **Weights & Biases**
- Tracked:
  - Hyperparameters
  - Loss/forecasting metrics
  - Model configurations
- Compared multiple runs visually

### Concepts Demonstrated
- Experiment tracking
- Model comparison
- ML experiment reproducibility

 
“How do you track and compare time series experiments?”

---

## 🧠 Key Time Series Concepts Demonstrated

- Temporal train/validation splits
- Forecasting vs standard regression
- Handling sequential dependencies
- Model evaluation on future data
- Experiment tracking for reproducibility

---

## ⚙️ How to Run Locally

```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS/Linux
source .venv/bin/activate

pip install pandas numpy matplotlib scikit-learn torch wandb jupyterlab
```

Run preprocessing:
```bash
jupyter lab
# Open data_ingestion.ipynb and run all cells
```

---

## 🧾 Points 

- Built an **end-to-end time series forecasting pipeline** for sales demand prediction, covering data ingestion, preprocessing, training, and validation.  
- Implemented **temporal train/validation splits** to ensure realistic evaluation of forecasting models.  
- Tracked experiments and compared forecasting runs using **Weights & Biases (W&B)** for metrics, configurations, and artifacts.  
- Versioned raw and processed datasets as **artifacts** to ensure reproducibility and experiment traceability.  
- Persisted the **best-performing forecasting model** as a reusable model artifact for downstream deployment.

---

## 🧠 I Points

- “Time series evaluation is different from standard ML due to temporal dependencies.”
- “I use W&B to compare forecasting runs and select models objectively.”
- “This project shows my understanding of reproducible forecasting workflows.”

---

## 👤 Author

**Tirumala Teja Yegineni**  
GitHub: https://github.com/TIRUMALA9999
