# Can You Hear a Genre? Predicting and Clustering Music Genres from Spotify Audio Features

DATASCI 507 Final Project, University of Michigan. Author: Wan-Lin Lin.
The report (IEEE format) is `Final_Report.pdf`.

**Question.** 
1. How accurately can audio features alone classify eight genres, and which model family works best?
2. Which genres are confused, and which features matter?
3. Do KMeans clusters recover the genre labels?

**Main findings** (details in the report)
- Cleaning duplicates by track ID alone is not enough. With ID-level cleaning and a random
  split, 31.1% of test tracks have an identical-audio twin in the training set. Song-level
  cleaning keeps 5,442 of 8,000 rows and lowers the Random Forest macro-F1 from 0.728 to 0.548.
- On the cleaned data, HistGradientBoosting reaches a macro-F1 of 0.567 (random split) and
  0.526 (artist-grouped split), against 0.036 for a majority-class baseline.
- Errors concentrate between rock and country and between hip-hop and pop.
- KMeans (k = 8) recovers the genres only weakly (adjusted Rand index 0.12).

## Repository contents
| File | Description |
|---|---|
| `DataSci_507_Final_Project.ipynb` | Complete analysis notebook (data loading, EDA, duplicate audit, modeling, error analysis, feature importance, clustering, robustness) |
| `requirements.txt` | Python packages |
| `Final_Report.pdf` | Project report |

## Data
Hugging Face dataset
[`maharshipandya/spotify-tracks-dataset`](https://huggingface.co/datasets/maharshipandya/spotify-tracks-dataset):
114,000 tracks, 114 genres (1,000 tracks each), 13 audio features per track.
The notebook reads it directly from Hugging Face, so **an internet connection is needed** and
no data file is stored in this repository. See the dataset card for the license and terms of use.
The analysis uses eight genres: chill, classical, jazz, hip-hop, country, rock, pop and romance.

## Setup
Tested with Python 3.12 and 3.14.

    python -m venv .venv
    .venv\Scripts\activate          # Windows   (macOS/Linux: source .venv/bin/activate)
    pip install -r requirements.txt

## How to run
1. Open the notebook in VS Code (Jupyter extension) or JupyterLab and select the environment
   created above.
2. Run all cells from top to bottom (Restart and Run All).
3. Runtime is about 8 minutes on a laptop CPU. No GPU is needed.

Tables and figures are displayed inside the notebook.

## Notebook outline
Setup and data loading, exploratory analysis, selection of the eight genres, duplicate audit and
cleaning rule, effect of duplicates (twin rate and four cleaning/splitting set-ups), EDA on the
cleaned data, classification (majority baseline, Logistic Regression, Random Forest,
HistGradientBoosting; random and artist-grouped splits), confusion analysis, permutation
importance, KMeans and PCA, robustness check on 20 random sets of eight genres, conclusions.

## Reproducibility
All random seeds are fixed (`SEED = 42`, `SEEDS = [0, 1, 2]`). With the same package versions the
results should match the report; other versions may give very small numerical differences.

## Generative AI use
A generative AI assistant was used to discuss the project scope, to draft and debug analysis code,
and to help edit the English text. All code was run by the author, all numbers in the report come
from the author's own runs, and every reference was checked by the author against the original
source.
