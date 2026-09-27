# TCGA Breast Cancer Survival Analysis

Which clinical factors are linked to how long breast cancer patients survive?
This project analyzes **1,084 patients with invasive breast carcinoma** from The Cancer Genome Atlas (TCGA) using survival analysis in R.

**Course:** INFO-B 518 Applied Statistical Methods for Biomedical Informatics, Indiana University Indianapolis (team project, Fall 2025)
**Team:** Siddharth Rajesh, Geethanjali Karuturi, FNU Lakshita, Nimra Durrani

---

## Key Results

| Question | Test | Result |
|---|---|---|
| Does tumor stage affect survival? | Log-rank | Yes, p < 0.0001 (Stage IV had the poorest survival) |
| Does molecular subtype affect survival? | Log-rank | Yes, p = 0.0079 (Luminal A had the best survival) |
| Does radiation therapy help, depending on stage? | Log-rank (stage × radiation) | Yes, p < 0.0001 (clearest benefit in Stage II–III) |

Cohort: age 26–90 (median 58), follow-up up to 282.9 months, 151 deaths and 933 censored patients.

---

## Workflow

```
TCGA BRCA clinical data (cBioPortal, PanCancer Atlas 2018)
        ↓
Data cleaning: standardize AJCC stage (I–IV), clean subtype labels,
recode missing values as "Unknown"
        ↓
Descriptive statistics and Table 1 (by survival status)
        ↓
Kaplan–Meier curves + log-rank tests (stage, subtype, radiation)
        ↓
Univariable and multivariable Cox regression
        ↓
Model checks: proportional hazards (Schoenfeld residuals), influential points,
splines for age, multicollinearity (VIF), interactions
        ↓
Model performance: C-index, calibration
        ↓
Sensitivity analyses + forest plot of hazard ratios
```

---

## Repository Structure

```
tcga-breast-cancer-survival-analysis/
├── analysis/
│   └── breast_cancer_survival.Rmd   # full analysis
├── .gitignore
└── README.md
```

---

## How to Run

1. Go to [cBioPortal](https://www.cbioportal.org), open the study **Breast Invasive Carcinoma (TCGA, PanCancer Atlas)**, and download the clinical data.
2. Save it as `data/BRCAdata.csv` (the data is not stored in this repo).
3. Install the R packages:
   ```r
   install.packages(c("survival", "survminer", "ggplot2", "car", "rms",
                      "tableone", "dplyr", "readr"))
   ```
4. Open `analysis/breast_cancer_survival.Rmd` in RStudio and click **Knit**.

---

## Tools

R · survival · survminer · rms · tableone · ggplot2 · dplyr

## Limitations

- TCGA is a selected cohort and may not represent all breast cancer patients.
- Chemotherapy, hormone therapy, and targeted therapy data were incomplete.
- Some groups (e.g., Stage IV, n = 19) are small, so their estimates are less precise.
- This is an observational study, so it shows associations, not cause and effect.
