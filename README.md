# 🎬 Movie Recommendation System

A content-based movie recommendation system built with **FastAPI** (backend) and **Streamlit** (frontend), using **NLP (TF-IDF + cosine similarity)** to suggest similar movies, with live posters and metadata pulled from **TMDB**.

## Features

- 🔍 **Search by keyword** — type a movie title and get autocomplete suggestions plus matching results
- 📄 **Movie details page** — overview, genres, release date, poster, and backdrop (via TMDB)
- ✅ **TF-IDF based recommendations** — finds similar movies using content similarity on a precomputed TF-IDF matrix
- 🎭 **Genre-based recommendations** — fallback/secondary suggestions using TMDB's discover API
- 🏠 **Home feed** — trending, popular, top rated, now playing, and upcoming movies
- ⚡ Clean two-part architecture: FastAPI serves the data/ML logic, Streamlit handles the UI

## Tech Stack

| Layer | Tools |
|---|---|
| Backend API | FastAPI, Uvicorn, httpx |
| Frontend | Streamlit |
| NLP / ML | scikit-learn (TF-IDF), NumPy, SciPy |
| Data | Pandas, precomputed `.pkl` files |
| External Data | TMDB API |

## Project Structure

```
Movies/
│
├── main.py                # FastAPI backend (API routes, TF-IDF logic, TMDB integration)
├── app.py                 # Streamlit frontend (UI, search, details, recommendations)
├── requirements.txt       # Python dependencies
├── .env                   # Environment variables (TMDB_API_KEY) — not committed
├── .gitignore
├── df.pkl                 # Preprocessed movie dataframe
├── indices.pkl            # Title → index mapping for TF-IDF lookups
├── tfidf.pkl              # Fitted TF-IDF vectorizer
├── tfidf_matrix.pkl       # Precomputed TF-IDF matrix (movie vectors)
├── movies_metadata.csv    # Raw movie metadata dataset
└── README.md
```

## How It Works

1. **Offline preprocessing** (done ahead of time, results stored in the `.pkl` files):
   - Movie metadata is cleaned and combined into a single text feature.
   - A `TfidfVectorizer` is fit on this text to build `tfidf_matrix.pkl` and `tfidf.pkl`.
   - `indices.pkl` maps each movie title to its row index in the matrix, for fast lookup.

2. **At runtime**, `main.py`:
   - Loads all four `.pkl` files on startup.
   - Given a movie title, finds its TF-IDF vector and computes cosine similarity against all other movies to rank recommendations.
   - Calls the **TMDB API** to fetch posters, overviews, genres, and home-feed categories (trending/popular/etc.).
   - Exposes everything through REST endpoints.

3. `app.py` (Streamlit) calls these endpoints to render the search bar, poster grids, and the movie details page with both TF-IDF and genre-based recommendations.

## API Endpoints (FastAPI)

| Method | Endpoint | Description |
|---|---|---|
| GET | `/health` | Health check |
| GET | `/home` | Home feed (trending/popular/top_rated/now_playing/upcoming) |
| GET | `/tmdb/search` | Keyword search against TMDB (raw results) |
| GET | `/movie/id/{tmdb_id}` | Movie details by TMDB ID |
| GET | `/recommend/genre` | Genre-based recommendations for a TMDB ID |
| GET | `/recommend/tfidf` | TF-IDF based recommendations by title |
| GET | `/movie/search` | Bundle: details + TF-IDF recs + genre recs for a query |

## Setup & Installation

### 1. Clone the repository
```bash
git clone https://github.com/Ganeshpawar06/Movie-recommendation-system.git
cd Movie-recommendation-system
```

### 2. Create and activate a virtual environment
```bash
python -m venv .venv
.venv\Scripts\activate      # Windows
source .venv/bin/activate   # macOS/Linux
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Configure environment variables
Create a `.env` file in the project root:
```
TMDB_API_KEY=your_tmdb_api_key_here
```
Get a free API key from [TMDB](https://www.themoviedb.org/settings/api).

### 5. Run the FastAPI backend
```bash
uvicorn main:app --reload
```
The API will be available at `http://127.0.0.1:8000` (interactive docs at `/docs`).

### 6. Run the Streamlit frontend
In a separate terminal (with the same virtual environment activated):
```bash
streamlit run app.py
```

> **Note:** By default, `app.py` points to a deployed API URL. To use your local backend, update `API_BASE` in `app.py` to `http://127.0.0.1:8000`.

## Dataset

This project uses [The Movies Dataset](https://www.kaggle.com/datasets/rounakbanik/the-movies-dataset) (`movies_metadata.csv`) for building the content-based TF-IDF model, combined with live data from TMDB for posters and up-to-date details.

## Future Improvements

- Add collaborative filtering (user-based recommendations)
- Cache TMDB responses to reduce API calls
- Add user ratings / watchlist functionality
- Deploy frontend and backend together with Docker

## License

This project is licensed under the terms of the LICENSE file included in this repository.
