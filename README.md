# Cancer screening in India: who is missed, and does a model trained on urban women work for rural women?

An independent analysis of India's National Family Health Survey (NFHS-5, 2019–21) by **Sandhya Shukla**.

## Summary

- Among **364,556 women aged 30–49**, only about **2%** had ever been screened for cervical cancer. Breast and oral cancer screening were below 1%.
- The richest fifth of women were about **2.5 times** as likely to have been screened for cervical cancer as the poorest fifth.
- A model trained only on **urban** women identified screened **rural** women as well as a model trained on rural women: ROC-AUC **0.771 vs 0.769**, a difference of −0.001 (95% CI −0.014 to 0.011).
- The urban-trained model also matched the rural screening rate: **1.66% predicted vs 1.62% observed**. This suggests that measured factors such as wealth, education and state capture most of the urban–rural gap.
- All models over-estimated screening among the women with the highest predicted probabilities (top tenth: about 6.5–7.6% predicted vs 5.5–5.9% observed).
- **Similar ranking did not mean similar calibration.** Logistic regression and gradient boosting had almost the same ROC-AUC (0.76–0.78), but gradient boosting's predicted probabilities were too extreme (calibration slope 0.72–0.75, all 95% intervals below 1), while logistic regression stayed close to well calibrated (about 0.89–0.90). Moving a model between urban and rural women did not make calibration worse.
- **Overall calibration hid problems within wealth groups.** Among rural test women, predicted/observed ratios ranged from 0.82 to 1.41 across wealth quintiles (both models, both training settings). With a single top-20% risk cut-off, only 23–34% of screened women in the poorest group were flagged, compared with 62–82% in the two richest groups, although ranking within each group was similar (AUC 0.71–0.77). The table below shows logistic regression only; gradient boosting is in fairness_by_wealth_sb79.csv.
- **Recalibrating with a small local sample was not a safe fix** for a rare outcome. Even with 10,000 local women (about 140–200 screened), the updated predicted/observed ratio ranged from 0.71 to 1.57 (urban → rural) and 0.63 to 1.14 (rural → urban) across 95% of samples.

## Data

- **Source:** NFHS-5 (India Demographic and Health Survey 2019–21), women's individual recode file `IAIR7EFL`, conducted by the International Institute for Population Sciences (IIPS) and ICF, and distributed by [The DHS Program](https://dhsprogram.com).
- **The data are not included in this repository.** They are available for research after registering with The DHS Program. DHS data files must not be uploaded or shared.
- **Sample:** women aged 30–49 (`v012`). **Outcome:** ever had a cervical cancer screening test (`sb79`). **Weights:** `v005`. **Clusters:** `v021`.

## Methods

1. **Screening rates** (`01_screening_rates.ipynb`): survey-weighted percentages of women ever screened for cervical, breast and oral cancer, by residence, wealth quintile and education.
2. **Urban-to-rural transfer** (`02_urban_to_rural_transfer.ipynb`):
   - Urban and rural women were each split into training (70%) and test (30%) sets **by cluster**, so women from the same village or city block never appear in both.
   - The two training sets were matched in size (64,782 women each).
   - Logistic regression and histogram gradient boosting were trained with survey weights. Predictors: age, number of children, state, education, religion, wealth quintile, caste/tribe, health insurance, marital status, exposure to newspaper, radio and TV, mobile phone ownership and internet use. Urban/rural residence was not a predictor.
   - Both models were tested on the **same rural test set** (79,118 women in 6,713 clusters) using weighted ROC-AUC, PR-AUC, Brier score, the predicted/observed ratio and calibration by tenths of predicted risk.
   - 95% intervals come from a cluster bootstrap (500 resamples of rural test clusters).
