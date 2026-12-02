# Customer Segmentation, Retention Modeling, and Marketing Allocation

Math 167R — Statistical Computing with R

Author: Abdulwahab Abdussamy

## Rendered Report

[Open the published HTML report](https://abdulabdussamycode1.github.io/Project-3-Customer-Segmentation/)

[Open the report file directly](https://abdulabdussamycode1.github.io/Project-3-Customer-Segmentation/project_3_customer_segmentation_final.html)

## Project Overview

This project analyzes household purchasing behavior using the dunnhumby Complete Journey data. The analysis combines customer-level feature construction, principal component analysis, k-means clustering, customer segmentation, logistic regression, and marketing budget allocation.

The business questions are:

1. What types of customers does the company have?
2. Which customers are likely to return?
3. How should the company allocate a $1,000,000 marketing budget?

## Data

The analysis uses the `completejourney` R package, which provides household transaction data, product information, and household demographic information.

- Feature period: January 1–September 30, 2017
- Holdout period: October 1–December 31, 2017
- Unit of analysis: household
- Number of households analyzed: 2,328

## Methods

The project includes:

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

- $300,000 for High-value loyal customers
- $550,000 for Middle-value growth customers
- $150,000 for Low-value occasional/lapsed customers

## Repository Structure

| File or folder | Description |
|---|---|
| `project_3_customer_segmentation_final.qmd` | Complete Quarto source report |
| `Project_3_Customer_Segmentation.Rproj` | RStudio project file |
| `docs/index.html` | GitHub Pages homepage |
| `docs/project_3_customer_segmentation_final.html` | Rendered HTML report |
| `docs/project_3_customer_segmentation_final.qmd_files/` | Supporting files for the rendered report |
| `README.md` | Project documentation and reproduction instructions |

## How to Reproduce the Analysis

1. Open `Project_3_Customer_Segmentation.Rproj` in RStudio.
2. Install the required packages:

```r
install.packages(c(
  "completejourney",
  "tidyverse",
  "tidymodels",
  "factoextra"
))