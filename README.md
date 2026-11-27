# What Do the Cells Say? Breast Cancer Detection from Cell Features

Analysis of 699 breast-tissue samples (UCI Breast Cancer Wisconsin, Original) to find which
microscopic cell features separate benign from malignant tumors, and to build a simple,
explainable triage model.

> Bio-Data Analytics project: Integrating Data Science with Bioinformatics (Newtech & Genome Bootcamp).

## Key results
| Metric (5-fold CV) | Logistic Regression | Random Forest |
|---|---|---|
| Accuracy | 96.5% | 96.4% |
| Recall (malignant) | 95.0% | 94.5% |
| Precision | 95.1% | 95.1% |
| F1 | 95.0% | 94.7% |

- All 9 features differ significantly between benign and malignant (Mann-Whitney U, p < 1e-40).
- Cell size uniformity, cell shape uniformity and bare nuclei carry about 67% of the Random Forest's feature importance.
- Size and shape are highly correlated (r = 0.91); the first PCA component explains 65.6% of the variance.
- Held-out test set (173 samples): 58 malignant caught, 2 missed, 3 false alarms.
- A simple rule (cell size uniformity >= 3 and bare nuclei >= 3) gives 85% recall and 94% precision.

## Questions answered
1. Which features separate benign from malignant?
2. Which features matter most?
3. Are the features related or redundant?
4. Can malignancy be predicted accurately, and how many cases are missed?
5. Is a simple rule enough for first-line screening?

## Methods
- **Cleaning:** median imputation per class (16 missing values in Bare Nuclei), 8 duplicate rows removed (691 records).
- **EDA:** class balance, means by diagnosis, boxplots, correlation matrix.
- **Statistics:** Mann-Whitney U tests with effect sizes.
- **Dimensionality reduction:** PCA.
- **Models:** Logistic Regression and Random Forest with 5-fold stratified cross-validation.

## Repository structure
```
notebooks/   analysis notebook (with saved outputs)
data/        dataset (add breast-cancer-wisconsin.data here)
reports/     full report for decision makers (PDF)
```

## Run it
```bash
pip install -r requirements.txt
jupyter notebook notebooks/breast_cancer_analysis.ipynb
```
The notebook looks for `data/breast-cancer-wisconsin.data` and falls back to online sources.

## Limitations
- 54 repeated sample IDs may put samples from the same patient in both training and test sets, so accuracy may be slightly optimistic.
- Features are scored by a human examiner (subjective); data comes from a single source from the 1990s and needs external validation.
- This is a research and learning project, not a medical diagnostic tool.

## Data source and citation
Wolberg, W. & Mangasarian, O. *Breast Cancer Wisconsin (Original)*. UCI Machine Learning Repository.

## Author
Abdulaziz Yasir Bugshan, Data Science student, University of Jeddah
