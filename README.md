# A Comparative Machine Learning Framework for Predicting Childhood Pneumonia Prevalence

Code, results and manuscript for a model-development study with internal validation (TRIPOD+AI type 1b) that predicts a pneumonia-type admission diagnosis among hospitalised children, using routine admission data.

> **Research prototype.** Validation is internal and from a single hospital, the main improvement rests on one post hoc predictor, and the label is a clinician's diagnosis made with the chest X-ray. The model is **not** ready for clinical use; external and prospective validation are required.

**Authors:** Md Artad Chowdhury, Bishal Paul (corresponding: paulvishal70@gmail.com), Md. Asif Mredha, Shafiul Alam Faysal

---

## What this study does

- Compares **11 algorithms** on **28 pre-specified admission-time predictors** in one leakage-free pipeline (imputation, scaling and SMOTE refitted inside every fold).
- Shows that all algorithms plateau near **AUC 0.90**, so the predictor set, not the algorithm, limits discrimination.
- Adds one post hoc sign, **laryngeal stridor**, and a four-family equal-weight ensemble (logistic regression, RBF SVM, extra-trees, gradient boosting), raising test AUC to **0.926**.
- Reports calibration (Platt recalibration), decision-curve net benefit, DeLong tests, true nested CV, a temporal split, subgroup/fairness and sensitivity analyses, and SHAP explanations.
- Tests whether **household crowding, passive smoking and vaccination status** add predictive information (they add little once clinical signs are known).

## Headline results

| Quantity | Value |
|---|---|
| Children analysed (of 801 in the registry) | 799 (218 pneumonia, 27.3%) |
| Split (stratified 80/20, seed 42) | 639 train (174 events) / 160 test (44 events) |
| 28-predictor models, test AUC | about 0.90 (logistic regression 0.895; tuned AdaBoost 0.913) |
| Algorithm change alone (repeated CV) | +0.001 AUC |
| Final ensemble (28 + stridor), test AUC | 0.926 (95% CI 0.862–0.977); DeLong p = 0.031 vs baseline |
| True nested CV / temporal split | 0.924 / 0.927 |
| After Platt recalibration | Brier 0.077, calibration slope 1.10 (0.82–1.80) |
| At threshold 0.394 (fixed on training data) | sensitivity 0.77, specificity 0.96, PPV 0.87, NPV 0.92 |
| Without chest X-ray (training CV) | ensemble AUC 0.918 |

## Repository structure

```
.
├── Childhood_Pneumonia_improved.ipynb   # full pipeline: raw data -> every table, figure, saved model
├── BD_IRA.xlsx                          # public dataset (801 children, 91 columns)
├── CAEPPF_final_improved_paper.pdf      # manuscript PDF
├── results/                             # all result tables, run logs and tuned parameters (CSV/JSON)
├── figs/                                # figures produced by the notebook (PNG)
├── models/improved_ensemble.joblib      # saved final ensemble with its recalibrator
├── CP/, CP.zip                          # duplicate snapshot of the files above
└── OLD/                                 # earlier drafts and earlier notebooks (archive only)
```

Key files in `results/`:

| File | Content |
|---|---|
| `model_comparison.csv` | Train/test AUC, gap and Brier for the 11 algorithms |
| `nested_cv_results.csv` | Cross-validation of the five tuned models on all 799 children (see note below) |
| `table_auc_improvement_cv.csv` | Repeated 5×4 CV, paired against the baseline |
| `table_improved_test_performance.csv` | Hold-out test AUC, CIs, DeLong p, Brier |
| `table_improved_robustness.csv` | Repeated CV, **true** nested CV (5×2), temporal split |
| `table_final_calibration.csv` | Slope, intercept, ECE, Brier with bootstrap CIs |
| `table_decision_curve_final.csv` | Net benefit, thresholds 0.05–0.80 |
| `table_final_subgroups.csv` | AUC, sensitivity, specificity by subgroup |
| `table_final_shap_top15.csv` | Mean absolute SHAP of the logistic-regression component |
| `sensitivity_analyses.csv`, `table_improved_sensitivity.csv` | No-X-ray, narrow-outcome and no-stridor analyses |
| `final_run_log.json`, `run_log.json` | Seeds, split, package versions, data SHA-256 |

## Data

