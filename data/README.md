# Data

The notebook expects one file here: `data/merged_data.csv` (not included in this repo).

It holds weekly Bitcoin data, one row per week (weeks start on Sunday):

| Column | Meaning |
|---|---|
| `week_start` | First day of the week |
| `open_price_usd` | Opening price in the week (USD) |
| `high_price_usd` | Highest price in the week (USD) |
| `low_price_usd` | Lowest price in the week (USD) |
| `close_price_usd` | Closing price in the week (USD). **This is the forecast target.** |
| `search_index` | Bitcoin search-interest index, 0-100 |

The dataset came with a training course and is not mine to redistribute, so it is kept out of the repo (`.gitignore` excludes `data/*.csv`).
To re-run the project, place a file with the same columns here. Only `week_start`, `close_price_usd` and `search_index` are used.
The notebook already contains its executed outputs, so you can read the results without the data.
