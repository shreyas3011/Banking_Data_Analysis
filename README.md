# Banking Client Segmentation & Risk Analytics

An end-to-end analysis of banking client data using Python, SQL and Power BI.

## Objective

Understand the bank's clients, their income, deposits, loans, risk and product use, to support segmentation, cross-selling and risk monitoring.

## Tools

Python (Pandas, NumPy, scikit-learn, Matplotlib, Seaborn), SQL, Jupyter Notebook, Power BI, DAX

## Dataset

| File | Rows | Columns |
|---|---|---|
| `Banking_raw.csv` | 3,030 | 25 |
| `Banking_cleaned.csv` | 2,940 | 43 |

## Workflow

1. **Cleaning:** standardized columns, dates, numbers and categories; removed duplicate client IDs; handled missing values; checked outliers.
2. **Feature engineering:** tenure, total deposits, total liabilities, debt-to-income, credit balance per card and client groups.
3. **SQL analysis:** 65 queries across 8 business areas.
4. **EDA:** segment, correlation and outlier analysis.
5. **Dashboard:** interactive Power BI report with DAX measures and slicers.

## Client Segmentation

| Segment | Groups |
|---|---|
| Age | 18–30, 30–40, 40–50, 50–60, 60+ |
| Income | Low, Medium, High, Very High (quartiles) |
| Tenure | 0–2, 2–5, 5–10, 10+ years |
| Profile | Nationality, occupation |
| Banking | Loyalty tier, fee structure |

## SQL Modules

Customer Overview, Income, Risk, Debt & Credit, Product Holdings & Cross-Sell, Tenure & Loyalty, Wealth & Assets, Advanced Business Insights

## Dashboard Pages

Home, Loan Analysis, Deposit Analysis, Summary, Drill Through

## Project Structure

```
├── Banking_raw.csv
├── Banking_cleaned.csv
├── Banking.xlsx
├── preprocessing.ipynb
├── EDA.ipynb
├── build_eda_notebook.py
├── SQL_data_analysis/
└── Banking Dashboard.pbix
```

## How to Run

1. Install the libraries:
   ```
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```
2. In `preprocessing.ipynb`, update the input and output file paths to your folder.
3. Run `preprocessing.ipynb`, then `EDA.ipynb`.
4. For SQL, import the cleaned data into a `customer` table in MySQL. Some queries use `Total_Balance`, `Total_Products_Held`, `Age_Band` and `Debt_to_Income_Ratio`, so create or rename these columns first.
5. Open `Banking Dashboard.pbix` in Power BI Desktop.

## Results

_To be added._

## Author

Shreyas Mahangade · [Portfolio](https://portfolio-shreyasm.vercel.app)
