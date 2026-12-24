
# **FinSight: Finance Analytics Dashboard**

An interactive Power BI dashboard for monitoring financial transactions, customer behaviour, fees, taxes and transaction performance across customer segments and states.

![Overview dashboard](images/dashboard_overview.png

*Screenshot filtered to 2025, Business Owner, Bank Charges.*

## **Business Problem**

A financial organization needs one place to track transaction growth, monthly trends, successful and failed transactions, segment and state performance, and year-on-year changes.

## **Key Performance Indicators**

| KPI | Description |
|---|---|
| Total Amount | Total transaction amount processed |
| Total Transactions | Number of transactions |
| Average Transaction Value | Average amount per transaction |
| Total Fees | Fees collected |
| Total Tax | Tax generated |

Each KPI card shows the change against the previous year.

## **Dashboard Features**

- Monthly transaction amount trend
- Amount by transaction status, customer segment, state and gender
- Transaction type matrix with amount, fees, tax and count
- Slicers for Year, Dynamic Metric, Occupation and Category
- Transactions page for record-level detail

## **Key Insights**

All data from January 2023 to April 2026, duplicates removed, all statuses included.

- Retail customers account for about 54% of transaction amount.
- Maharashtra is the largest state (15%), followed by Karnataka and Gujarat.
- Loan EMI (29%) and Transfer (27%) lead by transaction type.
- About 85% of the amount is from successful transactions; 10% failed and 4% is pending.
- Amount rose about 1.4% from 2024 to 2025.

## **Dataset**

| File | Contents |
|---|---|
| `finance_transactions.csv` | About 50,000 transactions |
| `customers.csv` | 5,000 customers |

See the [data dictionary](docs/data_dictionary.md) and [data quality notes](docs/data_quality.md).

## **Tools Used**

- Power BI
- DAX
- Python (pandas)

## **Project Structure**

```
finsight-finance-analytics/
├── data/raw/      source CSV files
├── scripts/       data cleaning and KPI checks
├── powerbi/       DAX measures and build guide
├── docs/          requirements and data notes
├── images/        dashboard screenshot
├── requirements.txt
└── README.md
```

## **How to Run**

```bash
pip install -r requirements.txt
python scripts/clean_data.py
python scripts/validate_kpis.py
```

# Author
# ***Swarup Bhosale***

Then follow the [Power BI build guide](powerbi/README.md).
