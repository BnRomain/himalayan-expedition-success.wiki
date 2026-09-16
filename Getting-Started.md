# Getting started

## 📦 Installation

Requires Python 3.12. The dataset is included in the repository (`data/exped.csv`, 5.8 MB).

```bash
git clone https://github.com/BnRomain/himalayan-expedition-success.git
cd himalayan-expedition-success
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt    # add requirements-dev.txt for the tests and Ruff
```

## ▶️ Running the pipeline

```bash
python src/01_exploration.py
python src/02_wrangling.py
python src/03_visualisation.py
python src/04_feature_engineering.py
python src/05_regression.py
```

The whole pipeline runs in under a minute. The scripts locate the data and the figures from the repository root, so they run from any working directory.

| Script | Reads | Writes |
| --- | --- | --- |
| `01_exploration.py` | `data/exped.csv` | console only: shapes, missing values, success rates, the selected features |
| `02_wrangling.py` | `data/exped.csv` | `data/exped_depart.csv`, `data/exped_clean.csv` (both ignored by Git) |
| `03_visualisation.py` | `data/exped.csv` | five figures in `docs/figures/` |
| `04_feature_engineering.py` | `data/exped.csv` | two figures, the proof of the confounding in the console |
| `05_regression.py` | `data/exped_clean.csv` | the scores and the coefficients in the console, two figures |

Only the last script depends on another one: run `02_wrangling.py` first.

## 🧪 Tests and lint

```bash
python -m pytest -v                # 6 end-to-end tests, coverage report
ruff check .
ruff format --check .
```

The tests run each script in-process and check its outputs: the printed row counts, the columns and the balance of `data/exped_clean.csv`, the proof of the confounding, the figures written, and for the regression the accuracy above the baseline (holdout and cross-validation within 3 points of each other), the sign and the size of the main coefficients, and the absence of `camps` among the predictors.

## 📄 Report and slides

The report is written in LaTeX with the figures of `docs/figures/`. It compiles from `docs/` with any LaTeX distribution, for example [Tectonic](https://tectonic-typesetting.github.io/), which downloads the packages it needs:

```bash
cd docs
tectonic report-fr.tex             # or latexmk -pdf report-fr.tex
```

The five slides of the defence are [`docs/slides-fr.pptx`](https://github.com/BnRomain/himalayan-expedition-success/blob/main/docs/slides-fr.pptx), and the talk script, slide by slide with the answers prepared for the jury, is [`docs/talk-script-fr.md`](https://github.com/BnRomain/himalayan-expedition-success/blob/main/docs/talk-script-fr.md).
