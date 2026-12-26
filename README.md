![Telecom Churn Analytics cover](cover.png)

# Telecom Churn Analytics — Power BI + Python ML

A complete churn analysis project for a telecom company: a realistic dataset, a Power BI dashboard plan, and a machine-learning model that predicts which customers are likely to leave.

## What This Project Does

- Creates a **realistic telecom dataset**: 5,000 customers, about 133k rows across 7 tables.
- Builds a **Power BI dashboard** (star schema, DAX measures, Power Query steps) across 5 pages.
- Trains a **Random Forest** model to predict churn and explain the top churn drivers.
- Includes a **static HTML dashboard preview** so you can see the result without Power BI.

## Results

| Metric | Score |
| --- | --- |
| Accuracy | 71.3% |
| ROC AUC | 0.779 |
| Precision | 70.8% |
| Recall | 56.4% |
| F1 score | 62.8% |

Model: Random Forest (200 trees, max depth 14) on 4,000 training rows and 1,000 test rows.

Top churn drivers: bill amount, monthly charge, usage, tenure, and network downtime.

![Dashboard preview](docs/screenshots/dashboard-preview.png)

## Quick Start (Windows)

Double-click **`run.bat`** to install the libraries and rebuild everything. Or run the steps by hand:

```bat
py -m venv venv
.\venv\Scripts\activate
pip install -r requirements.txt
py make_dataset.py
py build_analysis_ml.py
py ml\predict.py
```

Then:

- Open `dashboard_preview/index.html` in your browser to see the dashboard preview.
- Charts are saved in `analysis/charts/`.
- Model scores are saved in `ml/metrics.json`.

## Power BI Dashboard (about 10 minutes)

1. Open Power BI Desktop → **Get Data** → load the 7 CSV files from `data/`.
2. Check the column types with `powerbi/PowerQuery_M.m`.
3. Create the relationships shown in `powerbi/data_model_and_dashboard.md`.
4. Paste the measures from `powerbi/DAX_measures.dax`.
5. Build the 5 pages: Overview, Customer, Usage, Support, and Prediction.
6. For the Prediction page, run `py ml/predict.py --input data/new_customers.csv --output data/predictions.csv`, then load `predictions.csv`.

No `.pbix` file is committed (it is a binary file). You can rebuild the report from the CSVs and the DAX file in a few minutes.

## Project Structure

```text
data/                 7 CSV tables + data dictionary + predictions
powerbi/              DAX measures, Power Query M, dashboard plan
ml/                   model.pkl, metrics.json, predict.py
analysis/charts/      13 analysis charts + summary.json
dashboard_preview/    static HTML preview of the dashboard
docs/                 simple guide (PDF) + references
make_dataset.py       builds the dataset
build_analysis_ml.py  builds the charts and the ML model
```

## Data Model

A star schema keeps Power BI fast: one central churn table connected to customer, subscription, usage, billing, support, and network tables. Churn logic is realistic — month-to-month contracts, electronic checks, fiber outages, late payments, and low satisfaction all raise churn risk.

## References

- Power BI, pandas, and scikit-learn documentation links are in `docs/references.md`.
- The full step-by-step guide is in `docs/Telecom_Churn_Simple_Guide.pdf`.

## License

MIT — see [LICENSE](LICENSE).
