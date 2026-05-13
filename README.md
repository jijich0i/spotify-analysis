# Spotify Popularity Analysis

Can audio features predict song popularity on Spotify?

COGS 108 Final Project · UC San Diego · 2025 · Team Project

## Research Question

Can a song's audio features — tempo, energy, danceability, valence, loudness — predict its Spotify Popularity Index?

## Dataset

2,000 songs from Kaggle's Spotify Music Dataset (1998–2020), covering pop, hip-hop, R&B, rock, electronic, latin, and more.

## Method

- Exploratory data analysis (outlier detection, feature distributions)
- Categorical encoding of musical key and mode
- Correlation analysis across all audio feature pairs
- Linear regression and classification models

## Result

Audio features are poor predictors of popularity — R² near 0 across all features. Loudness (+0.03) and acousticness (+0.02) showed the strongest correlations. Popularity is driven by sociotechnical factors (artist fame, playlist placement, algorithmic recommendation) rather than acoustics.

## Project Structure

```
spotify-analysis/
├── notebooks/
│   └── FinalProject.ipynb
└── README.md
```
