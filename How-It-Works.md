# How it works

Five numbered scripts in `src/`, one per step of the course, to run in order. Each decision is documented in a comment next to the code, with the number that supports it.

## 1. Exploration (`01_exploration.py`)

The 65 raw columns are reduced to the 20 variables selected by a reference Kaggle notebook (Muhammed Ali Yilmaz, *Himalayan Climb Prediction with ML/DL*), renamed to readable names. Among them, seven describe the outcome and are flagged as leakage. For the others, the script measures the signal:

| Candidate | Evidence | Decision |
| --- | --- | --- |
| `o2used` | 80 % of success with oxygen, 45 % without | kept, strongest signal |
| `comrte` (commercial route) | 66 % against 44 % | kept |
| `tothired` (hired staff) | 4.0 on average when successful, 2.1 when not | kept |
| `totmembers` | 6.9 against 5.2 | kept |
| `season` | spring 57 %, autumn 54 %, winter 43 %, summer 38 % | kept |
| `year` | 2005 against 2001: progress over time | kept |
| `peakid` | Ama Dablam 71 %, Baruntse 38 % | kept, one-hot of the 8 most attempted peaks plus "Other" |
| `camps` | 2.6 against 1.8, but leakage (see below) | kept at this stage, excluded from the model |
| `primary_route` | 1,272 distinct values | rejected |
| `expedition_nation` | 100 values, weak link | rejected |
| `host_country` | 80 % Nepal | rejected |
| `rope` | no signal, 84 % of zeros | rejected |
| `bcdate` | 14 % missing, redundant with season and year | rejected |

## 2. Wrangling (`02_wrangling.py`)

1. **Cleaning**: the 2 expeditions with an unknown season and the 63 without any member are removed (the Sherpa ratio would divide by zero). 11,362 expeditions remain, a loss of 0.6 %.
2. **Selection**: the 8 predictors and the target.
3. **Encoding**: booleans to 0/1, `ratio_hired = tothired / totmembers`, `peakid` reduced to the 8 most attempted peaks plus "Autre" (other), then one-hot encoding of `season` and `peakid` with `drop_first=True`. The dropped categories are the references: autumn for the season, Ama Dablam for the peak. Every coefficient of the model reads relative to them.
4. **No standardization here**: the mean and the standard deviation must be computed on the training set only, so the scaling lives inside the model pipeline.

The script writes `data/exped_depart.csv` (the 21 renamed columns before cleaning) and `data/exped_clean.csv` (19 columns, ready for the model).

## 3. Visualisation (`03_visualisation.py`)

Five figures, each with a single message and its y axis starting at zero:

| Figure | Message |
| --- | --- |
| `01_effet_oxygene` | supplemental oxygen almost doubles the success rate (45 % to 80 %) |
| `02_interaction_o2_saison` | the oxygen effect looks different by season: +46 points in spring, about zero in winter (an apparent interaction, refuted in step 4) |
| `03_sherpas_vs_membres` | at equal team size, success rises with the number of hired staff: the proportion counts, not the raw size (cells with fewer than 20 expeditions are masked) |
| `04_correlations` | the linear correlations with the target (`o2used` 0.32, `camps` 0.28, `comrte` 0.22) and between predictors (`tothired` and `totmembers` at 0.58) |
| `08_oxygene_par_sommet` | peaks sorted by difficulty, two curves: with oxygen the curve stays high and flat (67 to 88 %), without oxygen it collapses (51 % on Cho Oyu to 6 % on Everest). The gap, the value of oxygen, widens with the difficulty |

## 4. Handcrafted features (`04_feature_engineering.py`)

For each feature, a hypothesis, a test against the data, a decision:

| Feature | Hypothesis | Test | Decision |
| --- | --- | --- | --- |
| `ratio_hired` | the proportion of hired staff matters more than their number | 49 % of success below 0.5, 64 % between 0.5 and 1 | **kept** |
| `o2used x season` | the oxygen effect depends on the season | 40 "winter + oxygen" and 9 "summer + oxygen" expeditions only; oxygen is used on 76 % of Everest expeditions, 88 % of which take place in spring: "spring + oxygen" is 68 % Everest | **rejected**: confounded by the peak, which `peakid` already carries |
| `rope_bool` | fixed rope means a better prepared expedition | 55 % without, 54 % with; the rope is fixed during the climb (leakage) and the zeros probably mean "not recorded" | **rejected** |

## 5. Logistic regression (`05_regression.py`)

The predictors are the 17 columns of the clean dataset minus the target and `camps`. The model is a scikit-learn `Pipeline`: a `ColumnTransformer` standardizes the four continuous columns (`tothired`, `totmembers`, `year`, `ratio_hired`) and passes the 0/1 columns through, then a `LogisticRegression`. Because the scaler is inside the pipeline, it is refitted on the training part of every split: the evaluation data never leaks into the preprocessing.

1. **Holdout versus cross-validation**: a single stratified 80/20 split gives 69.7 %, a 5-fold stratified cross-validation gives 69.3 % ± 1.1 %. The holdout falls inside the interval: the score owes nothing to a lucky split.
2. **Tuning**: `GridSearchCV` over the regularization $C$ (0.001 to 100), by cross-validation on the training set only. The best value, $C = 3$, scores 69.6 % on the untouched holdout set: no gain over the default $C = 1$. A well-posed logistic regression has little to tune.
3. **Final model**: the confusion matrix is computed from out-of-fold predictions (`cross_val_predict`), and the coefficients from a fit on the whole dataset with the tuned $C$.
