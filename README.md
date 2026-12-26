# Flight fare prediction on Indian domestic routes

How much do itinerary details improve a fare estimate over knowing cabin class alone? On 59,925 held-out quotes, gradient boosting reduced RMSE by **54.97%** relative to the cabin average.

[Explore the executed notebook](flight_fare_prediction.ipynb) · [Fare ranges](fare_ranges.png) · [Residuals by booking window](residuals.png)

![Median training fares by airline and days before departure, split by cabin](booking_window.png)

## Results

| Model | MAE | RMSE | R² |
| --- | ---: | ---: | ---: |
| Cabin mean | 4,967.24 | 7,983.96 | 0.8773 |
| Linear regression | 4,362.58 | 6,307.92 | 0.9234 |
| Ridge | 4,361.53 | 6,306.87 | 0.9234 |
| **Histogram gradient boosting** | **2,115.10** | **3,595.12** | **0.9751** |

Errors use the original fare units. Business fares were harder to estimate in absolute terms. The boosting model missed by 4,046.71 on average in business and 1,230.03 in economy. The 90th percentile of absolute error reached 9,146.67 and 2,621.59 respectively. Across 630 business quotes within three days of departure, predictions averaged 273.2 above the observed fare.

## Experiment design

- The input contained 300,153 rows and no missing values. Removing the exported index exposed 531 duplicate rows, leaving 299,622 unique records.
- A random split with seed 45 assigned 239,697 records to training and 59,925 to testing. Each pipeline fitted preprocessing on training rows only.
- Linear models used one-hot categories and scaled numeric features. Boosting used native categorical splits and omitted the high-cardinality flight code. The scores compare complete pipelines on one split.

## Run locally

The saved results come from Python 3.13.9. The exact package versions for that run were not recorded. The requirements file pins the core libraries used in a separate Python 3.12 run. Scores may vary across environments. The notebook recalculates its summary when you run all cells.

Use Python 3.12 or 3.13. From the repository root, create an environment with `python -m venv .venv`. Activate it with `.venv\Scripts\Activate.ps1` in Windows PowerShell or `source .venv/bin/activate` on macOS/Linux.

1. Install dependencies with `python -m pip install -r requirements.txt`.
2. Put the original file at `data/Flight_Booking.csv`.
3. Run `python -m jupyter lab flight_fare_prediction.ipynb` and select **Restart Kernel and Run All Cells**.

In Colab, upload the notebook and CSV to the session. The notebook searches the working directory and its data subfolder.

## Input data

The CSV is excluded from this repository. The supplied file has SHA-256 digest `add81829f8d0e9622aebb766e4b01eb46ecfe6ca2fcaa0c911a631eb68582aac`. The original download URL is unconfirmed. [Flight Price Prediction on Kaggle](https://www.kaggle.com/datasets/shubhambathwal/flight-price-prediction) is a possible alternative. Verify the fields, price units and usage terms before using another copy. The loader also recognizes `Clean_Dataset.csv`. Different row orders or dataset versions can change the split and scores.

| Fields | Meaning |
| --- | --- |
| airline, flight | Carrier and flight identifier |
| source_city, destination_city | Route endpoints |
| departure_time, arrival_time, stops, class | Time bands, stop category and cabin |
| duration, days_left | Trip duration in hours and days until departure |
| price | Observed ticket fare in source units |

## Limits

The share of test quotes with a flight number seen in training rounded to 100%. Use a split grouped by flight number to test unseen services. Future-price forecasting would require dated quotes and a chronological holdout. Booking-window trends alone cannot show that waiting causes a fare change.
