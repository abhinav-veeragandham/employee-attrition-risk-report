# Employee Attrition Risk Report

A Python script that scores current employees on how likely they are to quit, explains each score, and estimates what losing the high-risk group would cost.

It uses transparent rules instead of a machine learning model, so every score comes with the reasons behind it. "TechCorp" is a fictional company name; the data is a public Kaggle HR dataset.

## Key results

- **1,079 of 10,000** current employees (10.8%) score HIGH or CRITICAL
- **$13.0M** estimated replacement cost if all of them quit, based on assumed salaries
- **Sales** has the largest exposure, at $3.7M
- Tested on all 11,991 employees, including those who left, the HIGH and CRITICAL levels **catch 73% of actual leavers** ([details](#does-the-scoring-work))

## Quick start

Requires Python 3 and an internet connection (the dataset is loaded from GitHub).

```bash
pip install pandas
python attrition_risk.py
```

## Sample output

Shortened from a real run:

```text
  Current employees analysed: 10,000

  Risk Distribution (1 block = 200 employees):
    CRITICAL  : █ (274)
    HIGH      : ████ (805)
    MEDIUM    : ██████ (1,359)
    LOW       : █████████████████████████████████████ (7,562)

  High/Critical Risk (1,079 employees), top 8:
  Dept         Score  Top Reason                     Action
  -----------------------------------------------------------------------
  support        100  Very low satisfaction (21%)    Urgent 1:1 this week
  support        100  Very low satisfaction (14%)    Urgent 1:1 this week
  sales          100  Very low satisfaction (17%)    Urgent 1:1 this week
  ...

  Potential loss if all HIGH + CRITICAL quit: $13,017,000

  By Department (most expensive first):
  Dept          Count  Avg Score  Potential Loss  Highest Risk
  -----------------------------------------------------------------------
  sales         2,689       18.0      $3,729,000  #5213 (score 100)
  technical     1,854       17.3      $2,118,000  #5305 (score 100)
  support       1,509       16.5      $1,770,000  #2568 (score 100)
  ...
```

## How it works

1. Load the dataset and remove 3,008 duplicate rows.
2. Keep only people still at the company (`left == 0`).
3. Score each employee with the rules below.
4. Print the risk distribution, the top 8 employees, the total cost and a department breakdown.

### Scoring rules

Points add up, and the final score is capped at 100.

| Risk factor | Condition | Points |
|---|---|---:|
| Very low satisfaction | Below 30% | 40 |
| Low satisfaction | 30% to below 50% | 25 |
| Overworked | More than 260 hours/month | 25 |
| Underused | 2 projects or fewer | 25 |
| Too many projects | More than 6 | 20 |
| Strong performer at a turning point | Review of 80% or higher, with 4 to 6 years at the company | 20 |
| No recent promotion | More than 5 years at the company, none in the last 5 | 15 |
| Low salary | Salary band is `low` | 10 |

### Risk levels

| Level | Score | Recommended action |
|---|---|---|
| CRITICAL | 70 or higher | Urgent 1:1 this week |
| HIGH | 50 to 69 | Manager meeting this week |
| MEDIUM | 30 to 49 | Schedule quarterly check-in |
| LOW | Below 30 | Annual review is fine |

### Replacement cost

Each departure is assumed to cost 3 months of salary. The dataset only has salary bands, so the monthly figures are my assumptions: $3,000 (low), $5,000 (medium) and $8,000 (high). To use your own, edit `MONTHLY_PAY` in the script.

## Does the scoring work?

The report covers current employees only, but the dataset also records who left. Scoring all 11,991 employees shows how the levels line up with what happened:

| Level | Employees | Actually left | Share who left |
|---|---:|---:|---:|
| CRITICAL | 729 | 455 | 62.4% |
| HIGH | 1,810 | 1,005 | 55.5% |
| MEDIUM | 1,711 | 352 | 20.6% |
| LOW | 7,741 | 179 | 2.3% |
| **All** | **11,991** | **1,991** | **16.6%** |

- **Recall: 73%** of the people who left were rated HIGH or CRITICAL.
- **Precision: 58%** of the people rated HIGH or CRITICAL had left.

The rules were not tested on separate, unseen data, so expect weaker results elsewhere.

<details>
<summary>Reproduce this table</summary>

Add this to the end of the script:

```python
check = pd.DataFrame([score_employee(emp) for emp in df.to_dict("records")])
print(check.groupby("level")["left"].agg(["size", "sum", "mean"]))

flagged = check["level"].isin(["HIGH", "CRITICAL"])
print(f"Recall:    {flagged[check['left']].mean():.0%}")
print(f"Precision: {check.loc[flagged, 'left'].mean():.0%}")
```

</details>

## Dataset

[HR_comma_sep.csv](https://raw.githubusercontent.com/ucg8j/kaggle_HR/master/HR_comma_sep.csv), a copy of the Kaggle HR dataset. It has 14,999 rows, or 11,991 after removing duplicates.

Two column names are misleading: `sales` holds the department, and `average_montly_hours` is misspelled in the source, so the script keeps that spelling.

## Limitations

- **Scores are not probabilities.** A score of 80 does not mean an 80% chance of quitting.
- **Points and thresholds were set by hand**, not learned from the data.
- **Costs are rough estimates** that depend on the assumed salaries.
- **Some removed duplicates may be real people.** The data has no employee ID, so identical rows cannot be told apart. The IDs in the report are row numbers.
- **This is a learning project.** It should not be used to make decisions about real employees.

## Possible next steps

- Train a logistic regression or decision tree and compare it with these rules on a held-out test set
- Export the full high-risk list to CSV
- Add charts for risk level and department
