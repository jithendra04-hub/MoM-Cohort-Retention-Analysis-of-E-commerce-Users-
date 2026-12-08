## E-commerce Customer Cohort Retention Analysis

## Project Overview
The project analyzes how customer purchasing activity changes over time after signup. It uses Python, PostgreSQL, and Tableau to study customer retention across monthly cohorts.

## Project Architecture
```text 
Raw User & Order CSV Files
           |
           v
    Python (Pandas)
    Data Cleaning
           |
           v
   Cleaned CSV Files
           |
           v
      PostgreSQL
   Data Storage & SQL
    Cohort Analysis
           |
           v
   Retention Results
           |
           v
        Tableau
  Interactive Dashboard
```

## Workflow
1. **Data Cleaning:** Python and Pandas are used to clean and validate the raw user and order data.
2. **Data Storage:** The cleaned datasets are imported into PostgreSQL.
3. **Cohort Analysis:** SQL is used to group customers by signup month and calculate monthly active users and retention rates.
4. **Visualization:** Tableau is used to display cohort retention trends, active users, cohort comparisons, and a retention heatmap.

## Tools Used
- Python (Pandas)
- PostgreSQL
- Tableau
