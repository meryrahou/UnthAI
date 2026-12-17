# UnthAI - Algerian Food Scene Sentiment Analysis

Aspect-based sentiment analysis of social media comments about Algerian restaurants (Darja, Arabic, French and English), from data collection to a restaurant-owner dashboard.

## What it does

1. **Collection**: scrapes TikTok comments about Algerian food content with Playwright (JSON interception).
2. **Preprocessing**: merges, cleans and normalizes comments (text normalization, emoji mapping, tag removal) and labels which restaurant each comment is about.
3. **Annotation**: an AI-assisted web annotation tool for the team, pre-labelled by a MARBERT classifier (appreciation / complaint / none), later extended to multi-label annotation across six aspects: food, service, place, delivery, price, treatment.
4. **Solution**: a dashboard for restaurant owners (FastAPI + React) that shows brand health, per-aspect sentiment, trends, post-level analysis and action cards, with a DziriBERT-based aspect-based sentiment (ABSA) model behind the processing and "Lab" prediction endpoints.

A lighter, deployable copy of the dashboard lives in [UnthAI_Demo](https://github.com/meryrahou/UnthAI_Demo).

## Tech stack

- **Data / NLP**: Python, pandas, Playwright (+ playwright-stealth), emoji, scikit-learn, PyTorch, Hugging Face Transformers (`UBC-NLP/MARBERT`, `alger-ia/dziribert`), Jupyter
- **Backend**: FastAPI, Uvicorn, JWT auth (python-jose, passlib)
- **Frontend**: React + Vite, Recharts, D3 word cloud

## Project structure

```
01_collection/        full_collection.py (TikTok scraper) + research/ (earlier scraping experiments)
02_preprocessing/     01_merge_datasets.py … 07_extract_emojis.py, 08_preprocessing_pipeline.ipynb,
                      PREPROCESSING_GUIDE.md, dataset.csv, dataset_preprocessed.csv
03_annotation/        annotation tool, MARBERT training/inference (06_train_inference.py),
                      annotation partitions, team_toolkit/ (launcher + README_TEAM.md),
                      marbert_unthai_bootstrapped.pt.part_* (model weights split into 4 parts)
Solution/             dashboard: backend/ (FastAPI app, services, data, model notebook) and frontend/ (React)
                      + SOLUTION_DESCRIPTION.md and data-retrieval helper scripts
sentimentdziribert_final.ipynb   DziriBERT sentiment notebook
*.zip                 archived datasets (Initial dataset - Final Dataset.zip, tiktok_final_dataset.csv.zip)
```

## Run it locally

### 1. Collection and preprocessing

```bash
python3 -m venv venv && source venv/bin/activate
pip install pandas playwright playwright-stealth emoji scikit-learn torch transformers tqdm fastapi uvicorn jupyter
playwright install chromium

python 01_collection/full_collection.py          # gather new comments
# then run 02_preprocessing/01_…07_*.py in order, and 08_preprocessing_pipeline.ipynb
```

See [`02_preprocessing/PREPROCESSING_GUIDE.md`](02_preprocessing/PREPROCESSING_GUIDE.md) for the cleaning rules and categories.

### 2. Annotation

```bash
cd 03_annotation
cat marbert_unthai_bootstrapped.pt.part_* > marbert_unthai_bootstrapped.pt   # rebuild the model once
cd ..
python3 03_annotation/06_train_inference.py --input 03_annotation/data_partitions/annotation_part_2.csv --predict_only
cd 03_annotation/team_toolkit && ../../venv/bin/python launcher.py
```

The tool opens at http://localhost:8000. Details: [`03_annotation/README.md`](03_annotation/README.md) and [`03_annotation/team_toolkit/README_TEAM.md`](03_annotation/team_toolkit/README_TEAM.md).

### 3. Dashboard (`Solution/`)

```bash
# Backend: http://localhost:8001 (API docs at /docs)
cd Solution/backend
python3.11 -m venv venv && source venv/bin/activate   # tested with Python 3.11
pip install -r requirements.txt
export SECRET_KEY=...          # JWT signing key; a temporary random key is used if unset
uvicorn app.main:app --port 8001

# Frontend (another terminal): http://localhost:5173
cd Solution/frontend
npm install
npm run dev
```

- The frontend calls the backend at `http://localhost:8001` (hard-coded in `src/`).
- On startup the backend loads the `alger-ia/dziribert` base model from Hugging Face (downloaded on first run, about 500 MB). If that fails, it logs a warning and keeps serving.
- The ABSA model weights (`Solution/backend/model/dziribert_absa-2.pt`) are **not** in the repository (`*.pt` is git-ignored). Without them the API and login still work, but the processing step (`POST /api/process-data`), which builds the per-restaurant `data/processed_<name>.csv` files the dashboard reads, and the Lab prediction endpoint fail, so the dashboard pages stay empty. For a dashboard that runs without the model, use UnthAI_Demo.
- Login: the restaurant name must exist in the dataset (`source_name` column of `Solution/backend/data/FinalDataset.csv`); the demo password is set in `Solution/backend/app/main.py`.

## Status

Team project, January–March 2026. Research and prototype code; no longer actively developed.
