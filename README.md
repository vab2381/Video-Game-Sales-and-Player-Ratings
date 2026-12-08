# Preparing Video Game Data for Market Analysis

[Русская версия](README_RU.md) · [Russian notebook](video_game_market_analysis_RU.ipynb) · [English notebook](video_game_market_analysis_EN.ipynb)

## Business objective

The project prepares a consistent **2000–2013** slice of video game releases for later sales analysis. It checks the source catalog for duplicates, missing values, and inconsistent labels. User and critic scores are grouped into comparable bands, and the platform mix is documented.

## Analytical question

The unit of observation is a game release on a platform. The resulting dataset supports comparisons of platform coverage and score distributions. Regional sales fields are retained for separate follow-up analysis.

## Data and evaluation design

Fields include name, platform, release year, genre, regional sales, user and critic scores, and age rating. Rows missing a title, genre, or release year are excluded before time filtering. The validation checks expected score ranges and nonnegative sales. Missing score values receive a separate marker. Missing age ratings remain missing.

## Preparation and comparisons

1. **Standardize categories.** Align field names, types, and category capitalization so spelling and case variants do not split a category.
2. **Review duplicates.** Look for repeated records after normalization. Releases on different platforms remain separate entries in the platform comparison.
3. **Build rating bands.** Categorize user and critic ratings separately because they use different scales. The high critic band, for example, covers **80–100**. Unavailable scores do not count as low ratings.
4. **Filter the historical period.** Compare platform release counts within the selected years. The resulting rankings describe catalog representation.

## Results

After excluding records with missing core fields and removing **236 exact duplicates**, the cleaned table contains **16,443 rows**. The year filter leaves **12,780 records**. The output includes separate score bands for users and critics and a count of releases by platform.

| Platform | Records in the filtered catalog |
| --- | ---: |
| PS2 | 2,127 |
| DS | 2,120 |
| Wii | 1,275 |
| PSP | 1,180 |
| X360 | 1,121 |
| PS3 | 1,086 |
| GBA | 811 |

These are counts of catalog entries, not copies sold. A title can appear on several platforms.

The linked notebooks show saved results from the original run, including selected aggregate outputs.


In the working dataset, **6,482** records have user scores and **7,168** have critic scores. Among the scored records, the medium band accounts for **62.9%** and **75.6%**, respectively.

## Interpretation

The slice supports historical comparisons under its documented row grain and missing-data rules. A study of commercial outcomes would separately aggregate sales and account for multi-platform titles. The source table is excluded.

**Tools.** Python and pandas.

## Project materials

[Russian notebook](video_game_market_analysis_RU.ipynb) · [English notebook](video_game_market_analysis_EN.ipynb)
