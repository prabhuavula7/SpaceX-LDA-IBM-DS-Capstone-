## Data Science Capstone (Coursera)

Simple overview of this workspace. It contains Jupyter notebooks for data collection, EDA/visualization, geospatial analysis, and a small Dash app for SpaceX launch data.

### Contents
- `edadataviz.ipynb` — Exploratory data analysis and visualization
- `jupyter-labs-eda-sql-coursera_sqllite.ipynb` — EDA with SQLite
- `jupyter-labs-spacex-data-collection-api.ipynb` — SpaceX API data collection
- `jupyter-labs-webscraping.ipynb` — Web scraping exercises
- `lab_jupyter_launch_site_location.ipynb` — Launch site/geospatial analysis
- `SpaceX_Machine Learning Prediction_Part_5.ipynb` — ML for launch success
- `spacex_dash_app.py` — Dash app to visualize SpaceX launches
- `spacex_launch_dash.csv` — Dataset for the Dash app
- `my_data1.db` — SQLite database used in SQL/EDA
- `ds-capstone-template-coursera.pdf` — Course template (report)

### Quick start
- Install packages (example):
```bash
pip install jupyter pandas numpy matplotlib seaborn plotly dash scikit-learn requests beautifulsoup4
```

- Open notebooks:
```bash
jupyter notebook
```

- Run the Dash app:
```bash
python spacex_dash_app.py
```
Then open `http://127.0.0.1:8050/` in your browser.

### Notes
- Some notebooks expect `spacex_launch_dash.csv` and/or `my_data1.db` in this folder.
- For API notebooks, ensure internet access (and any keys if needed).
