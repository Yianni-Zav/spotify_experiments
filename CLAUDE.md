# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A collection of independent Python Jupyter notebooks experimenting with the Spotify Web API — fetching artist data, track analytics, playlist info, etc. Each notebook is self-contained and represents a standalone experiment.

## Setup

```bash
pip install spotipy jupyter pandas
```

Spotify credentials go in a `.env` file (never committed):
```
SPOTIPY_CLIENT_ID=...
SPOTIPY_CLIENT_SECRET=...
SPOTIPY_REDIRECT_URI=...
```

Load them in notebooks with:
```python
from dotenv import load_dotenv
load_dotenv()
```

## Running Notebooks

```bash
jupyter notebook        # open browser UI
jupyter nbconvert --to script notebook.ipynb  # export as .py
```

## Architecture

Each `.ipynb` file is an independent experiment — no shared modules or cross-notebook dependencies. Notebooks are named descriptively by what they explore (e.g., `artist_top_tracks.ipynb`, `audio_features_comparison.ipynb`).

The [Spotipy](https://spotipy.readthedocs.io/) library wraps the Spotify Web API. Auth is handled via `spotipy.SpotifyClientCredentials` (for public data) or `spotipy.util.prompt_for_user_token` (for user-scoped endpoints).
