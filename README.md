# Statistical Methods for Decision Making in Python: descriptive stats, probability and t-tests

**Three applied statistics case studies in Python: wholesale customer spending (distributions, variability, outliers), a student survey (contingency tables, probability and normality checks), and shingle moisture content (one-sample and two-sample t-tests). Each ends with a business recommendation.**

---

## What this project does

| Problem | Data | Methods |
|---|---|---|
| 1. Wholesale customers | `Wholesale Customer.csv`: 440 retailers of a Portuguese distributor, channel and region, annual spend on Fresh, Milk, Grocery, Frozen, Detergents_Paper, Delicatessen | Spend by region and channel, skewness, coefficient of variation, box plots for outliers |
| 2. Student survey | `Survey-1.csv`: 62 undergraduates × 14 answers (gender, major, plans, employment, laptop, GPA, salary, spending, text messages) | Contingency tables, marginal, joint and conditional probabilities, Shapiro-Wilk normality tests |
| 3. Shingle moisture | `A & B shingles-1.csv`: 36 type A and 31 type B samples | One-sample t-tests against 0.35 lb per 100 sq ft, two-sample t-test A vs B |

## Workflow

```mermaid
flowchart LR
    W[Wholesale data] --> D1["Descriptive stats<br/>by region & channel"] --> CV["Skewness · CV<br/>outliers"] --> R1[Stocking advice]
    S[Survey data] --> CT[Contingency tables] --> PR["Probabilities"] --> SH["Shapiro-Wilk"]
    M[Shingles A & B] --> T1["ttest_1samp vs 0.35"] --> T2["ttest_ind A vs B"] --> R3[Quality decision]
```

## Prerequisites

- Python 3.9+ and Jupyter
- `pandas`, `numpy`, `scipy`, `matplotlib`, `seaborn`

## Setup and run

```bash
git clone https://github.com/deept-agl/statistical-methods-and-decision-making-project.git
cd statistical-methods-and-decision-making-project
pip install pandas numpy scipy matplotlib seaborn jupyter
jupyter notebook SMDM_Project_DeeptiAgrawal.ipynb
```

The notebook reads **`Wholesale+Customers+Data.csv`**, but the file in the repo is `Wholesale Customer.csv`. Rename it or change the `read_csv` line. The other two files match. The full report is `SMDM Project Report_DeeptiAgrawal.docx`.

## Results

**Wholesale customers**
- All six categories are right-skewed. Delicatessen is the most skewed and the most inconsistent (highest CV). Fresh is the least.
- Every category has outliers.
- The hotel channel is strong for Fresh and Frozen, and retail for Milk, Grocery and Detergents_Paper.
- Advice: stock Fresh steadily, don't overstock Delicatessen.

**Student survey**
- P(male) = 46.8%, P(female) = 53.2%.
- P(GPA < 3) = 27.4%.
- GPA looks normal (Shapiro-Wilk), while salary, spending and text messages don't.

**Shingles**
- Mean moisture is 0.317 for A and 0.2735 for B. Neither exceeds the 0.35 limit.
- The two-sample test finds no significant difference between A and B (p > 0.05).

## Troubleshooting

| Problem | Fix |
|---|---|
| `FileNotFoundError: Wholesale+Customers+Data.csv` | Rename `Wholesale Customer.csv` or edit the path. |
| NaNs in the shingles t-tests | B has fewer rows than A, so the notebook uses `.dropna()`. Keep that. |

## What you'll learn

- Choosing summary statistics for skewed data, and the coefficient of variation
- Joint and conditional probability from contingency tables
- Setting up and reading one-sample and two-sample t-tests
## More from DeeptiBuilds

I build real Snowflake, data engineering and Gen AI projects every week and share the code here.

[![YouTube](https://img.shields.io/badge/YouTube-@DeeptiBuilds-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@DeeptiBuilds)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Deepti%20Agrawal-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/deeptiagrawal29)
[![Medium](https://img.shields.io/badge/Medium-Articles-000000?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@deepti.agl2912)

If this helped, a ⭐ on the repo helps other people find it.
