# StayPredict — Hotel Booking Cancellation Prediction

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![Status](https://img.shields.io/badge/Status-In%20Development-orange)

**Author:** Beyzanur Köroğlu
**Project Type:** Individual Data Science & Machine Learning Capstone
**Program:** Workintech Data Scientist

## 1. Project Overview

StayPredict is a machine learning project designed to estimate hotel booking cancellation probabilities using historical reservation data.

The project aims to develop an end-to-end decision support system that helps hotel managers identify high-risk reservations and improve operational planning.

The final solution will include an interactive Streamlit application for reservation-level risk assessment.

## 2. Business Problem

Hotel booking cancellations create uncertainty in revenue forecasting, room availability, and operational planning.

Understanding cancellation patterns can help hotel managers make more informed decisions about reservation management and customer communication.

The project investigates the following business questions.

- Which reservation characteristics are associated with higher cancellation risk?
- How does booking lead time relate to cancellation behavior?
- How do cancellation patterns differ between hotel types?
- Which customer and market segments exhibit higher cancellation rates?
- How accurately can cancellation risk be estimated at booking time?

## 3. Dataset Overview

The project uses the Hotel Booking Demand dataset.

| Property | Value |
|---|---|
| Total Records | 119,390 |
| Total Variables | 32 |
| Hotel Types | City Hotel, Resort Hotel |
| Target Variable | `is_canceled` |
| Problem Type | Binary Classification |
| Canceled Reservations | 44,224 |
| Non-Canceled Reservations | 75,166 |
| Overall Cancellation Rate | 37.04% |

### Target Variable

| Value | Description |
|---|---|
| 0 | Reservation was not canceled |
| 1 | Reservation was canceled or recorded as a no-show |

## 4. Exploratory Data Analysis

The exploratory analysis currently covers the following areas.

- Dataset structure and variable definitions
- Missing value investigation
- Duplicate record analysis
- Numerical outlier detection
- Average Daily Rate (ADR) anomaly investigation
- Guest and accommodation consistency checks
- Extreme guest counts and extended stays
- Booking lead time and cancellation behavior

The original dataset is preserved throughout exploratory analysis.

[Explore the EDA Notebook](notebooks/01_eda.ipynb)

[View Analysis Reports](reports/)

[View Visualizations](reports/figures/)

## 5. Key Findings

### Booking Lead Time and Cancellation Behavior

Observed cancellation rates increase across the displayed booking lead time intervals.

| Booking Lead Time | Cancellation Rate |
|---|---:|
| Same-day | 6.78% |
| 1–7 days | 10.98% |
| 8–14 days | 22.00% |
| 15–30 days | 31.31% |
| 31–60 days | 36.38% |
| 61–90 days | 39.47% |
| 91–180 days | 44.71% |
| 181–365 days | 55.45% |
| Over 365 days | 67.66% |

Reservations made more than one year in advance exhibit an observed cancellation rate approximately 9.98 times that of same-day reservations.

![Booking Lead Time and Cancellation Behavior](reports/figures/11_lead_time_cancellation_analysis.png)

These findings are descriptive. Market segment composition and other booking characteristics may contribute to the observed differences.

### Data Quality Findings

| Finding | Records |
|---|---:|
| Exact duplicate rows beyond the first occurrence | 31,994 |
| Zero ADR | 1,959 |
| Negative ADR | 1 |
| Zero registered guests | 180 |
| Zero accommodation nights | 715 |
| Lead time exceeding 365 days | 3,148 |

The review conditions may overlap.

Data treatment decisions will consider business context, data validity, and potential effects on predictive performance.

## 6. Machine Learning Strategy

The planned machine learning workflow includes the following steps.

- Prediction-time feature availability assessment
- Data leakage prevention
- Feature engineering
- Preprocessing pipelines
- Baseline model development
- Classification model comparison
- Hyperparameter optimization
- Probability calibration assessment
- Model explainability

### Validation Strategy

Temporal validation will be evaluated to simulate predictions on future bookings.

The validation design will also consider repeated booking patterns, group overlap, and the availability of cancellation outcomes at training time.

Preprocessing parameters will be fitted exclusively on training data.

Reservation outcome variables, including `reservation_status` and `reservation_status_date`, will be excluded from predictive features.

### Evaluation Metrics

- Precision
- Recall
- F1-Score
- ROC-AUC
- PR-AUC
- Confusion Matrix
- Brier Score
- Calibration Curves

## 7. Technology Stack

| Category | Technologies |
|---|---|
| Programming | Python |
| Data Analysis | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn (planned) |
| Application | Streamlit (planned) |
| Testing | Pytest (planned) |
| Development | VS Code, Jupyter Notebook, WSL Ubuntu |
| Version Control | Git, GitHub |

## 8. Project Structure

```text
staypredict/
├── app/                    # Streamlit application
├── data/
│   ├── raw/                # Original dataset
│   └── processed/          # Processed datasets
├── models/                 # Trained model artifacts
├── notebooks/
│   └── 01_eda.ipynb        # Exploratory data analysis
├── reports/
│   └── figures/            # Saved visualizations
├── src/                    # Reusable Python modules
├── tests/                  # Automated tests
├── .gitignore
├── requirements.txt
└── README.md
```

Raw datasets, processed datasets, local environments, and selected model artifacts are excluded from version control.

## 9. Installation

### Clone the Repository

```bash
git clone https://github.com/beyzanurrkoroglu-blip/staypredict.git
cd staypredict
```

### Create a Virtual Environment

Use Python 3.12 on WSL Ubuntu.

```bash
python3.12 -m venv .venv
source .venv/bin/activate
```

### Install Dependencies

```bash
python -m pip install -r requirements.txt
python -m pip check
```

### Prepare the Dataset

Create the required data directories.

```bash
mkdir -p data/raw data/processed
```

Place the original dataset at the following location.

```text
data/raw/hotel_bookings.csv
```

### Run the Exploratory Analysis

Open the project in VS Code.

```bash
code .
```

Select `.venv/bin/python` as the Python interpreter and notebook kernel.

Open `notebooks/01_eda.ipynb` and execute the cells sequentially.

## 10. Project Progress

| Stage | Status |
|---|---|
| Project Setup | Completed |
| Data Understanding | Completed |
| Missing Value Analysis | Completed |
| Duplicate Record Analysis | Completed |
| Outlier and Consistency Analysis | In Progress |
| Target Variable Analysis | Planned |
| Feature Engineering | Planned |
| Preprocessing Pipeline | Planned |
| Model Development | Planned |
| Model Evaluation | Planned |
| Model Explainability | Planned |
| Streamlit Application | Planned |
| Automated Testing | Planned |
| Final Presentation | Planned |

## 11. Expected Application Features

The planned Streamlit application will allow users to enter reservation details and receive an estimated cancellation risk.

Planned features include:

- Interactive reservation input form
- Cancellation probability estimation
- Risk classification
- Prediction explanations
- Reservation-level decision support
- Suggested follow-up actions

Risk thresholds and recommendations will be evaluated during model development.

## 12. Author

**Beyzanur Köroğlu**

Workintech Data Scientist — Individual Capstone Project
