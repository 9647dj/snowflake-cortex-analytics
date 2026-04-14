# snowflake-cortex-analytics# Snowflake Cortex Analysis – Solar Generation & PM2.5

## Overview

This project explores the use of Snowflake Cortex tools to analyze solar generation data and evaluate the impact of PM2.5 (wildfire smoke) on solar capacity factor.

The goal was to understand how AI-powered data tools can support business analysis, SQL generation, and rapid model development.

---

## Problem Statement

The objective was to determine whether PM2.5 (smoke levels) has a measurable impact on solar energy generation.

---

## Tools Used

- Snowflake Cortex Code  
- Snowflake Cortex Analyst  
- Snowflake ML  
- SQL  
- Python (for comparison)

---

## Approach

### 1. Data Analysis
- Used solar generation, weather, and PM2.5 data  
- Key variables:
  - capacity factor  
  - shortwave radiation  
  - cloud percentage  
  - temperature  
  - PM2.5  

---

### 2. Cortex Code

- Generated SQL queries from natural language  
- Accelerated data exploration  
- Reduced manual SQL writing  

---

### 3. Cortex Analyst

- Built a semantic layer  
- Added verified queries  
- Enabled natural language business questions  

👉 This improved query accuracy and consistency.

---

### 4. Model Development

- Built two models:
  - with PM2.5  
  - without PM2.5  

- Compared results to evaluate impact  

---

## Results

- Minimal performance difference between models  
- PM2.5 had **low importance**  
- Solar generation was mainly driven by:
  - sunlight (shortwave radiation)
  - cloud cover  

---

## Key Insight

PM2.5 (smoke) had **negligible impact** on solar capacity factor in this dataset.

---

## Key Trade-Off

- Snowflake:
  - faster
  - easier
  - business-friendly  
- Traditional ML:
  - higher performance (R² ~0.87 vs ~0.70)

👉 Trade-off between **speed vs accuracy**

---

## My Contribution

- Used Snowflake Cortex tools for data analysis  
- Built and compared models  
- Created semantic layer for business queries  
- Evaluated trade-offs between tools and performance  
- Interpreted results for real-world decision-making  

---

## Key Learnings

- Difference between Cortex Code and Cortex Analyst  
- Importance of semantic layer in business analytics  
- Trade-offs between automated tools and custom ML  
- How AI tools can accelerate real-world data workflows  

---

## Notes

- Dataset is anonymized  
- Screenshots used instead of raw data