# Marketing A/B Test: Did the Ad Campaign Work?

A/B test analysis of 588,101 users: did showing product ads (instead of a public service announcement) increase conversion, by how much, and for whom?

**Tools:** PostgreSQL · Python (pandas, SciPy, statsmodels, scikit-learn) · matplotlib / seaborn

---

## Key insights

- **Ads work.** Conversion was **2.55%** in the ad group vs **1.79%** in the control group: **+0.77 percentage points (+43% relative lift)**, z = 7.37, p < 0.001.
- **Business impact:** about **4,343 extra purchases** (95% CI: **3,360–5,326**).
- **The effect is concentrated among heavily exposed users.** For users with 1–25 impressions (73% of the ad group) there was **no measurable difference**; the lift appears from 26+ impressions (up to +5.9 pp at 51–100).
- **More impressions ≠ more persuasion.** Conversion also rises with impressions in the control group (0.28% → 11.9%), so much of the "more ads, more sales" pattern reflects user engagement.
- **Robust to controls.** Logistic regression with impressions, day and hour gives an ad odds ratio of **1.48** (95% CI 1.34–1.64).
- **Recommendation:** keep the campaign, and run a randomized **frequency test** before increasing ad spend.

![Conversion rate by group](images/conversion_by_group.png)

---

## Business question

Does the ad campaign increase conversion compared with a public service announcement (PSA)? If yes, by how much, and is it worth continuing?

- **H0:** the conversion rate is the same in the ad and PSA groups
- **H1:** the conversion rates differ
- **Test:** two-proportion z-test, two-sided, α = 0.05

## Data

