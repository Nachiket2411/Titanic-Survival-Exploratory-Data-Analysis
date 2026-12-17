# Titanic Survival: Exploratory Data Analysis

An exploratory data analysis of the Titanic passenger dataset (891 passengers, bundled with seaborn), answering three questions about who survived.

## Questions

1. What percentage of passengers survived, and what percentage did not?
2. Which passenger class had the highest survival rate?
3. Which age group had the highest survival rate?

## Key Findings

| Question | Answer |
|---|---|
| 1. Overall survival | 342 of 891 passengers survived (**38.4%**); 61.6% did not |
| 2. Class | **1st class** had the highest survival rate at 63.0% (136 of 216), vs 47.3% for 2nd class and 24.2% for 3rd class |
| 3. Age group | **Children (12 and under)** had the highest survival rate at 58.0% (40 of 69), among passengers with a known age |

Sex also had a very large effect: 74.2% of women survived versus 18.9% of men. The class advantage held for both sexes, though 3rd-class women (50%) still survived at a higher rate than 1st-class men (37%).

## Methods

- **Data inspection:** checked shape, data types, summary statistics, missing values and duplicates.
- **Univariate analysis:** histograms for `age` and `fare`, and proportion tables for sex, class, port of embarkation and survival.
- **Group comparisons:** survival rate computed with `groupby` on three factors (sex, passenger class, age group), reporting group size, survivor count and rate so that rates are read alongside sample sizes.
- **Cross-tabulation:** a pivot table of class by sex to check whether one effect explains the other.
- **Feature engineering:** `age_group` created with `pd.cut` (child, teen, young adult, adult, senior); `family_size` derived from `sibsp` and `parch`.
- **Robustness check:** the age result was re-tested with 10-year bins to confirm that the answer does not depend on the bin edges.
- **Visualization:** bar charts, count plots, pie charts (one per class, so each pie sums to 100%), histograms and a correlation heatmap.

## Handling Missing Values

| Column | Missing | Decision | Reason |
|---|---|---|---|
| `age` | 177 (19.9%) | Excluded from the main age analysis; median imputation by class and sex used as a sensitivity check | Filling a fifth of a column invents data, so the main result uses only known ages (714 passengers) |
| `deck` | 688 (77.2%) | Dropped | Too sparse to fill reliably and not needed for any question |
| `embarked`, `embark_town` | 2 each | Filled with the most common value | Negligible, and not used in the analysis |

Passengers with a missing age survived at 29.4% versus 38.4% overall, so excluding them may slightly overstate the age-group rates. The original `age` column was left unmodified so the earlier plots and correlations are unaffected.

## Limitations

- This is descriptive analysis, not causal. Class, sex and age overlap, so one factor's effect can partly reflect another.
- The senior group is small (22 passengers), so its low rate is less reliable.
- Imputed ages cannot test the child result, since median-based filling never produces ages of 12 or under.

## Tools

Python, pandas, NumPy, seaborn, matplotlib, Jupyter Notebook.

## How to Run

```bash
pip install pandas numpy seaborn matplotlib jupyter
jupyter notebook project1.ipynb
```

Run all cells from top to bottom. The dataset loads automatically with `sns.load_dataset("titanic")`.
