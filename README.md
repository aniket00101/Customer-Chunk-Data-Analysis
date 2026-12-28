# Customer Churn Analysis

An exploratory data analysis (EDA) of customer churn, looking at which customer attributes and services are associated with customers leaving.

## Dataset

The notebook reads `Customer-Churn.csv`, which has 7,043 customers and 21 columns.

| Group | Columns |
|---|---|
| Identifier | `customerID` |
| Demographics | `gender`, `SeniorCitizen`, `Partner`, `Dependents` |
| Services | `PhoneService`, `MultipleLines`, `InternetService`, `OnlineSecurity`, `OnlineBackup`, `DeviceProtection`, `TechSupport`, `StreamingTV`, `StreamingMovies` |
| Account | `tenure`, `Contract`, `PaperlessBilling`, `PaymentMethod`, `MonthlyCharges`, `TotalCharges` |
| Target | `Churn` |

## Data preparation

- Checked for missing values and duplicate customer IDs (none found).
- Replaced blank `TotalCharges` values with `0` and converted the column to float.
- Converted `SeniorCitizen` from `0`/`1` to `no`/`yes`.

## Key findings

Overall, **1,869 of 7,043 customers (26.5%) churned**. Rates marked "about" are estimated from the charts.

- **Contract:** month-to-month customers churn far more (about 43%) than those on one-year (about 11%) or two-year (about 3%) contracts.
- **Tenure:** churn is heavily concentrated in the first few months.
- **Payment method:** electronic check users churn at 45.3%, compared with 15–19% for other methods.
- **Internet service:** fiber optic customers churn more (about 42%) than DSL customers (about 19%).
- **Support services:** customers without online security or tech support churn at about 42%, compared with about 15% for those who have them.
- **Senior citizens:** they churn at a higher rate (about 42%) than other customers (about 24%).
- **Gender:** churn is nearly identical for male and female customers.

These are associations from one-variable comparisons and do not show that any factor causes churn.

## Getting started

### Requirements

- Python 3
- Jupyter Notebook or JupyterLab
- NumPy, pandas, Matplotlib, Seaborn

### Run

1. Install the dependencies:
   ```bash
   pip install numpy pandas matplotlib seaborn notebook
   ```
2. Place `Customer-Churn.csv` in the same folder as the notebook.
3. Open the notebook and run all cells:
   ```bash
   jupyter notebook customerChurn.ipynb
   ```

## Project structure

```
.
├── customerChurn.ipynb   # Analysis and visualizations
├── Customer-Churn.csv    # Input data
└── README.md
```

## Possible next steps

- Compare `MonthlyCharges` and `TotalCharges` between churned and retained customers.
- Examine `Partner`, `Dependents` and `PaperlessBilling`.
- Build and evaluate a churn prediction model.
