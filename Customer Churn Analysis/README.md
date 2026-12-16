# Customer Churn Analysis and Interpretation

Which factors are associated with customers cancelling a subscription, and how large is the effect of each one? This project analyses 2,400 subscriptions, 9.3% of which cancelled, and ends with one actionable recommendation.

![Effect of each factor on the cancellation rate](effects_chart.png)

## Key findings

- **Five factors are associated with cancelling.** Each shifts the cancellation rate by about 3 to 4 percentage points, against a base rate of 9.3%, and every 95% interval excludes zero.

  | Factor | Change in cancellation rate (95% CI) |
  |---|---|
  | Completed onboarding, vs not | -4.1 points (-6.5 to -1.7) |
  | Basic plan, vs advanced | +3.8 points (+1.0 to +6.5) |
  | More monthly sessions, 45 vs 16 | -3.4 points (-5.6 to -1.0) |
  | Monthly billing, vs annual | +3.1 points (+0.9 to +5.5) |
  | More support tickets, 4 vs 1 | +2.9 points (+1.9 to +3.7) |

- **The order among the five is tentative.** The three largest estimates are onboarding, the basic plan and monthly sessions, but the intervals overlap. The evidence is strongest for onboarding, tickets and sessions.
- **No association** was found for payment method, discount or months stayed.
- **The factors explain cancellation better than they predict it.** PR-AUC is 0.154 against 0.093 for a model with no skill. Flagging the 20% of customers with the highest predicted risk captures 36% of those who cancel (precision 17%).
- **Recommendation:** run a randomized test of an onboarding push before rolling anything out. The data shows association, not cause, so the test is what settles whether onboarding itself reduces cancellations. Sizing and decision rule are in the report.

## Why accuracy was not used alone

Only 9.3% of subscriptions cancelled, so a model that predicts "stays" for everyone is 90.7% accurate and finds no one who cancels. Results are judged against that baseline using recall, precision, PR-AUC and lift, with 95% confidence intervals.

## Approach

1. Checked data quality: no missing values or duplicates; one inconsistency between months stayed and signup date, documented and handled.
2. Described the two groups: rates with Wilson 95% intervals, medians alongside means, chi-square and Mann-Whitney tests.
3. Fitted a logistic regression with all factors together to estimate each effect with the others held fixed.
4. Converted each effect to a change in cancellation rate (percentage points) for a fixed step, with bootstrap intervals.
5. Ran sensitivity checks: adding months stayed, and removing support tickets.
6. Scored the model with 5-fold stratified cross-validation.

## Repository contents

| File | Description |
|---|---|
| `churn_analysis.ipynb` | Full analysis: code, outputs and conclusions |
| `report.pdf` | Written report |
| `effects_chart.png` | Effect of each factor with 95% ranges |
| `requirements.txt` | Python packages |
| `subscriptions-churn.csv` | Dataset, kept in the same folder as the notebook |

## How to run

```bash
pip install -r requirements.txt
jupyter notebook churn_analysis.ipynb
```

Keep the CSV in the same folder as the notebook, then run **Kernel > Restart & Run All**. The file is UTF-8 with a byte-order mark, so it is read with `encoding="utf-8-sig"`. Column names and category values in the source file are in Arabic; the notebook translates them to English in the first cleaning steps.

## Limits

- The data is observational, so every result is an association, not a cause.
- Support tickets and monthly sessions may be signs of leaving rather than reasons, and the file has no dates for either.
- Months stayed and signup date are inconsistent, so signup date was excluded and months stayed was tested and left out of the main model.
- The estimates come from a single sample and were not validated on outside data, so the intervals are wide and the order of the factors is tentative.

## Tools

Python, pandas, SciPy, statsmodels, scikit-learn, matplotlib.

## Author

Shahd Elhassan 
