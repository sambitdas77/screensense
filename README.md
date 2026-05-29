# ScreenSense - Personal Digital Behaviour Analyzer

ScreenSense is a local-first ML project that analyzes personal Google Takeout data to make digital behavior patterns visible.

The core idea: you are the dataset. You export your own YouTube, Google Search, and browser history, then ScreenSense parses it locally, models attention patterns, and explains how recommendation systems can infer what you are likely to consume next.

## Planned Features

- Attention Timeline: detect long sessions, drift, and attention-collapse points.
- Content DNA: cluster video titles, searches, and page titles into behavioral interest groups.
- Algorithm Simulator: predict likely next content categories from recent history.
- Dopamine Loop Detector: find recurring high-frequency consumption bursts.
- Digital Health Score: weekly score built from intentionality, depth, timing, diversity, session length, and repeat behavior.

## Architecture

```text
Google Takeout data
        |
Data parser and cleaner
        |
Feature engineering pipeline
        |
ML models
        |
FastAPI backend
        |
React dashboard
```

## Project Structure

```text
data/
  raw/          private exports, ignored by git
  processed/    derived local datasets, ignored by git
notebooks/      exploration and model-building notebooks
src/            parser, feature engineering, and ML modules
api/            FastAPI service
frontend/       React dashboard
```

## Data Privacy

This project is designed to run locally. Raw Google Takeout exports should stay in `data/raw/` and should not be committed.

## First Data Import

Download a JSON export from [Google Takeout](https://takeout.google.com/), including:

- YouTube and YouTube Music history
- My Activity
- Optional Chrome browsing history

After extraction, place the exported folders under `data/raw/`.

