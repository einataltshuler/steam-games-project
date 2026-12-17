# Steam Games Project

**BUS 3392A**  
**Einat Altshuler and Pakeila Haywood**

This project explores the Steam games dataset using Python and Google Colab. Our analysis compares game popularity, genres and categories, release years, reviews, recommendations, playtime, and estimated ownership.

## Files

- `steam_project_einataltshuler.ipynb`: Main data exploration and analysis.
- `PakeilaBranch (1).ipynb`: Graph of median positive reviews by release year.
- `Untitled11.ipynb`: Initial dataset import.

## Dataset

The analysis uses a saved copy of `steam_games.csv`:

[Download the saved dataset](https://drive.google.com/file/d/17vE0vJaMsvC3iHtqCY1QbLZAy4jz8Nc4/view?usp=sharing)

The dataset changes over time. The saved copy contains 154,311 rows and 42 columns.

## Running the notebooks

1. Open the desired notebook in Google Colab.
2. Download the saved CSV from the link above and place it in the root of your Google Drive (`My Drive`).
3. In Colab, run the Drive-mounting cell and allow access.
4. For the main analysis notebook, run all cells. It reads the CSV from `/content/drive/MyDrive/steam_games.csv`.
5. Pakeila's graph notebook currently downloads the latest dataset from Kaggle. To reproduce the saved results, replace its download and CSV-loading cells with the Drive-mounting and CSV-loading cells from the main analysis notebook, then run the graph cell.