Source: [Marketing A/B Testing (Kaggle)](https://www.kaggle.com/datasets/faviovaz/marketing-ab-testing). One row = one user.

| Column | Description |
|---|---|
| `user_id` | Unique user ID |
| `test_group` | `ad` (saw product ads) or `psa` (saw a public service announcement, the control) |
| `converted` | Whether the user bought the product (True/False) |
| `total_ads` | Number of ads the user saw |
| `most_ads_day` | Day of the week when the user saw the most ads |
| `most_ads_hour` | Hour of the day when the user saw the most ads |

**Design:** 564,577 users in the ad group (96%) and 23,524 in the control group (4%). This is a holdout design: most users see the campaign and a small group is kept as a control.

## Approach

1. **PostgreSQL:** loaded the CSV with `\copy`; checked row counts, unique `user_id`, missing values, value ranges and conversion by group.
2. **Data cleaning (pandas):** dropped the index column, renamed columns, confirmed 0 missing values and 0 duplicate users.
3. **Overall effect:** conversion by group, absolute and relative lift, extra purchases.
4. **Significance:** two-proportion z-test and a 95% confidence interval for the difference.
5. **Group balance:** chi-square test for the day distribution, Mann–Whitney U test for ad volume.
6. **Segments:** ad vs control within each day (7 z-tests) and each impression bucket (6 z-tests) with Bonferroni correction; conversion by hour.
7. **Logistic regression (statsmodels):** odds ratio for the ad group, controlling for impressions (log), day and hour.
8. **Predictive model (scikit-learn):** logistic regression with a stratified train/test split, threshold tuned on the training set, evaluated with ROC-AUC and precision–recall.

## Results

### 1. Overall effect

| Metric | Ad | Control (PSA) |
|---|---:|---:|
| Users | 564,577 | 23,524 |
| Buyers | 14,423 | 420 |
| Conversion rate | 2.55% | 1.79% |

- Absolute lift: **+0.77 pp**; relative lift: **+43.1%**
- z = 7.37, p = 1.7 × 10⁻¹³ → reject H0
- 95% CI for the difference: **+0.60 to +0.94 pp**
- Extra purchases: **≈4,343** (range 3,360–5,326)

### 2. Group balance

- **Ad volume is balanced:** median 13 vs 12 ads, mean 24.8 in both groups. Mann–Whitney p < 0.001, but the difference is practically negligible: with 588K rows, even tiny differences become "significant".
- **The day distribution differs** (χ² = 235.6, p < 0.001): the control group has more Thursdays and fewer weekends. `most_ads_day` is recorded after assignment, so the effect was checked within each day (below) and in the regression.

### 3. Ad effect by number of impressions

| Impressions | Ad conversion | PSA conversion | Difference | p-value | Significant* |
|---|---:|---:|---:|---:|:--:|
| 1–5 | 0.25% | 0.28% | −0.03 pp | 0.62 | No |
| 6–10 | 0.49% | 0.67% | −0.19 pp | 0.12 | No |
| 11–25 | 1.02% | 1.00% | +0.02 pp | 0.88 | No |
| 26–50 | 3.54% | 2.66% | +0.88 pp | 0.007 | Yes |
| 51–100 | 11.63% | 5.77% | +5.86 pp | < 0.001 | Yes |
| 101+ | 17.14% | 11.88% | +5.25 pp | < 0.001 | Yes |

\*Bonferroni-corrected α = 0.05 / 6 ≈ 0.0083

- 73% of ad-group users saw 1–25 ads, and for them the ad made no measurable difference.
- Conversion also rises with impressions in the control group, which never saw a product ad. Heavy users are more active and buy more anyway, so impressions are partly a proxy for engagement. `total_ads` was not randomized, so this is association, not causation.

![Conversion by number of impressions](images/conversion_by_impressions.png)

### 4. Ad effect by day of week

| Day | Ad | PSA | Difference | p-value | Significant* |
|---|---:|---:|---:|---:|:--:|
| Monday | 3.32% | 2.26% | +1.07 pp | < 0.001 | Yes |
| Tuesday | 3.04% | 1.44% | +1.60 pp | < 0.001 | Yes |
| Wednesday | 2.54% | 1.58% | +0.96 pp | < 0.001 | Yes |
| Thursday | 2.16% | 2.02% | +0.14 pp | 0.55 | No |
| Friday | 2.25% | 1.63% | +0.62 pp | 0.012 | No |
| Saturday | 2.13% | 1.40% | +0.73 pp | 0.0075 | No |
| Sunday | 2.46% | 2.06% | +0.40 pp | 0.16 | No |

\*Bonferroni-corrected α = 0.05 / 7 ≈ 0.0071

Ads beat the control on all 7 days; the gap is significant on Monday to Wednesday. Friday and Saturday are positive but do not pass the corrected threshold (only 40–80 control buyers per day).

![Conversion by day](images/conversion_by_day.png)

### 5. Conversion by hour

Conversion is lowest in the early morning (0.73% at 2:00) and peaks in the afternoon (3.08% at 16:00). Night hours have few users (722 at 4:00), so those rates are noisy.

![Conversion by hour](images/conversion_by_hour.png)

### 6. Logistic regression (statsmodels)

`converted ~ test_group + log(1 + total_ads) + day + hour`

- **Ad group odds ratio: 1.48** (95% CI 1.34–1.64, p < 0.001). The effect holds after controlling for exposure, day and hour, so the day imbalance does not explain it. With a 2–3% base rate, the odds ratio is close to the relative lift (+43%).
- Compared with Friday (the reference day), Monday (OR 1.64) and Tuesday (OR 1.59) have the highest odds.
- Compared with midnight (the reference hour), odds are lower in the early morning (1:00–7:00) and higher from 14:00 onwards.

### 7. Predictive model (scikit-learn)

Logistic regression (one-hot day and hour, scaled log impressions), 80/20 stratified split.

| Metric | Value |
|---|---:|
| ROC-AUC | 0.86 |
| Average precision | 0.14 (base rate 0.025) |
| Accuracy at 0.5 threshold | 97.4%, but recall only 0.9% |
| Precision / recall with threshold tuned on train (0.09) | 0.17 / 0.40 |

With only 2.5% buyers, accuracy is misleading: predicting "no purchase" for everyone already gives 97.5%. The tuned threshold finds 40% of buyers. Note: `total_ads` is only known after the campaign, so this model describes the data rather than being ready for real-time targeting.

## Recommendations

1. **Continue the campaign:** the lift is significant, and the 95% interval stays well above zero.
2. **Run a randomized frequency test:** find out whether 26+ impressions actually drive purchases or mainly identify active users.
3. **Test Monday to Wednesday scheduling:** the gap is largest early in the week, but days were not randomized.

## Limitations

- No revenue or ad-cost data, so ROI can't be calculated; it needs average order value and ad spend per user.
- The control group is small (23,524 users, 4%), which limits statistical power in segments.
- `total_ads`, `most_ads_day` and `most_ads_hour` are recorded after assignment, so segment results are associations.

## Repository structure

```
├── README.md
├── requirements.txt
├── notebooks/
│   └── 01_ab_test_analysis.ipynb   # full analysis
├── sql/
│   ├── 01_create_table.sql         # table and primary key
│   └── 02_data_checks.sql          # data quality checks and conversion by group
├── images/                         # charts used in this README
├── presentation/
│   └── ab_test_carousel.pdf        # 10-slide summary
└── data/
    └── README.md                   # how to get the dataset
```

## How to reproduce

1. Download `marketing_AB.csv` from [Kaggle](https://www.kaggle.com/datasets/faviovaz/marketing-ab-testing).
2. Put it in the `notebooks/` folder, next to the notebook.
3. Install the dependencies: `pip install -r requirements.txt`
4. Open `notebooks/01_ab_test_analysis.ipynb` and run all cells.
