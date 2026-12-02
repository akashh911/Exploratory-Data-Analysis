# Project 01: Exploratory Data Analysis (EDA) on the Titanic Dataset

**InternCircle — Data Science & AI Internship | Project 01**

## Overview
This repository contains an exploratory data analysis (EDA) of the Titanic passenger dataset (`seaborn.load_dataset("titanic")`) using Python, Pandas, Matplotlib, and Seaborn.

## Research Questions
1. Did female passengers survive at a higher rate than male passengers?
2. Did passenger ticket class (`pclass`) relate to survival rate?
3. How did survival rates vary across age groups from children to seniors?

## Summary of Findings
*Note: These results summarize statistical associations observed in the 891-passenger dataset, not causal claims.*

- **Sex & Survival:** Female passengers survived at **74.2%** (233/314) compared with **18.9%** for male passengers (109/577).
- **Ticket Class & Survival:** Survival was highest in 1st class at **63.0%** (136/216), followed by 2nd class at **47.3%** (87/184) and 3rd class at **24.2%** (119/491).
- **Age Group & Survival:** Children (0–12) had the highest survival rate at **58.0%** (40/69), compared with **42.9%** for teens (13–18), **39.1%** for middle-aged adults (41–60), **36.0%** for adults (19–40), and **22.7%** for seniors (61+).

## Data Cleaning Decisions
- **`deck`:** Dropped because 688 of 891 entries (77.2%) are missing.
- **`age`:** Imputed 177 missing values using the median age grouped by `pclass` and `sex`.
- **`embarked` & `embark_town`:** Filled 2 missing rows with each column's mode (`S` / `Southampton`).
- **Duplicates:** Checked with `df.duplicated().sum()` (118 identical rows after imputation). Retained because Seaborn's Titanic dataset has no unique passenger ID/name column, so distinct passengers with matching attributes appear identical.

## Project Structure
```text
titanic-eda-interncircle/
├── titanic_eda.ipynb   # Main EDA notebook with code, explanations, and plots
├── requirements.txt    # Python dependencies
├── .gitignore          # Ignored local/temp files
└── README.md           # Project overview and key findings
```

## How to Run
### Option 1: Google Colab (Recommended)
1. Open [Google Colab](https://colab.research.google.com/).
2. Click **File → Upload notebook** and select `titanic_eda.ipynb` (or open directly from GitHub).
3. Click **Runtime → Restart session and run all**.

### Option 2: Local Jupyter
```bash
pip install -r requirements.txt
jupyter notebook titanic_eda.ipynb
```
