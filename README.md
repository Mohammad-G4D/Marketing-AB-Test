# Marketing A/B Test: Does the Ad Increase Conversion?

## Business question

Does showing the real ad (instead of a neutral public service announcement, PSA) increase the purchase rate, and by how much?

## Data

- **Download the dataset from Kaggle:** [Marketing A/B Testing](https://www.kaggle.com/datasets/faviovaz/marketing-ab-testing) (file: `marketing_AB.csv`).
- Place `marketing_AB.csv` in the same folder as `Code.ipynb`. The file is not included in this repository.
- 588,101 users in two groups: `ad` (564,577 users, about 96%) saw the real ad; `psa` (23,524 users, about 4%) is the control group.
- Columns: `test group`, `converted` (0/1), `total ads`, `most ads day`, `most ads hour`.

## Key result

The ad group converted at **2.55%** versus **1.79%** for the PSA group, an absolute difference of **0.77 percentage points** (95% CI: 0.59 to 0.94 pp), or a relative increase of **43%**. A two-proportion z-test gives p about 1.7e-13, so the difference is very unlikely to be due to chance. This means about 7.7 extra purchases per 1,000 users. A Bayesian check (Beta-Binomial) agrees: the probability that `ad` beats `psa` is essentially 100%.

## Methods

1. **EDA:** group sizes, missing values, raw conversion rates, skewness of `total ads`, day and hour balance between groups.
2. **Main test:** two-proportion z-test with a 95% confidence interval for the difference.
3. **Bayesian analysis:** Beta-Binomial model, 100,000 posterior samples per group.
4. **Segment analysis (exploratory):** ad effect by day, hour, and number of ads seen.
5. **ROI estimate (illustrative):** based on hypothetical revenue and cost assumptions.

## Findings

- **Overall:** the ad increases the conversion rate, and the effect is positive across the whole confidence interval.
- **By day:** the lift is positive on all seven days. Differences between days are mostly noise from the small PSA group, so no "best day" is claimed.
- **By hour:** the lift is positive in almost all hours with enough data. Early-morning hours (0 to 6) have very few PSA users and are unreliable.
- **By number of ads seen:** conversion rises sharply with ads seen in both groups, so much of this reflects user activity, not the ad. The gap between groups appears mainly at high exposure (50+ ads).
- **ROI (hypothetical):** with 50 USD per purchase, 0.01 USD per ad and 100,000 users, the lift gives about 769 extra purchases (about 38.5k USD revenue) against about 24.8k USD ad cost, a profit of about 13.6k USD. The result is sensitive to the cost per ad: at 0.02 USD, the campaign loses money.

## Recommendation

The ad works and is worth continuing, provided the real cost per ad is low enough relative to the value of a purchase. Before scaling, replace the hypothetical ROI assumptions with real numbers.

## Limitations

- **Imbalanced groups:** only about 4% of users are in the control group, which is the main source of uncertainty. The original experiment design is unknown, so the imbalance may have been intentional.
- **Randomization is not proven:** day and hour distributions look very similar across groups, but no formal balance test was used.
- **`total ads` is measured after assignment**, so its relationship with conversion is a correlation, not a causal effect.
- **Segment results are exploratory:** small cells (especially in PSA) make them noisy.
- **ROI uses assumed values** for revenue and cost, not data from the dataset.

## Project structure

```text
marketing-ab-test/
├── Code.ipynb
├── requirements.txt
└── README.md
```

## How to run

1. Download `marketing_AB.csv` from [Kaggle](https://www.kaggle.com/datasets/faviovaz/marketing-ab-testing) and put it next to `Code.ipynb`.
2. Install the requirements and open the notebook:

```bash
pip install -r requirements.txt
jupyter notebook Code.ipynb
```