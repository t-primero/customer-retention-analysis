# Customer Retention Analysis: UK Online Retailer

Which customers come back, and who is worth winning back? An analysis of about
1 million rows of real transactions (Dec 2009 – Dec 2011) using SQL and Python.

## Key Findings

*In progress*

- **[Finding in one sentence].** [The number that supports it.]

**Recommendation:** [What the business should do, and roughly what it's worth.]

![Monthly retention chart](images/retention.png)

## Business Questions

1. **Retention:** After their first purchase, how many customers return in each following month?
2. **Segments:** Which customers are most valuable, and which are worth winning back?
3. **First order size:** Do customers with a large first order return more often than those with a small one?

## Approach

- **SQL (DuckDB):** data checks, cleaning, retention, and segments
- **Python (pandas, SciPy, seaborn):** statistical testing and charts

## Data Cleaning Decisions

| Issue | Rows affected | What I did and why |
|---|---|---|
| Missing customer ID | | |
| Cancelled orders | | |
| Duplicate rows | | |

## Limitations

- [What this data can't tell you]

## How to Run

1. Download [Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii) and place it in `data/`
2. Run `pip install -r requirements.txt`
3. Open `analysis.ipynb` and choose Run All
