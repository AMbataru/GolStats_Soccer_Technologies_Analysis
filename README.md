# GolStats Soccer Technologies Analysis: 2018 FIFA World Cup

## Overview
This project prepares and combines 2018 FIFA World Cup match results with 2018 national population figures to evaluate tournament performance relative to country population size. Using Python's built-in `json` and `csv` libraries, the workflow extracts match outcomes across all 64 tournament games, standardizes country names across datasets, converts population fields to integers, and builds a unified nested dictionary for all 32 participating nations.

## Repository Contents
* `golstats_soccer_technologies_analysis.ipynb` — Jupyter Notebook containing the complete data extraction, cleaning, normalization, and validation pipeline.
* `world_cup_2018.json` — Nested JSON dataset of all 2018 FIFA World Cup rounds, teams, and match scores.
* `country_populations.csv` — Country population dataset covering 1960–2018.

## Output Structure
The notebook produces `combined_data`, mapping each participating team to its total 2018 World Cup wins and 2018 population:

```python
{
    "Argentina": {"wins": 1, "population": 44494502},
    ...
    "Uruguay": {"wins": 4, "population": 3449299}
}