3. **Calibration, fairness and recalibration** (`03_calibration_fairness_recalibration.ipynb`), using the same splits and models as notebook 02:
   - A fourth setting was added: **rural to urban** transfer, tested on the urban test set.
   - **Calibration intercept and slope** (weighted logistic recalibration of the outcome on the model's log-odds), with 95% intervals from a cluster bootstrap (200 resamples).
   - **Wealth quintiles** (`v190`) within the rural test set: predicted/observed ratio with a cluster-bootstrap 95% interval, ROC-AUC within each group, and the share of screened women flagged if the top 20% of predicted risk (across all rural test women) were flagged.
   - **Recalibration with a small local sample:** for each size from 250 to 10,000 women, 200 samples of whole clusters were drawn from the target population's training set. Each sample was used to update the logistic regression model (intercept only, or intercept and slope), and the updated model was tested on the target test set. Samples with fewer than 2 screened women could not be used and were skipped.

## Results

Rural test women (79,118):

| Model | Trained on | ROC-AUC (95% CI) | Predicted vs observed screening | Predicted/observed (95% CI) |
| --- | --- | --- | --- | --- |
| Logistic regression | Rural women (home) | 0.769 (0.740–0.796) | 1.83% vs 1.62% | 1.128 (1.000–1.275) |
| Logistic regression | Urban women (transfer) | 0.771 (0.742–0.796) | 1.66% vs 1.62% | 1.026 (0.914–1.158) |
| Gradient boosting | Rural women (home) | 0.764 (0.738–0.791) | 1.77% vs 1.62% | 1.093 (0.966–1.233) |
| Gradient boosting | Urban women (transfer) | 0.762 (0.732–0.790) | 1.69% vs 1.62% | 1.045 (0.924–1.183) |

AUC difference, home minus transfer: logistic regression −0.001 (−0.014 to 0.011); gradient boosting 0.003 (−0.013 to 0.019).

![Calibration of rural predictions](calibration_urban_to_rural_sb79.png)

### Calibration intercept and slope (notebook 03)

An intercept of 0 and a slope of 1 mean perfect calibration. A slope below 1 means the predicted probabilities are too extreme.

| Model | Setting | ROC-AUC | Predicted/observed | Calibration intercept (95% CI) | Calibration slope (95% CI) |
| --- | --- | --- | --- | --- | --- |
| Logistic regression | Urban → Urban (home) | 0.782 | 0.846 | 0.179 (−0.037 to 0.356) | 0.904 (0.743 to 1.069) |
| Logistic regression | Rural → Rural (home) | 0.769 | 1.128 | −0.127 (−0.244 to 0.011) | 0.895 (0.776 to 1.013) |
| Logistic regression | Urban → Rural (transfer) | 0.771 | 1.026 | −0.027 (−0.160 to 0.090) | 0.888 (0.779 to 1.003) |
| Logistic regression | Rural → Urban (transfer) | 0.774 | 0.960 | 0.044 (−0.150 to 0.271) | 0.889 (0.730 to 1.031) |
| Gradient boosting | Urban → Urban (home) | 0.758 | 0.844 | 0.185 (−0.014 to 0.363) | 0.716 (0.590 to 0.847) |
| Gradient boosting | Rural → Rural (home) | 0.764 | 1.093 | −0.095 (−0.221 to 0.048) | 0.751 (0.664 to 0.837) |
| Gradient boosting | Urban → Rural (transfer) | 0.762 | 1.045 | −0.047 (−0.182 to 0.074) | 0.753 (0.667 to 0.843) |
| Gradient boosting | Rural → Urban (transfer) | 0.757 | 0.887 | 0.133 (−0.072 to 0.357) | 0.715 (0.590 to 0.830) |

### Calibration and flagging by wealth (rural test women, notebook 03)

| Wealth quintile | Women | Screened | Observed | Predicted/observed, LR home → transfer | Screened women flagged (top 20%), LR home → transfer | ROC-AUC within group (LR home) |
| --- | --- | --- | --- | --- | --- | --- |
| Poorest | 21,035 | 150 | 0.87% | 1.14 → 0.98 | 34% → 29% | 0.743 |
| Poorer | 20,797 | 219 | 1.49% | 1.10 → 0.88 | 62% → 52% | 0.760 |
| Middle | 17,627 | 287 | 1.86% | 1.21 → 1.28 | 68% → 76% | 0.759 |
| Richer | 12,759 | 254 | 2.51% | 0.96 → 0.84 | 78% → 77% | 0.770 |
| Richest | 6,900 | 111 | 1.88% | 1.41 → 1.28 | 80% → 82% | 0.726 |

LR = logistic regression; home = trained on rural women; transfer = trained on urban women. Gradient boosting results are in `fairness_by_wealth_sb79.csv`.

![Calibration by wealth quintile](calibration_by_wealth_sb79.png)

### Recalibration with a small local sample (logistic regression, notebook 03)

| Local women | Screened in sample (median), U→R / R→U | Predicted/observed after intercept update, 95% of samples: Urban → Rural | Rural → Urban |
| --- | --- | --- | --- |
| 250 | 4 / 4 | 0.14 to 4.60 | 0.08 to 2.73 |
| 1,000 | 13 / 19 | 0.26 to 3.08 | 0.24 to 1.82 |
| 2,000 | 27 / 40 | 0.42 to 2.19 | 0.39 to 1.64 |
| 10,000 | 141 / 206 | 0.71 to 1.57 | 0.63 to 1.14 |

Before the update, predicted/observed was 1.03 (urban → rural) and 0.96 (rural → urban). With 250 women, 30% (urban → rural) and 12% (rural → urban) of samples had fewer than 2 screened women and were skipped, so the spread at small sizes is, if anything, understated. Full results, including the intercept-and-slope update, are in `recalibration_small_samples_sb79.csv`.

![Recalibration with a small local sample](recalibration_small_samples_sb79.png)

The result files (`screening_rates_by_group.csv`, `transfer_results_sb79.csv`, `transfer_bootstrap_95ci_sb79.csv`, `calibration_urban_to_rural_sb79.png` and the notebook 03 files listed below) contain only aggregate numbers. No individual-level NFHS-5 data is included.

## How to run

1. Register with The DHS Program and download the India 2019–21 (NFHS-5) individual recode in Stata format (`IAIR7EFL.DTA`).
2. Install the packages: `pip install -r requirements.txt`
3. Open the notebooks in Jupyter. In the first code cell, set `FOLDER` to the folder that holds `IAIR7EFL.DTA`.
4. Run the cells from top to bottom. Results are saved to `FOLDER/results/`.

## Repository structure

```
01_screening_rates.ipynb            weighted screening rates by group
02_urban_to_rural_transfer.ipynb    urban-to-rural transfer experiment
screening_rates_by_group.csv        screening rates (from notebook 01)
transfer_results_sb79.csv           model scores for each setting (notebook 02, Cell 3)
transfer_bootstrap_95ci_sb79.csv    95% cluster-bootstrap intervals (notebook 02, Cell 4)
calibration_urban_to_rural_sb79.png calibration plot (notebook 02, Cell 5)
03_calibration_fairness_recalibration.ipynb   calibration, wealth groups, recalibration
transfer_results_4settings_sb79.csv       model scores, four settings (notebook 03, Cell A)
calibration_intercept_slope_sb79.csv      calibration intercept and slope (Cell B)
fairness_by_wealth_sb79.csv               results by wealth quintile (Cell C)
calibration_by_wealth_sb79.png            plot by wealth quintile (Cell C)
recalibration_small_samples_sb79.csv      recalibration with local samples (Cell D)
recalibration_small_samples_sb79.png      recalibration plot (Cell D)
requirements.txt
LICENSE
```

## Limitations

- Screening is self-reported.
- The survey is cross-sectional, so the results show associations, not causes.
- The models use only social and demographic predictors; they are suited to finding groups, not to decisions about individuals.
- One train/test split was used; the bootstrap intervals cover variation in the test set only.
- Mobile phone ownership and internet use were recorded for only about 15% of women.
- The share of screened women flagged by wealth group has no confidence interval, so small differences between the home and transfer models should not be over-read.
- The richest rural group is small (111 screened women), so its intervals are wide.

## Next steps

- Survey-weighted logistic regression (odds ratios) for the factors associated with screening
- Transfer across states, a harder kind of shift
- Group-specific cut-offs or group-wise recalibration, and how they change who is flagged
- The same analysis for breast cancer screening (`OUTCOME = "sb80"`)

## Data use and acknowledgements

Data from NFHS-5 (IIPS and ICF), accessed through The DHS Program under an approved data-use registration for the project *"Factors associated with breast and cervical cancer screening uptake among women in India: a machine learning analysis of urban–rural differences"*. No attempt was made to identify respondents, and only aggregate results are shown.

I used an AI assistant (Claude) to help write and review the code. I ran all analyses myself and checked the overall screening rate against the official NFHS-5 figure (about 2%).

## License

Code: MIT License (see `LICENSE`). The NFHS-5 data are not covered by this license and remain subject to the DHS terms of use.
