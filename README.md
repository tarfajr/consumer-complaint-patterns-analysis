# Consumer Complaint Patterns and Response Trends – Data Science Track
**AnalystLab Africa | Experience Lab Internship Programme | Week 4 (Batch G)**
**Intern:** Solomon Buba Tarfa | **GitHub:** [repository link]

## 1. Project overview
Statistical investigation of 62,516 CFPB consumer-complaint records relating to Bank of America (1 May 2017 – 28 Aug 2023). The work covers data inspection and cleaning, exploratory analysis, five hypothesis tests, findings, limitations and recommendations.

> A complaint is an issue *reported by a consumer*. It does not prove misconduct, and a recorded company response is not proof of satisfactory resolution. Findings describe recorded data and statistical association, not causation.

## 2. Repository contents
| File | Purpose |
|---|---|
| `Week4_DS_Consumer_Complaints_Analysis.ipynb` | Reproducible analysis notebook (every code line commented, outputs included) |
| `Week4_DS_Analytical_Report.pdf` | Analytical report: data preparation, EDA, statistics, findings, limitations |
| `cleaning_log.csv` | Documented data-cleaning decisions |
| `hypothesis_test_summary.csv` | Summary of all statistical tests |
| `README.md` | This file |
| `Presentation_Script.md` | Script for the 5–10 minute recorded presentation |
| `Social_Posts.md` | LinkedIn and X post drafts |

Running the notebook also creates an `outputs/` folder with all charts (`fig01`–`fig10`) and `consumer_complaints_cleaned.csv`.

## 3. Setup and how to run
1. Install Python 3.9+ and the packages: `pip install pandas numpy matplotlib seaborn scipy openpyxl jupyter`
2. Open the notebook in Jupyter / VS Code / Colab.
3. In the configuration cell (Section 1), paste the paths on your machine:
   ```python
   EXCEL_PATH = r"Consumer_Complaints.xlsx"
   DICT_PATH  = r"ConsumerComplaints_DataDictionary.csv"
   ```
4. Run all cells from top to bottom. The Excel file is read with `pd.read_excel(EXCEL_PATH, sheet_name="Data")` and the dictionary with `pd.read_csv(DICT_PATH)`.

## 4. Methodology
1. **Inspection:** structure, types, sample records, dictionary review.
2. **Quality checks:** Complaint ID uniqueness, duplicates, missing values, date validity, category consistency, hierarchy consistency, unusual values.
3. **Cleaning (logged):** missing values labelled by meaning (never guessed), blank *Timely response?* treated as *In progress (not assessed)* and not as "No", generic "Closed" relabelled, derived fields added (year, month, quarter, forwarding interval). The original data are preserved in `df_raw`; assertions confirm no rows are lost.
4. **KPIs:** totals, annual/monthly volume, product and issue shares, response distribution, timely %, in-progress count, forwarding-interval statistics, year-over-year change.
5. **EDA:** ten charts covering trends, seasonality, products, issues, product-issue heat map, responses, timeliness and intervals.
6. **Hypothesis tests (alpha = 0.05, Bonferroni-adjusted to 0.01):** H1 chi-square goodness-of-fit and Kendall trend; H2 Kruskal–Wallis with post-hoc Mann–Whitney; H3 chi-square independence (issue × response); H4 chi-square independence (response and timeliness × year); H5 Kruskal–Wallis and Spearman (interval × year). Assumptions are checked and effect sizes reported.

## 5. Key definitions
* **Forwarding interval** = `Date received` − `Date submitted` (CFPB processing time; *not* company response time).
* **Timely-response %** = Yes ÷ (Yes + No); In-progress records excluded and reported separately.
* **Partial periods:** 2017 (from 1 May) and 2023 (to 28 Aug) are flagged; Aug 2023 is excluded from monthly trend tests.

## 6. Assumptions
* Complaint ID is the primary key; the file is flat, not relational.
* Missing sub-issue, sub-product and public-response values are optional fields and are labelled, not imputed.
* Extreme forwarding intervals (up to 275 days) are valid dates and are retained.

## 7. Headline findings
1. Volume rose from 7,872 (2018) to 12,953 (2022); Jan–Aug 2023 is 9.4% above Jan–Aug 2022.
2. Checking/Savings and Credit/Prepaid Card account for 65.6% of complaints; "Managing an account" is the top issue (24.2%).
3. Response categories are moderately associated with issue type (Cramér's V = 0.27).
4. 79.4% of complaints are forwarded on the same day; 0.70% take over 30 days.
5. Recorded timely-response rate is 96.06%, with a sharp untimely spike in 2021 (10.98%), concentrated in May–Oct 2021.

## 8. Limitations
Consumer-reported data; no customer/transaction denominator; partial periods; very large sample makes most tests significant (effect sizes used); over-dispersed monthly counts; heavily tied interval data; possible confounding by product; no narratives, resolution times or demographics; multiple testing; association ≠ causation. See Section 8 of the report.

## 9. Contribution to the wider project
Provides validated cleaning rules and KPI definitions to the Data Analytics, Machine Learning and Generative AI tracks, a descriptive trend baseline for forecasting, and limitations for the risk register.

## 10. Individual contribution, collaboration and revisions *(complete before submission)*
* **My contribution:** [describe]
* **Collaboration / integration evidence:** [e.g., shared KPI definitions with other tracks, meetings, messages]
* **Revisions after feedback:**

| Date | Feedback received | Change made |
|---|---|---|
| [date] | [feedback] | [revision] |

## 11. Source and attribution
Dataset: Consumer Complaints on Financial Products and Services – Bank of America (2017–2023). Data provider: Consumer Financial Protection Bureau (CFPB). Supplied by AnalystLab Africa.
