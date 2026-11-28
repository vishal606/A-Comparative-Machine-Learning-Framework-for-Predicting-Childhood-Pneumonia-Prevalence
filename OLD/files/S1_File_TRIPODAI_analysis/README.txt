S1 File - analysis for "Development and internal validation of machine learning models for diagnosing pneumonia in children hospitalised with acute respiratory infection in Rabat, Morocco"
1. Place BD_IRA.xlsx (Mendeley Data, DOI 10.17632/2d9dvnycjw.1) next to the notebook (or set BD_IRA_PATH).
2. Run Childhood_Pneumonia_ML_Pipeline_TRIPODAI.ipynb top to bottom. Sections 1-13 are the original notebook (unchanged); section 14 adds the TRIPOD+AI analyses (marked with a dagger in the paper).
3. results/ holds the tables written by section 14 (tripod_*.csv) and the reproduced original model comparison; figs/ holds the figures of the original notebook and two figures added for the paper.
4. Reproducibility check: the original notebook outputs (all 11 train and test results and the tuned Random Forest) were reproduced exactly with Python 3.12, scikit-learn 1.9.1, imbalanced-learn 0.14.2, XGBoost 3.4.1, LightGBM 4.7.0, SHAP 0.54.1.
5. Note: the original notebook text says binary predictors are imputed with the most frequent value; the code (SimpleImputer(strategy='median')) uses the median for all predictors, and the paper describes the code.
