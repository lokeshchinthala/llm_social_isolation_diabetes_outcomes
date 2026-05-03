# LLM‑Derived Social Isolation and Diabetes Outcomes

This repository contains the R Markdown analysis supporting the manuscript **"Association of LLM-derived Social Isolation with Diabetes Complication Severity in Adults with Type 2 Diabetes: A Propensity Score-Matched EHR Study"**. 

The study evaluates whether social isolation identified from clinical notes is associated with diabetes complication severity in adults with Type 2 Diabetes Mellitus.



## Purpose

To assess the clinical relevance of **LLM‑derived social isolation** by examining its association with the **Adapted Diabetes Complications Severity Index (aDCSI)** using real‑world EHR data.



## Data

- Electronic Health Records from the **UTHSC Research Enterprise Data Warehouse**
- Adults aged **≥50 years** with Type 2 Diabetes Mellitus
- Observation period: **2019–2024**

Raw EHR data are not publicly available due to privacy and regulatory restrictions.



## Analysis

All analyses are conducted using **R Markdown**, which performs:

- Cohort construction
- Integration of LLM‑derived social isolation status
- Propensity score matching (1:4)
- Ordinal logistic regression modeling of aDCSI
- Secondary and sensitivity analyses

All tables and figures are generated directly within the R Markdown document.



## Software

- **R** (≥ 4.3)
- Key packages: `MatchIt`, `ordinal`, `tidyverse`, `tableone`


## Status

Manuscript under review.


## Related Repositories

- **Identifying Social Isolation from Clinical Notes**  
  https://github.com/lokeshchinthala/transformer-based-social-isolation-detection-nlp

- **Fairness and Generalizability of Social Isolation Extraction**  
  https://github.com/lokeshchinthala/flan_t5_generalizability_fairness_evaluation
