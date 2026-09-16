# Project overview

## 📚 Context

The project is the assessment of the **Introduction to Data Processing** course of the MAM3 year (Applied Mathematics and Modeling) at Polytech Nice Sophia, Université Côte d'Azur, taught by Lionel Fillatre. It is a one-week Kaggle project, from June 1 to June 5, 2026, in pairs: pick a dataset, ask a business question, and go through the whole chain: wrangling, visualisation, handcrafted features, a model, and a 5-slide data storytelling defence with a report.

## 🏔️ Dataset

*Himalayan Expeditions* on Kaggle (siddharth0935), derived from **The Himalayan Database**, the expedition archives of Elizabeth Hawley: 11,425 expeditions to the peaks of Nepal since 1905, described by 65 columns (peak, year, season, nationality, route, number of members and hired staff, oxygen, camps, fixed rope, outcome, deaths...).

The target is `success1`, renamed `success`: did the expedition reach the main summit? It is almost balanced, 55 % of successes against 45 % of failures, so the accuracy is a fair metric and a naive model that always predicts "success" scores 55 %.

The dataset is committed in `data/exped.csv` so that the pipeline runs from a fresh clone, in the CI included. The Kaggle page gives the terms of use of the data.

## 🎯 The business question

> Can we predict whether an expedition will reach the summit, from the information known **before departure**?

An agency, an insurer or an expedition leader would like to estimate their chances while the team, the equipment and the strategy can still be adjusted. Since the answer is success or failure, it is a binary classification, treated with a **logistic regression**: a model whose coefficients can be read, which serves the goal of understanding the factors of success.

## 🚧 The central constraint: no data leakage

Many columns describe what happened *during* or *after* the expedition: members who summited, deaths, summit date, total days, reason for termination, highest point reached. Using them would predict the result with the result. All of them are excluded, and so is `camps`, the number of high camps: on Everest the success rate jumps from 22 % with 2 camps to 71 % with 3, because the final push starts from camp 4. The variable measures how high the expedition climbed, not how well it prepared.

## 🧭 Principle

```text
data/exped.csv (11,425 rows, 65 columns)
        ↓ 01_exploration: 20 variables of a reference notebook, leakage flagged, signal measured
        ↓ 02_wrangling: 8 predictors + target, cleaning, encoding, ratio_hired  →  data/exped_clean.csv
        ↓ 03_visualisation: five figures, one message each
        ↓ 04_feature_engineering: three features tested, one kept
        ↓ 05_regression: Pipeline(StandardScaler, LogisticRegression), cross-validation, grid search
   69.3 % of accuracy, oxygen +2.03, commercial route +1.39
```

## 👥 Team

| Member | Scripts | Defence |
| --- | --- | --- |
| Romain Ben | exploration and wrangling (01, 02) | business goal, data description, conclusion |
| Loriziano Soave | visualisation and feature engineering (03, 04) | handcrafted features, regression |

The regression, the report and the slides were written together, each member reviewing the work of the other, on a single git branch with frequent rebases.
