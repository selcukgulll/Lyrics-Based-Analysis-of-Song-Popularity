# DI501 Final Project - Veysel Selcuk Gul

This repository contains the final DI501 term project replication package.

## Required raw files
Before running the notebook, place these two files under `data/raw/`:

- `spotify_tracks.csv`
- `lyrics_features.csv`

The raw CSV files are not duplicated in this generated archive because they are large. The processed file `data/processed/spotgentrack_clean_english.csv` is included so the reported subset can be inspected directly.

Raw data files can be found and downloaded in: https://www.kaggle.com/datasets/saurabhshahane/spotgen-music-dataset

## Structure

- `data/raw/`: original CSV files to be added by the student
- `data/processed/`: cleaned dataset generated from the raw files
- `notebooks/`: Colab/Jupyter notebook that reproduces preprocessing, statistics, models, figures, and outputs
- `figures/`: figures used in the final report
- `outputs/`: JSON/CSV outputs used to fill report values
- `reports/`: final DOCX and PDF versions of the paper
- `requirements.txt`: Python dependencies

## Reproduction

1. Put `spotify_tracks.csv` and `lyrics_features.csv` into `data/raw/`.
2. Open `notebooks/DI501_Final_Analysis_Notebook.ipynb` in Jupyter.
3. Run all cells.
4. The notebook rebuilds the cleaned subset, runs the Mann-Whitney U test, trains the baseline/Ridge/Decision Tree models, exports figures, and saves `outputs/report_values.json`.
