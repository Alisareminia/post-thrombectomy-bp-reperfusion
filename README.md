# Final reperfusion grade and blood pressure after stroke thrombectomy

Analysis code for:

> Saremi A, Bavarsad Shahripour R. *Final Reperfusion Grade Changes the Prognostic Meaning of Blood Pressure After Stroke Thrombectomy: Blood Pressure Level, Variability and 90-Day Outcome in an Intensive Care Cohort.*

`post_thrombectomy_bp_reperfusion.ipynb` contains every analysis, table and figure reported in the paper, in run order:

1. thrombectomy cohort, hourly blood pressure, reperfusion grade, covariates and outcomes from MIMIC-IV and MIMIC-IV-Note;
2. the analyses (reperfusion grade × blood pressure, blood pressure variability, timing, robustness, subgroups, complications, proportional-odds checks);
3. the external check in the HeadSOAR trial data;
4. the manuscript tables and figures.

The notebook holds code only. It contains no data, no outputs and no patient identifiers.

## Data

| Source | Access |
|---|---|
| MIMIC-IV 3.1 (doi:10.13026/kpb9-mt58) | credentialed access, [PhysioNet](https://physionet.org/content/mimiciv/) |
| MIMIC-IV-Note 2.2 (doi:10.13026/1n74-ne17) | credentialed access, [PhysioNet](https://physionet.org/content/mimic-iv-note/) |
| HeadSOAR participant data (doi:10.5061/dryad.jwstqjqr9) | open, [Dryad](https://doi.org/10.5061/dryad.jwstqjqr9) |

Set `DATA_DIR` (source data) and `PROJ_DIR` (working folder) in the first code cell or as environment variables. Patient-level intermediate files are written to `PROJ_DIR/local_only`; under the PhysioNet data use agreement they must not be shared.

Three reperfusion labels were corrected after manual review of the source reports. Because these corrections are identified by admission number, they are kept in a private file (`local_only/manual_overrides.json`) that is available to credentialed MIMIC users on request. Without it the notebook runs unchanged apart from those three labels.

## Software

Python 3.9 with pandas 2.3.3, NumPy 2.0.2, statsmodels 0.14.6, SciPy 1.13.1, patsy 1.0.3, scikit-learn, matplotlib 3.9 and openpyxl (for the HeadSOAR spreadsheet).
