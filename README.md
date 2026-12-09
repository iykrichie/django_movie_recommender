# Movie Recommender (Django)

A movie recommender built as a Django web app, using a film metadata catalogue: genres, language, release year, plot overview, and average rating and vote count.

> **Status: work in progress.** This repository currently holds the dataset and project entry point only. The Django project package (`recommender/`: settings, URLs, views and the recommendation logic) hasn't been uploaded yet, so the app won't run from this repo as it stands.

## Data

[`movies.csv`](movies.csv) has one row per film:

| Column | Description |
| :--- | :--- |
| `imdb_id` | IMDb identifier |
| `genres` | Space-separated genre tags |
| `original_language`, `release_date` | Language code and release year |
| `original_title`, `overview` | Title and plot summary |
| `vote_average`, `vote_count` | Average rating and number of votes |
| `poster_path` | Poster image path |

## Stack

Python · Django · pandas · NumPy · Pillow

## Run (once the project package is added)

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```
