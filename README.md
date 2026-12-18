# cookie-cats-ab-test
# Cookie Cats A/B Test: Should the first gate be at level 30 or 40?

## Recommendation
**Keep the gate at level 30.** In the level-30 group, 19.0% of players came back after one week, compared to 18.2% in the level-40 group. This difference is very unlikely to be due to chance. Although it looks small, it means about 8,000 more players lost for every 1 million new players.

## Business question
In the mobile puzzle game Cookie Cats, players reach "gates" where they must wait or make a purchase to continue. The company tested moving the first gate from level 30 to level 40. Players were randomly split into two groups. The question: does moving the gate change how many players come back?

## Data
- 90,189 players, randomly assigned to two groups (gate_30: 44,700 / gate_40: 45,489)
- No missing values
- Source: [Kaggle – Mobile Games A/B Testing]((https://www.kaggle.com/datasets/mursideyarkin/mobile-games-ab-testing-cookie-cats))

## Method
- Compared 1-day and 7-day retention rates between the two groups
- Used a two-proportion z-test (binary outcome, large sample)

## Results
| Metric | gate_30 | gate_40 | Difference | p-value |
|---|---|---|---|---|
| 1-day retention | 44.8% | 44.2% | 0.6 pp | 0.074 (not significant) |
| 7-day retention | 19.0% | 18.2% | 0.8 pp | 0.002 (significant) |

Both metrics point in the same direction: the level-30 group retains more players. The effect is statistically significant for 7-day retention, which is the stronger indicator of long-term engagement.

## Next steps (in progress)
- Sample ratio mismatch (SRM) check
- Outlier analysis on game rounds
- Power analysis
- One-page decision memo

## Tools
Python, pandas, NumPy, SciPy
