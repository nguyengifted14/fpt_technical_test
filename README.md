# Running the code

Use Python 3.10 or later.

Install dependencies:

```bash
python -m pip install notebook numpy pandas matplotlib seaborn lightgbm catboost
```

Place the separately supplied input files in `C:\test_input` using
the filenames expected by the loading cell.

Start Jupyter from this folder:

```bash
python -m notebook
```

Open `forecasting.ipynb` and run the cells from top to bottom.
The export cell writes `forecast.csv` into the working directory.

Data, assessment materials, reports, forecasts and saved outputs are
excluded from this repository.
