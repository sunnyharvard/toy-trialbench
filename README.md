# Clinical Trial (TrialBench)

This repo analyzes two TrialBench tasks, mortality-event-prediction and trial-duration-forecasting. The data archive is included in `data/tasks.zip`.
Run the notebook to extract, explore, and generate figures.

## Structure
- `data/tasks.zip` – the two task datasets (zipped to keep the repo light)
- `notebooks/analysis.ipynb` – extracts data, runs PCA & k-means, saves plots
- `figures/` – output figures (created by the notebook)

## How to use
1. Open `notebooks/analysis.ipynb` (locally or in Google Colab).
2. Run all cells; the first cell will extract `data/tasks.zip` into `data/`.
3. Figures are saved into `figures/`.
