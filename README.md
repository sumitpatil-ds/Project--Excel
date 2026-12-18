# Project--Excel

# Credit Card Delinquency & Repayment Behaviour Analysis

An end-to-end banking analytics project that studies historical credit card repayment behaviour and its relationship with next-month default, using **Python** for data cleaning and analysis and **Power BI** for interactive dashboards.

> **Note:** This is a historical analytical project. It is **not** a machine learning model or an automated credit approval system.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Business Objective](#business-objective)
3. [Dataset](#dataset)
4. [Tools & Technologies](#tools--technologies)
5. [Business Questions](#business-questions)
6. [Methodology](#methodology)
7. [Key Metrics & Calculations](#key-metrics--calculations)
8. [Customer Segmentation Logic](#customer-segmentation-logic)
9. [Power BI Dashboard](#power-bi-dashboard)
10. [Key Insights](#key-insights)
11. [Recommendations](#recommendations)
12. [Limitations](#limitations)
13. [Project Structure](#project-structure)
14. [How to Run This Project](#how-to-run-this-project)
15. [Skills Demonstrated](#skills-demonstrated)
16. [Author](#author)

---

## Project Overview

This project simulates a **banking portfolio monitoring and customer repayment analysis** task. Using six months of repayment history for roughly 30,000 credit card customers, it examines:

- Payment delays and recurring delinquency patterns
- Consecutive and repeated delays
- Credit utilization
- Statement amounts versus payment amounts
- Observed default rates across customer groups

## Business Objective

Analyse historical credit card repayment behaviour to understand customer payment delays, recurring delinquency patterns, credit utilization, and their relationship with next-month default, and to identify customer groups that may need closer repayment monitoring.

---

## Dataset

| Item | Details |
|---|---|
| **Name** | Default of Credit Card Clients |
| **Source** | [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/350/default+of+credit+card+clients) |
| **Records** | ~30,000 customers |
| **Features** | 23 explanatory variables |
| **Period** | April 2005 to September 2005 (six months) |
| **Target** | `default.payment.next.month` (1 = default, 0 = no default) |

**Key columns**

| Column | Description |
|---|---|
| `ID` | Customer identifier |
| `LIMIT_BAL` | Assigned credit limit |
| `AGE` | Customer age |
| `PAY_0`, `PAY_2` to `PAY_6` | Repayment status for each month |
| `BILL_AMT1` to `BILL_AMT6` | Bill statement amount for each month |
| `PAY_AMT1` to `PAY_AMT6` | Amount paid in each month |
| `default.payment.next.month` | Default outcome in the following month |

**Month mapping**

| Column | Month |
|---|---|
| `PAY_6` | April 2005 |
| `PAY_5` | May 2005 |
| `PAY_4` | June 2005 |
| `PAY_3` | July 2005 |
| `PAY_2` | August 2005 |
| `PAY_0` | September 2005 (latest) |

> Repayment status codes were verified against the official dataset documentation before use. A delay is defined as a repayment status **greater than 0**. See [Limitations](#limitations) for notes on undocumented codes.

---

## Tools & Technologies

- **Python:** Pandas, NumPy, Matplotlib, Seaborn (Jupyter Notebook)
- **Power BI:** data modelling, DAX measures, interactive dashboards
- **Git & GitHub:** version control and documentation

No SQL and no machine learning are used in this project.

---

## Business Questions

**A. Repayment Behaviour**
1. How many customers experienced payment delays?
2. Which month recorded the highest observed delinquency?
3. How many customers experienced repeated payment delays?
4. Which customers experienced consecutive payment delays?
5. Are payment delays increasing or decreasing over the observed months?
6. What is the distribution of repayment status?

**B. Default Behaviour**

7. What is the overall next-month default rate?
8. Which repayment segments have higher observed default rates?
9. How does the latest repayment status relate to next-month default?
10. Do customers with repeated delays have higher default rates?
11. How does credit utilization relate to default rates?

**C. Credit Portfolio Analysis**

12. How is the credit limit distributed across customers?
13. Which credit limit segments have higher default rates?
14. What is the average credit utilization?
15. How do bill amounts compare with payment amounts?
16. Which customer segments have larger statement-to-payment gaps?

**D. Customer Segmentation**

17. How many customers fall into each repayment segment?
18. Which segments have the highest observed default rates?
19. How do segments differ in credit limits and bill amounts?
20. Which segments should be prioritised for further portfolio monitoring?

---

## Methodology

The project was completed in ten phases:

| Phase | Description |
|---|---|
| 1 | Dataset download and understanding |
| 2 | Data auditing and cleaning (data types, missing values, duplicates, invalid values) |
| 3 | Monthly data transformation (wide to long format, one row per customer per month) |
| 4 | Exploratory data analysis |
| 5 | Repayment and delinquency analysis |
| 6 | Customer segmentation |
| 7 | Exporting analysis-ready datasets for Power BI |
| 8 | Power BI data preparation and dashboard development |
| 9 | Business insights and recommendations |
| 10 | GitHub documentation and portfolio presentation |

**Notebooks**

| Notebook | Purpose |
|---|---|
| `01_data_understanding.ipynb` | Dataset structure, documentation review, column meanings |
| `02_data_cleaning.ipynb` | Data quality checks, cleaning and standardisation |
| `03_exploratory_analysis.ipynb` | Distributions and relationships using Matplotlib and Seaborn |
| `04_repayment_analysis.ipynb` | Delay counts, consecutive delays, monthly trends |
| `05_customer_segmentation.ipynb` | Rule-based repayment segments |
| `06_final_analysis.ipynb` | Default rate analysis and final findings |

---

## Key Metrics & Calculations

| Metric | Formula |
|---|---|
| **Delinquency Rate** | Customers with observed payment delays / Total customers x 100 |
| **Next-Month Default Rate** | Customers with default = 1 / Total customers in the group x 100 |
| **Credit Utilization** | Latest bill amount / Credit limit x 100 (zero or missing limits handled separately) |
| **Statement-to-Payment Gap** | Latest bill amount - Latest payment amount |
| **Repeated Delinquency** | Number of observed months with a positive repayment delay status |
| **Consecutive Delinquency** | Delayed months occurring back-to-back in chronological order (April to September) |

> The statement-to-payment gap is a statement-based analytical proxy and **not** the actual outstanding balance. Consecutive delays are calculated from the chronological sequence and are not the same as having multiple delayed months.

---

## Customer Segmentation Logic

Segments are analytical groupings, **not** official banking risk grades. To avoid overlap, each customer is assigned to exactly one segment using the priority order below:

| Priority | Segment | Rule |
|---|---|---|
| 1 | **Severe Latest Delay** | Latest repayment status (`PAY_0`) indicates a delay of 3 or more months |
| 2 | **Repeated Delays** | Not in Priority 1, with delays in 3 or more observed months |
| 3 | **Occasional Delays** | Not in Priority 1 or 2, with delays in 1 to 2 observed months |
| 4 | **Regular Payers** | No positive delay status in any of the six months |

---

## Power BI Dashboard

The dashboard has three pages with common filters for **Age Group**, **Credit Limit Range**, **Repayment Segment** and **Latest Payment Status**.

### Page 1: Repayment Behaviour Monitoring
- **KPIs:** Total Customers, Customers with Delays, Delinquency Rate, Repeated Delinquency Customers
- **Visuals:** Monthly Delinquency Trend (line), Repayment Status Distribution (bar), Delayed Months Distribution (column), Consecutive Payment Delay Analysis (bar)

### Page 2: Credit Risk & Default Analysis
- **KPIs:** Next-Month Default Rate, Defaulted Customer Count, Average Credit Limit, Customers with Repeated Delays
- **Visuals:** Default Rate by Repayment Segment, Default Rate by Credit Utilization, Default Rate by Latest Payment Status, Repeated Delays vs Default

### Page 3: Credit Portfolio & Customer Segmentation
- **KPIs:** Total Assigned Credit Limit, Total Latest Bill Amount, Average Credit Utilization, Total Statement-to-Payment Gap
- **Visuals:** Credit Utilization Distribution (histogram), Risk Segment Distribution (donut), Credit Limit vs Default Rate (bar), Customer Segment Comparison (matrix/heatmap)

**Screenshots** are available in the [`Screenshots/`](Screenshots/) folder.

> Customer-level measures use `customer_summary.csv` and `customer_segments.csv`; the monthly trend uses `monthly_repayment.csv`. Measures are built to avoid double-counting customers after the monthly restructuring.

---

## Key Insights

> *Fill in this section with your actual results after completing the analysis. Add the real numbers from your notebooks and dashboard.*

- Overall next-month default rate: **\_\_%**
- Month with the highest observed delinquency: **\_\_\_**
- Share of customers with at least one delay: **\_\_%**
- Customers with repeated delays: **\_\_ (\_\_%)**
- Segment with the highest observed default rate: **\_\_\_** (**\_\_%**)
- Default rate by latest payment status: *(summarise the pattern)*
- Credit utilization pattern associated with higher default: *(summarise)*
- Credit limit groups with higher or lower default rates: *(summarise)*

---

## Recommendations

> *Write these only after reviewing your results. Each recommendation should be backed by a specific finding above.*

1. Prioritise monitoring of the segment(s) with the highest observed default rate.
2. Track customers with consecutive delays more closely.
3. Review credit utilization bands that show higher default rates.
4. Monitor segments with larger statement-to-payment gaps.

---

## Limitations

- The data covers only **six months in 2005** from a single Taiwanese card issuer, so it does not represent current banking trends.
- Findings show **association, not causation**. Repayment behaviour is not claimed to cause default.
- Repayment status codes `-2` and `0` are not clearly explained in the original documentation, so only values greater than 0 are treated as delays.
- The `PAY_0` column represents September 2005 (the latest month) and does not follow the `PAY_1` naming pattern.
- Credit utilization and the statement-to-payment gap use statement amounts as proxies, not actual outstanding balances.
- Segments are rule-based analytical groups and not official risk grades.
- The dataset has no information on income, transaction types, or interest and fees.

---

## Project Structure

```
Credit-Card-Delinquency-Analysis/
│
├── Dataset/
│   └── UCI_Credit_Card.csv
│
├── Python/
│   ├── 01_data_understanding.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_exploratory_analysis.ipynb
│   ├── 04_repayment_analysis.ipynb
│   ├── 05_customer_segmentation.ipynb
│   └── 06_final_analysis.ipynb
│
├── Cleaned_Data/
│   ├── customer_summary.csv
│   ├── monthly_repayment.csv
│   └── customer_segments.csv
│
├── PowerBI/
│   └── Credit_Card_Delinquency_Analysis.pbix
│
├── Screenshots/
│
└── README.md
```

---

## How to Run This Project

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/Credit-Card-Delinquency-Analysis.git
   cd Credit-Card-Delinquency-Analysis
   ```

2. **Install the required libraries**
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```

3. **Get the dataset**
   Download it from the [UCI repository](https://archive.ics.uci.edu/dataset/350/default+of+credit+card+clients) and place the CSV in the `Dataset/` folder as `UCI_Credit_Card.csv`.

4. **Run the notebooks in order** (`01` to `06`) from the `Python/` folder. The cleaned files will be saved in `Cleaned_Data/`.

5. **Open the dashboard**
   Open `PowerBI/Credit_Card_Delinquency_Analysis.pbix` in Power BI Desktop. If prompted, update the data source path to your local `Cleaned_Data/` folder.

---

## Skills Demonstrated

- Data auditing and cleaning with Pandas and NumPy
- Reshaping wide data into monthly records
- Business metric design (delinquency, utilization, statement gap)
- Rule-based customer segmentation
- Exploratory data analysis with Matplotlib and Seaborn
- Power BI data modelling, DAX and dashboard design
- Business interpretation and clear documentation of limitations

---


---

*Dataset credit: Yeh, I. C., and Lien, C. H. (2009). The comparisons of data mining techniques for the predictive accuracy of probability of default of credit card clients. Expert Systems with Applications, 36(2), 2473-2480. Data provided by the UCI Machine Learning Repository.*
