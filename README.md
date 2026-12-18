# 🛰️ Satellite Health Monitoring System

A Machine Learning-based satellite telemetry monitoring system that analyzes telemetry data and identifies unusual patterns using **AdaBoost** and **Isolation Forest** algorithms.

The project includes data preprocessing, feature extraction, model training, anomaly detection, performance evaluation, and an interactive Streamlit dashboard for visualizing satellite telemetry analysis.

> **Note:** This project performs offline analysis using the OPSSAT-AD dataset. It does not connect to a live satellite or diagnose actual hardware faults. Anomaly predictions are indicators that require further investigation.

## 🚀 Key Features

- **Telemetry Data Analysis:** Explore and analyze satellite telemetry datasets.
- **Data Preprocessing:** Clean, validate, and prepare telemetry data for machine learning.
- **Feature Extraction:** Extract statistical and signal-based features from telemetry segments.
- **Anomaly Detection:** Identify unusual telemetry patterns using AdaBoost and Isolation Forest.
- **Model Evaluation:** Compare models using accuracy, precision, recall, F1-score, and ROC-AUC.
- **Interactive Dashboard:** Visualize model predictions, anomaly distributions, and performance metrics.
- **Data Visualization:** Generate charts for feature distributions, confusion matrices, and channel-wise anomalies.
- **Prediction Reports:** View and download telemetry anomaly prediction results.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical computations |
| Scikit-learn | Machine learning algorithms and evaluation |
| PyOD | Isolation Forest anomaly detection |
| SciPy | Statistical analysis and signal processing |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Streamlit | Interactive dashboard |
| Joblib | Saving and loading trained models |

## 🤖 Machine Learning Models

### 1. AdaBoost Classifier

AdaBoost is a supervised machine learning algorithm used to classify telemetry segments as normal or anomalous based on labelled training data.

### 2. Isolation Forest

Isolation Forest is an unsupervised anomaly detection algorithm that identifies unusual telemetry patterns by isolating observations that differ from normal data.

Both models are used to compare anomaly detection results and identify telemetry segments that may require further investigation.

## 📊 Telemetry Feature Extraction

The system extracts eight features from satellite telemetry segments:

1. Mean
2. Variance
3. Standard Deviation
4. Kurtosis
5. Skewness
6. Number of Peaks
7. Variance of First Differences
8. Segment Duration

These features help represent the statistical characteristics and variations of telemetry signals.

## 📁 Project Structure

```text
Satellite-Health-Monitoring-System/
│
├── dashboard/
│   ├── app.py
│   ├── backup_app.py
│   └── backup_before_raw_upload.py
│
├── data/
│   └── raw/
│       ├── dataset.csv
│       └── segments.csv
│
├── models/
│   ├── adaboost_model.joblib
│   ├── isolation_forest_model.joblib
│   ├── scaler.joblib
│   │
│   └── 8_features/
│       ├── adaboost_8_features.joblib
│       ├── isolation_forest_8_features.joblib
│       ├── scaler_8_features.joblib
│       ├── imputer_8_features.joblib
│       ├── feature_list.json
│       ├── feature_importance_8_features.csv
│       ├── model_metrics_8_features.csv
│       └── test_predictions_8_features.csv
│
├── results/
│   ├── anomalies_by_channel.png
│   ├── anomaly_distribution.png
│   ├── confusion_matrices.png
│   ├── feature_distributions.png
│   ├── feature_summary.csv
│   ├── model_comparison.png
│   ├── model_metrics.csv
│   ├── split_distribution.png
│   └── test_predictions.csv
│
├── sample_data/
│   └── sample_telemetry.csv
│
├── src/
│   ├── explore_data.py
│   ├── prepare_data.py
│   ├── telemetry_preprocessing.py
│   ├── train_model.py
│   ├── evaluate_models.py
│   └── visualize_data.py
│
├── .gitignore
└── README.md
```

## ⚙️ Installation and Setup

### Prerequisites

- Python 3.10 or later
- pip package manager
- Visual Studio Code (recommended)

### Step 1: Clone the Repository

```bash
git clone https://github.com/SravyaGeddam/Satellite-Health-Monitoring-System.git
```

### Step 2: Navigate to the Project Directory

```bash
cd Satellite-Health-Monitoring-System
```

### Step 3: Create a Virtual Environment

```bash
python -m venv .venv
```

Activate the environment.

**Windows:**

```powershell
.venv\Scripts\Activate.ps1
```

**Linux/macOS:**

```bash
source .venv/bin/activate
```

### Step 4: Install Dependencies

```bash
pip install numpy pandas scipy matplotlib seaborn scikit-learn streamlit joblib pyod
```

## ▶️ Running the Application

Launch the interactive Streamlit dashboard from the project root directory:

```bash
streamlit run dashboard/app.py
```

The dashboard provides:

- Satellite telemetry overview
- Model detection summaries
- Model performance comparisons
- Anomaly distribution visualizations
- Feature importance analysis
- Telemetry prediction and anomaly reports
- Downloadable prediction results

The dashboard uses the included dataset and trained model artifacts.

## 🔬 Running Individual Scripts

Execute the following commands from the project root directory.

**1. Explore the Dataset**

```bash
python src/explore_data.py
```

**2. Prepare the Dataset**

```bash
python src/prepare_data.py
```

**3. Visualize Telemetry Data**

```bash
python src/visualize_data.py
```

**4. Train Machine Learning Models**

```bash
python src/train_model.py
```

**5. Evaluate Model Performance**

```bash
python src/evaluate_models.py
```

The training and evaluation scripts generate model artifacts, prediction files, metrics, and visualizations in their respective directories.

## 📈 Results and Performance Analysis

The project includes visualizations and evaluation outputs such as:

- Model comparison charts
- Confusion matrices
- Anomaly distribution graphs
- Feature distribution plots
- Channel-wise anomaly analysis
- Feature importance reports
- Test prediction results

These outputs help compare the performance of the two anomaly detection approaches.

## 📂 Dataset

This project uses the **OPSSAT-AD satellite anomaly detection dataset**.

The repository contains:
- Processed telemetry feature data
- Raw telemetry segment data
- Sample telemetry data
- Model predictions and evaluation outputs

## 🎯 Project Objective

The main objective is to explore how machine learning techniques can be applied to satellite telemetry data to identify unusual patterns and support satellite health monitoring.

By combining supervised and unsupervised anomaly detection approaches, the system provides multiple perspectives for analyzing telemetry behavior.

## ⚠️ Limitations

- The project uses stored telemetry datasets rather than a live satellite connection.
- Model predictions do not confirm actual spacecraft hardware failures.
- Results depend on the quality and characteristics of the available dataset.
- Anomaly alerts should be reviewed before drawing engineering conclusions.

## 👩‍💻 Author

**Sravya Geddam**

Computer Science Engineering

## 🔗 GitHub Repository

[Satellite Health Monitoring System](https://github.com/SravyaGeddam/Satellite-Health-Monitoring-System)
