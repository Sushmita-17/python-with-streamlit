# python with streamlit

# Olympics Analysis (Streamlit)

An interactive dashboard for exploring Olympic results. You pick Summer or Winter and then one of four views: medal tally, country-wise numbers, year-wise results, and a country's progress over the years.

`app.py` is the Streamlit page, `helpers.py` holds the data cleaning and analysis functions, and `notebook.ipynb` is where I worked the analysis out before building the app. The data comes from `olympics dataset.zip` (athlete_events.csv and noc_regions.csv).

## Run it

```bash
git clone https://github.com/Sushmita-17/python-with-streamlit.git
cd python-with-streamlit
pip install -r requirements.txt
```

Unzip `olympics dataset.zip` into a folder called `dataset`, so the app can find `dataset/athlete_events.csv` and `dataset/noc_regions.csv`. Then:

```bash
streamlit run app.py
```

It opens at http://localhost:8501.
