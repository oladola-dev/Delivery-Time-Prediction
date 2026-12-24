# Delivery-Time Prediction

**Business question:** How accurately can we predict how long each food delivery will take, so that we can show customers realistic delivery windows?

## What this project found

| Model | Average error on unseen deliveries |
|---|---|
| Baseline (always predict the average) | 8.6 minutes |
| Random forest | 5.2 minutes |
| **Linear regression (chosen)** | **4.8 minutes** |

- **Distance is the main driver** of delivery time, especially combined with traffic.
- The model is **least accurate in heavy rain and in the Old City zone**, where deliveries vary more.
- **Recommendation:** show customers an estimated *window*, not a promise. About 80% of deliveries land within 7 minutes of the estimate overall, within 11 minutes in the Old City and within 12 minutes in heavy rain.

## Project structure

```
delivery-time-project/
├── README.md                 this file
├── requirements.txt          Python packages needed
├── data/
│   └── ds_delivery_times_v1.csv    2,000 deliveries, January to June 2026
├── notebooks/
│   └── delivery_time_analysis.ipynb       the full analysis, runs top to bottom
├── figures/                  charts saved by the notebook (used in the slide deck)
└── docs/
    ├── delivery_time_deck.pdf     the five-slide deck for managers
    ├── one_page_summary.pdf       one-page written summary
    └── one_page_summary.md        the same summary as editable text
```

## How to run it

**On your computer**
1. Install Python 3.10 or newer.
2. Open a terminal in the project folder and run:
   ```
   pip install -r requirements.txt
   jupyter notebook notebooks/delivery_time_analysis.ipynb
   ```
3. In Jupyter, choose **Run > Run All Cells**. The charts appear in the notebook and are saved to `figures/`.

**In Google Colab**
1. Upload `notebooks/delivery_time_analysis.ipynb` to Colab.
2. Run all cells. When asked, upload `ds_delivery_times_v1_726160.csv`.

The notebook uses a fixed random seed (42), so you should get the same numbers every time.

## The data

One row per delivery: `delivery_id`, `order_time`, `zone` (5 zones), `distance_km`, `weather`, `traffic_level` (1 to 5), `items`, `vehicle`, and `delivery_minutes` (the value being predicted). `weather` is missing for 53 rows and `traffic_level` for 40; the notebook fills these gaps using only the training data.

## Method in brief

1. Create features from the order time (hour, rush hour, weekend) and a distance x traffic feature. No feature uses the delivery time.
2. Hold out 20% of deliveries as a test set.
3. Compare a baseline, a linear regression and a random forest using 5-fold cross-validation, then score them on the test set (mean absolute error).
4. Check which features matter (permutation importance) and where errors are largest.
5. Use out-of-fold predictions on all 2,000 deliveries to measure how wide a delivery window must be.

## Limits

- Typical error is about 5 minutes, and about 8 minutes in heavy rain, so estimates are not guarantees.
- Data covers one six-month period; heavy rain is 9% of deliveries.
- Waiting time at the restaurant and rain intensity are not recorded and may explain the largest errors (a hypothesis that this data cannot test).
- The model should not be used to penalise or rank riders for late deliveries.
