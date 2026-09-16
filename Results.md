# Results

All the numbers are reproduced by the `pipeline` job of the CI on every push, and match the [report](https://github.com/BnRomain/himalayan-expedition-success/blob/main/docs/report-fr.pdf). The figures are in [`docs/figures/`](https://github.com/BnRomain/himalayan-expedition-success/tree/main/docs/figures).

## 📊 Accuracy

| Evaluation | Accuracy |
| --- | --- |
| Baseline (majority class) | 55.0 % |
| Holdout (80 / 20 split, 2,273 test expeditions) | 69.7 % |
| **5-fold cross-validation** | **69.3 % ± 1.1 %** (folds: 68.2, 69.4, 67.9, 70.7, 70.0) |
| Tuned model ($C = 3$), same holdout set | 69.6 % |

In cross-validation, the precision is 75 % (three out of four expeditions predicted as successes actually are), the recall 66 % and the ROC-AUC 0.747. The confusion matrix from out-of-fold predictions is balanced, without a bias towards one class.

![Confusion matrix](https://raw.githubusercontent.com/BnRomain/himalayan-expedition-success/main/docs/figures/07_matrice_confusion.png)

## 🧮 Coefficients

Inputs are standardized or 0/1, so the coefficients (log-odds) compare with each other.

| Predictor | Coefficient |
| --- | --- |
| `o2used` (supplemental oxygen) | +2.03 |
| `comrte` (commercial route) | +1.39 |
| `totmembers` | +0.26 |
| `peakid_Autre` (other peaks) | +0.13 |
| `year` | +0.10 |
| `tothired` | +0.08 |
| `season_Spring`, `season_Summer` | +0.02 |
| `ratio_hired` | +0.02 |
| `peakid_BARU` (Baruntse) | −0.19 |
| `peakid_LHOT` (Lhotse) | −0.19 |
| `season_Winter` | −0.20 |
| `peakid_DHA1` (Dhaulagiri) | −0.37 |
| `peakid_MAKA` (Makalu) | −0.70 |
| `peakid_CHOY` (Cho Oyu) | −0.84 |
| `peakid_MANA` (Manaslu) | −1.63 |
| `peakid_EVER` (Everest) | −1.97 |

![Coefficients](https://raw.githubusercontent.com/BnRomain/himalayan-expedition-success/main/docs/figures/09_coefficients.png)

Three lessons:

* **Oxygen dominates**, followed by the commercial route. These two levers crush everything else and confirm the exploration.
* The peak coefficients read **relative to Ama Dablam**, one of the most accessible peaks, so the most marked ones are negative: Everest and Manaslu come out as the hardest.
* **`ratio_hired` collapses** to +0.02. Clear on its own (49 % to 64 % of success across its bins), it loses its power once `o2used` and `comrte` are present: well-supported expeditions are also the ones that take oxygen and go through an agency. A variable useful alone can become useless next to others.

## 🔍 The figures

![Oxygen per peak](https://raw.githubusercontent.com/BnRomain/himalayan-expedition-success/main/docs/figures/08_oxygene_par_sommet.png)

Without oxygen the peak decides everything (51 % on Cho Oyu, 6 % on Everest); with oxygen the curve stays between 67 and 88 % whatever the peak. The value of oxygen grows with the difficulty.

![Sherpas versus members](https://raw.githubusercontent.com/BnRomain/himalayan-expedition-success/main/docs/figures/03_sherpas_vs_membres.png)

Reading a column from bottom to top (a fixed team size), the success rate rises with the number of hired staff, while the rows stay flat: the proportion of support staff matters, which inspired `ratio_hired`.

## 🚧 The two traps

* **Data leakage**: `camps` correlates with success (0.28) but measures how high the expedition climbed. Keeping it would predict the result with part of the result. It is excluded.
* **Confounding**: the apparent oxygen and season interaction was a reflection of the peak: Everest takes oxygen and is climbed in spring. Correlation is not causation, and the peak, already in the model, carries the real signal.

## 💡 Ideas to go further

* The **altitude of the peak** as a continuous predictor, instead of the one-hot encoding of eight peaks.
* A non-linear model (random forest, gradient boosting) to check whether finer interactions exist, while staying vigilant about leakage.
* Weather, physical condition and the decisions of the summit day are not in the data: the remaining 30 % of errors are largely irreducible with these columns.
