# Task 4: Hypothesis Testing

Virtual Junior Data Analyst Internship - Banking & Financial Services

## Overview
Hypothesis testing on HDFC Bank (HDFCBANK.NS) daily data from Task 1: formulate hypotheses, run suitable statistical tests, and interpret the results.

## Hypotheses tested
- H1 mean daily return = 0 (t-test, Wilcoxon, bootstrap)
- H2 returns are normal (Jarque-Bera, D'Agostino)
- H3 no weekday effect (ANOVA, Kruskal-Wallis)
- H4 bigger moves in results months (Mann-Whitney U, Welch t-test)
- H5 returns have no autocorrelation (Ljung-Box)
- H6 no volatility clustering (Ljung-Box on squared returns)
- H7 volume rises with the size of the move (Spearman)

All p-values are also corrected for multiple testing (Holm method), and effect sizes are reported.

## Files
- `Task4_HDFC_Bank_Hypothesis_Testing.ipynb` - full notebook
- `Task4_HDFC_Bank_Hypothesis_Testing_Report.docx` - final report
- `charts/` - all charts
- `data/hypothesis_results.csv` - summary table of all tests

## How to run
Keep the Task1 folder next to this folder, open the notebook in Jupyter and run all cells.

Author: Himanshu Pratap