The dataset is the public registry *Pediatric respiratory infections: epidemiological and etiological data from a cohort of 801 Moroccan children* (Tligui, Hattoufi, Jroundi, Mahraoui, Bassat), Children's Hospital of Rabat, Morocco, admissions 2 Nov 2010 – 28 Dec 2011.
Mendeley Data, DOI [10.17632/2d9dvnycjw.1](https://doi.org/10.17632/2d9dvnycjw.1), licence CC BY 4.0.

- File: `BD_IRA.xlsx`, SHA-256 `4cab2739ecb612b40e9634ebf7ebad7dd1ef21dd466b44304fc436905facadc4`.
- **Outcome:** 1 = main diagnosis is any of seven pneumonia-type labels (pneumonia, dyspneic pneumopathy, staphylococcal pneumonia, bronchiolitis + pneumonia, asthma attack + pneumonia, pleuropneumonitis, interstitial pneumopathy); 0 = all other main diagnoses. The comparison group is other acute respiratory illness, not healthy children.
- **Exclusions:** 2 records missing CRP, age, respiratory rate or household size.
- **Predictors:** 28 pre-specified admission-time variables (12 clinical, 6 demographic, 5 socio-environmental, 5 vaccination) plus the post hoc predictor laryngeal stridor. Diagnosis fields, treatments, length of stay, cultures and PCR are excluded because they are known only after admission.

## How to reproduce

1. Use Python 3.13 and install the dependencies (versions below).
2. Open `Childhood_Pneumonia_improved.ipynb` **from the folder that contains `BD_IRA.xlsx`**. The notebook uses relative paths and writes to `results/`, `figs/` and `models/`.
3. Run all cells. The notebook goes from raw data to every table, figure and the saved ensemble. All seeds are fixed (42).

```bash
pip install numpy pandas scikit-learn xgboost lightgbm imbalanced-learn shap lime \
            statsmodels scipy matplotlib seaborn openpyxl joblib
```

Environment recorded in the notebook output: Python 3.13, NumPy 2.5.3, pandas 3.0.5, scikit-learn 1.9.1, XGBoost 3.4.1, LightGBM 4.7.0, imbalanced-learn 0.14.2, SHAP 0.54.1. Results can shift slightly with other versions (see the note below).

### Using the saved model

```python
import joblib
model = joblib.load("models/improved_ensemble.joblib")   # ensemble + Platt recalibrator
```

Inputs are the 28 pre-specified predictors plus stridor, in the order listed in `results/final_run_log.json`. Records missing CRP, age, respiratory rate or household size should not be scored. Use the model only for research, with the decision threshold 0.394 fixed on training data.

## Method summary

- **Leakage control:** median imputation, standardisation and SMOTE (baseline and benchmark models only) are refitted on the training part of every fold. The test set is never used for tuning, model selection, predictor-set choice, recalibration or threshold selection, and is scored once.
- **Tuning:** randomised search (5-fold stratified CV, ROC-AUC) for eight models; decision tree, k-NN and naive Bayes use fixed settings. Search spaces are in the notebook (section 9) and the manuscript (Table 2).
- **Baseline:** tuned logistic regression with SMOTE (C = 0.00127).
- **Final model:** equal-weight mean of four tuned components on 28 predictors + stridor, no SMOTE, Platt-recalibrated; threshold maximises Youden's J on out-of-fold training predictions.
- **Sample size:** meets the Riley et al. criteria for the training set (435 required, 639 available).

## Known limitations

- Internal validation only, single hospital; the test set has 44 events, so intervals are wide.
- Stridor was added after inspecting training data (post hoc); the estimate is likely optimistic.
- 134 of 218 positives are the non-specific label "dyspneic pneumopathy"; discrimination falls with a narrower outcome (see `sensitivity_analyses.csv`).
- The chest X-ray is both a predictor and part of the diagnosis (incorporation bias).

## Reproducibility notes

- `results/nested_cv_results.csv` and notebook section 12 score the tuned models on all 799 children, so they are **not truly nested**. The truly nested estimate (5×2 outer folds, tuning repeated in a 3-fold inner loop) is in `results/table_improved_robustness.csv`.
- The files in `results/` and the saved run logs were written by a run on scikit-learn 1.6.1 / LightGBM 4.6.0, while the notebook's saved outputs were produced with scikit-learn 1.9.1 / LightGBM 4.7.0. The two agree on every reported number except the tuned **gradient boosting** row of `model_comparison.csv` (test AUC 0.859, Brier 0.158 there, versus 0.883 and 0.125 in the notebook output and the manuscript). Re-run the notebook in a single environment and regenerate `results/` so the two match.
- `run_log.json` describes model selection as "highest mean nested-CV ROC-AUC"; it is the non-nested cross-validated AUC (see the first note).

## Manuscript

`CAEPPF_final_improved_paper.pdf` follows the TRIPOD+AI reporting guideline (checklist in Appendix A of the paper).

## Citation

If you use this work, please cite the manuscript and the dataset:

> Chowdhury MA, Paul B, Mredha MA, Faysal SA. A Comparative Machine Learning Framework for Predicting Childhood Pneumonia Prevalence: Integrating Household Crowding, Vaccination Status, and Passive Smoking as Socio-Environmental Determinants. Preprint, 2026.
>
> Tligui H, Hattoufi K, Jroundi I, Mahraoui C, Bassat Q. Pediatric respiratory infections: epidemiological and etiological data from a cohort of 801 Moroccan children. Mendeley Data, V1, 2024. doi:10.17632/2d9dvnycjw.1

## Funding, ethics and licence

- **Funding:** none; the authors received no specific funding. **Competing interests:** none.
- **Ethics:** secondary analysis of a public, fully anonymised dataset; no patients were recruited, contacted or followed by the authors.
- **Licence:** no licence file is included yet. Add one before wide reuse. The dataset itself is CC BY 4.0.
