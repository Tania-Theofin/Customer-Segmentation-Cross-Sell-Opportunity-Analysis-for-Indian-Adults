# Customer Segmentation & Cross-Sell Opportunity Analysis for Indian Adults

## Project Overview

This project analyses financial behaviour among Indian adults using the **Global Findex 2025 India microdata** (survey year 2024).

The objective is to group adults into meaningful customer segments based on their financial behaviour and identify gaps in financial product usage that banks could address through targeted cross-selling strategies.

The analysis focuses on account ownership, savings, borrowing, digital payments, mobile phone and internet usage, and financial product adoption.

## Problem Statement

How can Indian adults be segmented by financial behaviour, and which segments show the biggest gaps in financial product usage that a bank could target?

**Important:** The Global Findex dataset is a population survey, not a bank's customer database. The analysis identifies population-level opportunities and does not identify individual bank customers.

## Project Objectives

- Understand financial access and usage among Indian adults.
- Analyse the adoption of banking and digital financial services.
- Identify differences in financial behaviour across demographic groups.
- Create four customer segments based on financial behaviour.
- Identify cross-sell opportunities and underused financial products.
- Develop recommendations that banks could use to improve financial inclusion and product adoption.

## Dataset

**Source:** Global Findex Database 2025 – India

**Survey year:** 2024

**Dataset file:** `Findex_Microdata_2025_updateIndia.csv`

The dataset contains 3,000 survey respondents and 199 original columns.

The analysis uses selected variables relating to:

- Demographics: age, gender, education, income and area.
- Financial access: bank accounts and mobile-money accounts.
- Financial behaviour: saving and borrowing.
- Digital engagement: digital payments, internet usage and mobile phone access.
- Financial products: debit cards, credit cards and insurance.
- Financial resilience: ability to manage unexpected expenses.

Survey weights are used when estimating percentages and population-level figures.

## Tools and Technologies

- **Python** – Data analysis and processing
- **Pandas** – Data cleaning and manipulation
- **NumPy** – Numerical calculations
- **Matplotlib** – Data visualisation
- **Plotly** – Interactive charts
- **Seaborn** – Statistical visualisation
- **Jupyter Notebook** – Analysis environment

## Methodology

The project follows these main steps:

1. **Data Understanding:** Explore the dataset, its structure, variables and data types.
2. **Data Cleaning:** Remove irrelevant and redundant columns, examine missing values, and handle survey skip patterns appropriately.
3. **Feature Engineering:** Create useful variables such as age groups, service counts, digital engagement scores and cross-sell gap indicators.
4. **Exploratory Data Analysis (EDA):** Study distributions, financial product usage and differences across demographic groups.
5. **Customer Segmentation:** Group respondents into four segments based on financial behaviour.
6. **Cross-Sell Opportunity Analysis:** Identify products and services that each segment could potentially adopt.
7. **Recommendations:** Translate the findings into practical banking strategies.

## Customer Segmentation

Four customer segments are created using financial and digital behaviour.

| Segment | Description |
|---|---|
| Digital-first | Adults who make digital merchant payments. |
| Phone-ready, not yet digital | Adults who do not make digital merchant payments but have a smartphone and internet access. |
| Offline savers | Adults who do not fall into the first two groups but save money. |
| Low-engagement | Adults who do not meet the conditions for the other three segments. |

Each respondent is assigned to exactly one segment.

## Conclusion

This project demonstrates how financial behaviour and digital engagement can be used to create meaningful customer segments and identify potential cross-sell opportunities.

The findings suggest that improving the use of existing accounts, encouraging digital payment adoption and addressing differences in financial access could help banks develop more targeted and inclusive financial strategies.
