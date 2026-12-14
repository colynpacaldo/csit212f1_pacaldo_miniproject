# CSIT212 Mini-Project: Regression Analysis
## Generative AI Use, Learning Confidence, & Academic Performance

**Author:** Colyn S. Pacaldo
**Course and Section:** CSIT212 - F1
**Submitted:** December 2026

---

## Overview

This project uses simple and multiple linear regression to answer one question:

> Are students' generative-AI study habits and confidence levels linearly associated with their midterm exam performance?

The data come from the *Survey on Generative AI Use, Learning Confidence, & Academic Performance* (collected November 6-18, 2026). The original dataset has 305 students. This analysis uses a personal random sample of 30 students.

- **Response variable (Y):** `midterm`
- **Predictors (X):** AI-use frequency, using AI to explain, verifying AI answers, trying problems first, confidence (composite), and prelim exam score
- **Not used as predictors:** `grade` (it already includes the exam scores, so it would be circular) and `id`

## Files

| File | Description |
|---|---|
| `Pacaldo_LinearRegression.ipynb` | Completed notebook (Parts A to H) with code, outputs, and interpretations |
| `Pacaldo_Dataset.csv` | Cleaned dataset (30 rows, 24 columns) including encoded columns |
| `my_sample.csv` | My 30-student sample, generated in Part A |
| `record_data.xlsx` | Original dataset (305 students), provided by the instructor |
| `README.txt` | Original data dictionary, provided by the instructor |

## How to Run

1. Keep the notebook and `record_data.xlsx` in the same folder.
2. Install the requirements: `pandas`, `numpy`, `matplotlib`, `seaborn`, `scipy`, `statsmodels`, `scikit-learn`, `openpyxl`.
3. Open the notebook and choose **Kernel → Restart & Run All**.
4. The notebook runs top to bottom without errors and regenerates `my_sample.csv` and `Pacaldo_Dataset.csv`.

**Reproducibility:** The random seed is `125` (the last three digits of my ID number). It is used for the sample in Part A, the jitter in the Part D plot, and the 5-fold cross-validation split in Part G, so the results are the same on every run.

## Notebook Structure

| Part | Content |
|---|---|
| A | Setup and reproducible sampling (30 of 305 students, seed 125) |
| B | Data preparation: encoding check, dummy variables, composite `confidence`, Cronbach's alpha, cleaning |
| C | Exploratory data analysis: descriptive statistics, distributions, Pearson and Spearman correlations, scatterplots |
| D | Simple linear regression (AI-use frequency and prelim) with fit metrics |
| E | Multiple linear regression (four models plus a dummy-variable extension), VIF, standardized coefficients, model comparison |
| F | Diagnostics: residual plots, Shapiro-Wilk, Breusch-Pagan, Durbin-Watson, Cook's distance |
| G | 5-fold cross-validation and a prediction with a 95% prediction interval |
| H | Conclusion, limitations, and the saved cleaned dataset |

## Data Preparation Decisions

- The four ordinal frequency items were verified against the provided `_n` codes (1 = Never ... 5 = Very often). All matched, with no missing values.
- `ai_purpose` was dummy-coded with `understand` as the reference group. `no_use` (n = 1) and `solve` (n = 4) were merged into `other` because of their small sizes.
- `confidence` is the mean of `conf_concepts`, `conf_solve`, and `conf_assess` (Cronbach's alpha = 0.810).
- No rows were removed. There were no missing values, duplicates, out-of-range values, or scores of 0.

## Key Findings

| Model | Predictors | R² | Adj. R² | RMSE |
|---|---|---|---|---|
| Model 1 | `ai_freq_n` | 0.082 | 0.049 | 22.19 |
| Model 2 | `prelim` | 0.562 | 0.546 | 15.33 |
| Model 3 | AI behaviors (4) | 0.230 | 0.106 | 20.33 |
| **Model 4 (preferred)** | `ai_freq_n`, `ai_verify_n`, `try_first_n`, `confidence`, `prelim` | **0.687** | **0.622** | **12.95** |
| Model 5 | Model 4 + `ai_purpose` dummies | 0.699 | 0.585 | 12.70 |

- AI-use frequency alone has a weak, non-significant association with the midterm score (slope = 9.93, 95% CI -2.94 to 22.80, p = 0.125).
- The prelim score is the only significant predictor in the preferred model (p < 0.001). The AI-habit variables and confidence are not significant.
- Cross-validated performance is lower than in-sample fit (CV R² = 0.33, CV RMSE = 15.87 for Model 4), which suggests overfitting. The simple prelim model cross-validates slightly better (CV R² = 0.385).
- The diagnostics broadly support the model: residuals look roughly normal (Shapiro-Wilk p = 0.613), variance looks constant (Breusch-Pagan p = 0.698), and all VIFs are below 2.1. Four mildly influential students were kept, and removing them does not change the conclusions.

## Limitations

- Small sample (n = 30), so the tests have low power and the cross-validation results are unstable.
- Self-reported survey responses may be affected by social desirability and recall errors.
- Ordinal Likert codes are treated as numeric, and some variables have a restricted range.
- Data come from a single subject and semester, so the results should not be generalized to all students.
- The results show associations only. They do not show that AI use causes higher or lower exam scores.

## AI Use Disclosure

Anthropic's Claude was used as an AI assistant to help draft and debug the Python code and to help draft the first wording of the written explanations. I selected the seed, reviewed and ran all of the code, checked the results, and am responsible for the final content. See the References section of the notebook for the full citation.

## References

See the **References** section at the end of the notebook (instructor-provided materials, Cronbach (1951), and the pandas, NumPy/SciPy, statsmodels, scikit-learn, seaborn, and matplotlib citations).