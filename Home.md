# Himalayan Expedition Success

Welcome to the wiki of **Himalayan Expedition Success**, a one-week data processing project of the MAM3 year at Polytech Nice Sophia (June 2026).

The project asks whether an expedition to a Himalayan peak will reach the summit, using only what is known before it leaves, and answers with a logistic regression on the 11,425 expeditions of the *Himalayan Expeditions* dataset (Kaggle, from The Himalayan Database).

**[Repository](https://github.com/BnRomain/himalayan-expedition-success)** · **[Report (French)](https://github.com/BnRomain/himalayan-expedition-success/blob/main/docs/report-fr.pdf)**

## 🎯 In one sentence

The model reaches 69.3 % of accuracy against a 55 % baseline, oxygen and the commercial route dominate, and the project is as much about the two traps it avoids, data leakage and confounding, as about the score.

## 🛠️ Technologies

* **Python 3.12**, **pandas** (wrangling), **seaborn** and **Matplotlib** (figures), **scikit-learn** (`Pipeline`, `ColumnTransformer`, `LogisticRegression`, `StratifiedKFold`, `GridSearchCV`)
* **LaTeX** for the report, **PowerPoint** for the five slides
* **pytest**, **Ruff**, **GitHub Actions**, **Dependabot** and **CodeQL** for the quality and the automation of the repository

## 📖 Wiki pages

* **[Project overview](Project-Overview)**: context, dataset, the business question and the team.
* **[How it works](How-It-Works)**: the five steps of the pipeline, from the raw columns to the coefficients.
* **[Results](Results)**: the numbers, the figures and what they mean.
* **[Getting started](Getting-Started)**: run the scripts, the tests, rebuild the report.
* **[CI/CD & automation](CI-CD-and-Automation)**: GitHub Actions, Dependabot, CodeQL, security and community standards.

## 👥 Team

Romain Ben and Loriziano Soave, for the Introduction to Data Processing course of Lionel Fillatre.
