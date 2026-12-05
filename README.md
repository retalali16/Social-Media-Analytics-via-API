# Advanced Social Media Analytics via API

A data engineering pipeline that collects, transforms, and analyzes social media data from Twitter/X and YouTube. It computes daily engagement metrics and identifies top posts, demonstrating API integration, ETL (Extract-Transform-Load), and social media analytics.

## Features

- Fetch posts with the **Twitter API v2** (Bearer Token)
- Fetch videos and metadata with the **YouTube Data API v3**
- Transform both sources into a unified **pandas DataFrame**
- Save the combined dataset as CSV
- Compute aggregated metrics:
  - Daily engagement (likes, comments, shares/views)
  - Top posts by engagement

## Tech Stack

Python · pandas · requests · Google API Client · Twitter API v2 · YouTube Data API v3

## Setup

1. Open `data-engineer-intern.ipynb` in Jupyter or Kaggle.
2. Replace the placeholders `YOUR_YOUTUBE_API_KEY` and `YOUR_TWITTER_BEARER_TOKEN` with your own credentials (or load them from environment variables). Never commit real keys.
3. Run the cells in order.
