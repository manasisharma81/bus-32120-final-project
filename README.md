# Gaps in the Art Institute of Chicago's Collection: Modern and Contemporary Paintings

BUS 32120 final project.

## Audience
The Art Institute of Chicago's modern and contemporary curators and its acquisitions committee, who decide which paintings to source and acquire next with a limited budget.

## Questions
1. Whose work is in the collection? Are the paintings concentrated among a few source countries or artists, and who are the artists?
2. How was the collection built? What is the split between gifts and purchases?
3. What do visitors actually see? What share of the paintings is currently on view?

## Data (two datasets)
1. **Art Institute of Chicago API** (https://api.artic.edu/docs/): every painting in the Modern Art, Contemporary Art, and Modern and Contemporary Art departments (1,085 paintings, pulled December 7, 2026). This is the main dataset.
2. **MoMA artist list** (https://github.com/MuseumofModernArt/collection, `Artists.csv`): about 16,000 artists with gender, nationality and birth year. It is matched to the AIC paintings by artist name and adds artist gender and nationality.

## Files
| File | What it is |
|---|---|
| `Art_Institute_of_Chicago.ipynb` | The main analysis: data pull, data quality checks on both datasets, MoMA join, EDA for the three questions, feature engineering, two models (logistic and linear regression), and the conclusion. |
| `AIC_SQL_queries.ipynb` | The SQL queries (SQLite in Python): 12 queries plus a row-count check, each with a markdown explanation of what it does, how, why, and what the output showed. |
| `aic_paintings_clean.csv` | Cleaned AIC paintings (1,085 rows), saved by the main notebook and loaded by the SQL notebook. |
| `moma_artists_clean.csv` | Cleaned MoMA artists after removing duplicate names (15,929 rows), saved by the main notebook and loaded by the SQL notebook. |

## How to run
- Python 3 with `requests`, `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`, and Jupyter. `sqlite3` comes with Python.
- Run `Art_Institute_of_Chicago.ipynb` top to bottom. It needs an internet connection: it pulls the AIC API and downloads MoMA's `Artists.csv`.
- Run `AIC_SQL_queries.ipynb` top to bottom. It only needs the two CSV files in the same folder.

**Note on the numbers:** the AIC collection changes over time (paintings are added and moved on and off view). The numbers in the notebooks are from the December 7, 2026 pull. Re-running the main notebook pulls the live data again, so a few numbers may differ slightly, and it overwrites the two CSV files.
