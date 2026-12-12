# 🏦 Banking & Loan Portfolio Risk & NPA Tracker (Excel MIS & Analytics)

An end-to-end **Microsoft Excel Data Analytics & MIS Reporting** project designed to monitor retail and commercial loan portfolios, evaluate EMI collection efficiency, classify delinquency buckets (SMA & NPA), and identify high-risk borrower accounts across 7 regional branches in Madhya Pradesh.
##DATASETS
<a href="https://github.com/vivekdevda700-dev/Excel_Project_Bank_Loan/blob/main/Banking_Loan_Portfolio_Risk_NPA_Datasetss.xlsx">Datasets Views</a>

---

## 📊 Key Portfolio Highlights (As of Dec 2026)
* **Total Active Loans Analyzed:** 550 unique accounts (cleaned from 558 raw records)
* **Total Loan Portfolio Value:** ₹69.11 Crore (`₹69,10,81,000`)
* **Total EMI Due:** ₹1.49 Crore (`₹1,48,53,271`)
* **Total EMI Collected:** ₹1.05 Crore (`₹1,05,30,724`)
* **Overall Collection Efficiency:** `70.90%`
* **Total NPA Accounts (90+ DPD):** 24 loans
* **High-Risk Accounts Flagged:** 32 accounts (`CIBIL < 650` & `DPD > 30`)
##DASHBOARD
  <a href="https://github.com/vivekdevda700-dev/Excel_Project_Bank_Loan/blob/main/Dashboard%20Excel.png">Dashboard Views</a>
  
---

## 🗂️ Workbook Structure & Sheets
1. **`Raw_Loan_Data`**: Transactional dataset containing 550 cleaned loan records with fields such as Loan ID, Customer Name, Branch, Loan Type, Employment Type, Disbursement Date, Loan Amount, Interest Rate, Tenure, Monthly EMI, CIBIL Score, Due Date, and automated risk/status formulas.
2. **`Branch_Master`**: Reference lookup table mapping all 7 branches (*Indore - Vijay Nagar, Indore - Palasia, Indore - Bhawarkua, Bhopal - MP Nagar, Ujjain - Freeganj, Mandsaur - Main, Ratlam - Station Road*) to their respective Regions, Branch Managers, Monthly Collection Targets, and NPA Thresholds.
3. **`MIS Summary`**: Executive KPI summary tracking Total Portfolio, EMI Due vs. Collected, Collection Efficiency %, NPA count, and High-Risk accounts.
4. **`Pivot_Analysis`**: Multi-dimensional aggregations breaking down:
   * Branch-wise Loan Disbursement vs. Paid Amount
   * Product-wise Portfolio Mix (*Home Loan, Business Loan, Auto Loan, Personal Loan, Two-Wheeler Loan*)
   * Delinquency Distribution (*On-Time: 307 | SMA-0: 126 | SMA-1: 54 | SMA-2: 39 | NPA: 24*)
5. **`Dashboard`**: Interactive management dashboard featuring Pivot Charts, Combo Charts (Disbursement vs. Collection %), and dynamic Slicers (*Branch, Loan Type, DPD Bucket*).
6. **`Project_Steps_&_Formulas`**: Step-by-step documentation of the data cleaning process, business logic, and Excel formulas implemented.

---

## 🛠️ Excel Skills & Formulas Used
* **Data Cleaning & Standardization:** `Remove Duplicates`, `TRIM()`, `PROPER()`
* **Data Modeling & Lookups:** `XLOOKUP()`, `INDEX-MATCH`
* **Risk & Delinquency Logic:** `IFS()`, `IF()`, `AND()` for banking-standard SMA-0 (`0–30 DPD`), SMA-1 (`31–60 DPD`), SMA-2 (`61–90 DPD`), and NPA (`90+ DPD`) classification
* **MIS Aggregation:** `SUMIFS()`, `COUNTIFS()`
* **Interactive Visualization:** Pivot Tables, Pivot Charts, Combo Charts, and Multi-Attribute Slicers

---

## 💡 Key Business Insights
* **Top Performing Branch:** *Indore - Vijay Nagar* holds the largest loan book (`₹15.67 Cr`), followed by *Indore - Bhawarkua* (`₹12.17 Cr`) and *Indore - Palasia* (`₹11.83 Cr`).
* **Portfolio Concentration:** *Home Loans* account for over half of the total portfolio (`₹37.87 Cr`), followed by *Business Loans* (`₹12.07 Cr`) and *Auto Loans* (`₹11.36 Cr`).
* **Early Warning Indicators:** Alongside 24 confirmed NPA accounts, 93 accounts fall under SMA-1 and SMA-2 buckets, requiring proactive follow-ups to prevent slippage into NPA.

---

## 🚀 How to Use
1. Download `Banking_Loan_Portfolio_Risk_NPA_Datasetss.xlsx` from this repository.
2. Open it in **Microsoft Excel (2021 / 365)** to ensure full compatibility with `XLOOKUP` and `IFS` functions.
3. Navigate to the **`Dashboard`** tab and use the interactive **Slicers** to filter metrics by Branch, Loan Product, or DPD Bucket.
