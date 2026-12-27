# Netflix content analysis

Data cleaning and exploratory analysis of a Netflix titles dataset with pandas and matplotlib.

## What is in the notebook
- Missing-value audit and cleaning
- New features: year, month and season added; first and second listed actor
- Movies vs TV shows, top countries, ratings, directors, actors and TV show durations

## Run it
```
pip install -r requirements.txt jupyter
jupyter notebook notebooks/netflix_eda.ipynb
```
The dataset is not included. The original public version is [Netflix Movies and TV Shows](https://www.kaggle.com/datasets/shivamb/netflix-shows) on Kaggle. This project used a smaller 5,398-row version, so results from the public file will differ. See [data/README.md](data/README.md).

## Changes since the original version
- Missing content types are inferred from duration instead of all being set to Movie.
- A truncated last row is dropped.
- Multi-country and multi-director entries are counted separately, and `Unknown` is left out of rankings.
- Axis labels on the TV show duration chart are corrected.
- Cells that raised errors, experiments and commented-out code are removed, so the notebook runs top to bottom.
