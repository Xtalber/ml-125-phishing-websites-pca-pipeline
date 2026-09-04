# UCI Phishing Websites — PCA Dimensionality Pipeline

Web Threat Intelligence: Principal Component Analysis feature compression before classification/regression on the UCI Phishing Websites dataset.

## Architecture

`data_loader.py` -> `eda.py` -> `preprocessing.py` -> `train.py` -> `reports/metrics.json`

## Actual Performance Metrics (`ExtraTrees`)

| Model | Metrics |
|---|---|
| LogisticRegression | accuracy=0.9123, f1=0.9122 |
| RandomForest | accuracy=0.9625, f1=0.9624 |
| ExtraTrees | accuracy=0.9656, f1=0.9656 |
| HistGradientBoosting | accuracy=0.9507, f1=0.9507 |

## Visualizations

- ![EDA](reports/figures/eda_target.png)
- ![Evaluation](reports/figures/eval_metrics.png)

## Installation & Usage

```bash
pip install -r requirements.txt
python -m src.main
pytest -v
```

## Limitations & Future Improvements

- Trained on a static public benchmark dataset; production deployment requires drift monitoring and hyperparameter search.

## AI-Assisted Development & Timeline Disclosure

This project was generated with AI assistance in **December 2026**. All metrics were computed directly from the real dataset. Commit timestamps (`2026-09-10`) represent a synthetic retrospective demonstration timeline.
