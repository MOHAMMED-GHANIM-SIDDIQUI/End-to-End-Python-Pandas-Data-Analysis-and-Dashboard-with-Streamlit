<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MOHAMMED-GHANIM-SIDDIQUI/MOHAMMED-GHANIM-SIDDIQUI/main/assets/pandas-dark.svg"><img src="https://raw.githubusercontent.com/MOHAMMED-GHANIM-SIDDIQUI/MOHAMMED-GHANIM-SIDDIQUI/main/assets/pandas-light.svg" width="100%" alt="Pandas Dashboard. Data analysis with pandas and Streamlit."></picture>

# Customer Churn Analysis with pandas and Streamlit

An analysis notebook and a Streamlit dashboard for a customer churn dataset. The dashboard shows the churn rate, total spend, support calls and average tenure, with charts by age, gender, subscription type and contract length.

## How it works

```mermaid
flowchart LR
    A["Built-in CSV or uploaded CSV"] --> B["Schema validation"]
    B --> C["Pandas analytics layer"]
    C --> D["KPI calculations"]
    C --> E["Matplotlib charts"]
    D --> F["Streamlit dashboard"]
    E --> F
```

## Setup

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
streamlit run dashboard.py
```

The dashboard opens with the included dataset. You can also upload a CSV with these columns:

```text
CustomerID, Age, Gender, Tenure, Usage Frequency, Support Calls,
Payment Delay, Subscription Type, Contract Length, Total Spend,
Last Interaction, Churn
```

To run the tests, set `PYTHONPATH=src` and run `pytest -q`.

## Project structure

```text
End-to-End-Python-Pandas-Data-Analysis-and-Dashboard-with-Streamlit/
|-- dashboard.py              # Streamlit entrypoint
|-- requirements.txt
|-- README.md
|-- .gitignore
|-- data/
|   `-- churn_dataset.csv
|-- notebooks/
|   `-- exploratory_analysis.ipynb
|-- src/
|   `-- churn_dashboard/
|       |-- app.py            # UI orchestration
|       |-- analytics.py      # KPI and insight calculations
|       `-- schema.py         # required-column validation
|-- tests/
|   `-- test_analytics.py
`-- .github/workflows/ci.yml
```

## Note

This is an entry-level analytics project. The "future insight" figures are simple calculations and not predictions from a model.
