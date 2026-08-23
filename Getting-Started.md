# Getting Started

## Installation

```bash
pip install -r requirements.txt
```

Key dependencies: pandas, NumPy, Matplotlib, Seaborn, SciPy, statsmodels, yfinance, Requests, BeautifulSoup4, Plotly.

## Running the notebooks

```bash
jupyter notebook
```

Open any of the three notebooks:

- `DataScienceEcosystem.ipynb`
- `CreateandShareyourJupyterNotebook.ipynb`
- `WebScarping.ipynb`

`WebScarping.ipynb` makes live network requests (Yahoo Finance via `yfinance`, plus an HTML table scrape) and needs internet access to run end to end — expect it to fail offline or if the scraped page's structure has since changed.

## How CI validates the project

[`.github/workflows/ci.yml`](../.github/workflows/ci.yml) runs on every push and validates the structural integrity of all three notebooks (via `nbformat`). It does not execute the notebooks — so it doesn't require network access and doesn't verify that the web-scraping cells still succeed against live sites.
