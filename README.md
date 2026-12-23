# Google Play Store analysis

Ajith | 4SF25CI014  
Sahyadri College of Engineering and Management  
Milestone 2 | Exploratory data analysis and feature engineering

## Question and data

How do app ratings and reported installs differ by price and category? I used the [Google Play Store CSV](https://github.com/krishnaik06/playstore-Dataset/blob/main/googleplaystore.csv) listed in the assignment. It contains historical app listings with ratings, review counts, install thresholds, prices, audiences, genres and release information.

## Run the project

Download the repository and extract it. Open a terminal in that folder. I used Python 3.13, pandas 2.3.3 and seaborn 0.13.2.

```bash
python -m pip install jupyterlab pandas==2.3.3 numpy matplotlib seaborn==0.13.2
python -m jupyter lab
```

Open `4SF25CI014_PlayStore.ipynb` and run all cells in order. The notebook reads `googleplaystore.csv`, writes `playstore_processed.csv` and compares the saved values with the DataFrame. Running it again replaces the processed file.

## Cleaning and analysis

The original CSV has 10,841 rows and 13 columns. The loaded DataFrame used 7,619,474 bytes. I removed 483 exact duplicates and one shifted listing with a rating of 19. I resolved another 698 repeated titles by keeping the latest update, then the higher review count on ties. Without package IDs, unrelated apps with the same title might be combined.

I converted prices, install thresholds, reviews and update dates to usable types and replaced the mixed size field with decimal MB. One missing purchase type had a price of zero, so I marked it free. I kept 1,463 missing ratings, unknown versions and device-dependent sizes missing. The IQR rule flagged 1,657 high review counts. I retained them because popular apps can attract millions of reviews.

The notebook uses descriptive statistics, seven plots, Spearman rank correlations and category comparisons. The processed CSV contains 9,659 rows and 25 columns.

## Engineered features

| Features | Purpose |
|---|---|
| Update_year, Days_since_update | Compare release periods and measure time since update as of 8 August 2018. |
| Reach_band, Price_band, Size_band | Compare audiences, price ranges and storage requirements. Unknown sizes stay separate. |
| Genre_count, Review_log, Rating_available | Count genre tags, reduce review skew and track missing scores. |
| Category_titles, Review_percentile | Measure category representation and rank reviews among peers. |
| Size_difference_MB, Category_paid_pct | Compare size with the category median and measure the share of paid titles. |

The notebook checks feature types, missing values, ranges and calculations. For predictive work, calculate group statistics on training data only and exclude information derived from the target or observed after the prediction date.

## Main findings

Free apps had a median install threshold of 100,000 compared with 1,000 for paid apps. Medical apps were an exception among the largest categories, with a median of 1,000 for both types. Paid apps had a slightly higher median score (4.4 versus 4.3).

Reviews tracked install thresholds closely (rank correlation 0.968). Ratings barely did (0.027). Only 35.64% of titles below 1,000 installs had a score, compared with 99.94% of titles at a million or more. Comparing scores without rating coverage can give a misleading impression of smaller apps.

The notebook documents twelve observations. This historical snapshot reports lower bounds on installs and cannot establish the effect of a price change.
