# Predicting rain from 9 a.m. observations in Australia

**B8IS119 Big Data: Achieving Scale · CA2 · Group 9**
Zoulingyun Dan (20109928) · YunHui Wang (20112624) · Ningqian Zhang (20110384)

Using only the readings available at 9 a.m., can we predict whether more than 1 mm of rain will fall in the next 24 hours? The notebook compares a persistence rule with logistic regression, a shallow decision tree and a random forest, all built with PySpark.

## Contents

| File | Purpose |
| --- | --- |
| `CA2_Rain_Forecast.ipynb` | Preprocessing, modelling and evaluation in PySpark, saved with outputs |
| `requirements.txt` | Python packages |

## Data

Download `weatherAUS.csv` from [Rain in Australia on Kaggle](https://www.kaggle.com/datasets/jsphyg/weather-dataset-rattle-package) (145,460 rows, 23 columns). The dataset is not stored in this repository.

Place the file next to the notebook, or in `data/` or `archive/`, or set the environment variable `WEATHERAUS_CSV` to its path.

## Run

Requirements: Python 3.11 and Java 17.

```bash
pip install -r requirements.txt
jupyter lab CA2_Rain_Forecast.ipynb
```

Run the cells in order. The notebook uses Spark `local[2]` and takes about 10 minutes on a laptop. It writes row-level test predictions to `artifacts/ca2_morning_test_predictions.csv`.
