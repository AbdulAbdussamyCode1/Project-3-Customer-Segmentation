# Customer Segmentation, Retention Modeling, and Marketing Allocation

## Project Overview

This project analyzes household purchasing behavior using the dunnhumby Complete Journey data. The analysis combines customer-level feature construction, principal component analysis (PCA), k-means clustering, customer segmentation, and logistic regression.

The business questions are:

1. What types of customers does the company have?
2. Which customers are likely to return?
3. How should the company allocate a $1,000,000 marketing budget?

## Files

- `project_3_customer_segmentation_final.qmd` — Complete Quarto report containing the analysis, code, tables, visualizations, and recommendations.
- `project_3_customer_segmentation_final.html` — Rendered HTML version of the report.
- `Project_3_Customer_Segmentation.Rproj` — RStudio project file.
- `project_3_customer_segmentation_final_files/` — Supporting files generated when the HTML report is rendered.
- `README.md` — Project documentation and reproduction instructions.

## Data

The project uses the `completejourney` R package, which provides:

- household transaction data;
- product information; and
- household demographic information.

The analysis uses January 1 through September 30, 2017 as the feature period and October 1 through December 31, 2017 as the holdout period.

## Methods

The analysis includes:

1. Customer-level feature construction
2. Principal component analysis
3. K-means clustering
4. Business-oriented customer segmentation
5. Logistic regression for future return behavior
6. PCA-enhanced logistic regression
7. Marketing budget allocation

## Main Results

The analysis identified three actionable customer segments:

- **High-value loyal customers** — frequent, high-spending customers with broad product engagement and a very high return rate.
- **Middle-value growth customers** — the largest segment, with moderate value and meaningful opportunity for increased engagement.
- **Low-value occasional/lapsed customers** — infrequent, low-spending customers with the lowest return rate.

The PCA-enhanced logistic regression model achieved an ROC-AUC of approximately 0.830, compared with 0.773 for the original behavioral model.

The recommended marketing budget is:

- $300,000 for High-value loyal customers;
- $550,000 for Middle-value growth customers; and
- $150,000 for Low-value occasional/lapsed customers.

## How to Reproduce the Analysis

1. Open `Project_3_Customer_Segmentation.Rproj` in RStudio.
2. Install the required packages once:

```r
install.packages(c(
  "completejourney",
  "tidyverse",
  "tidymodels",
  "factoextra"
))