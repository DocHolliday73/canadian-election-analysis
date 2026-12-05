# Methodology and verification

## Original project and portfolio scope

The original academic project comprises `Q1.py`, `Q2.py`, and `Q3.py`. This documentation-only portfolio summarizes the workflow and includes newly created figures based on the archived public-source data. It does not contain the original scripts, team reports, raw inputs, or Git history. The supplemental calculations and figures were prepared with AI assistance in December 2026; they are not represented as work submitted during the course.

## Data inventory

| Input | Contents | Use |
|---|---|---|
| `table7-43.csv`, `table7-44.csv` | Seats by affiliation, candidate sex, province/territory | Q1 |
| `table12-43.csv`, `table12-44.csv` | Individual candidate results by district | Q2, Q3 |
| `census_age.csv` | Manually compiled 2021 age shares for 13 provinces/territories | Q3 |

See the README for original report source links. Table 12 contains 2,146 candidate rows in 2019 and 2,010 in 2021, with 338 unique district numbers per election.

## Original execution instructions (authorized local copy only)

These commands are for someone who already has authorized access to the original project files. This public case study is not a standalone runnable implementation. The original team code is not included.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install numpy pandas matplotlib
python Q1.py table7-43.csv
python Q1.py table7-44.csv
python Q2.py table12-43.csv
python Q2.py table12-44.csv
python Q3.py table12-43.csv census_age.csv output_43.csv
python Q3.py table12-44.csv census_age.csv output_44.csv
```

Use `MPLBACKEND=Agg` before a command to run headlessly; the original scripts call `plt.show()`, so headless execution does not itself save the chart. Q2 and Q3 write processed CSVs. These commands use the original scripts without fixing the party-parsing limitation below.

## Portfolio recalculation methodology

### Q1

Use the English part of each bilingual header, separate the party and category, exclude the already-aggregated Total columns and sum across all geographic rows. Preserve the male, female, another gender and unknown categories in validation; plot male/female bars and note unknown counts. No seats were recorded under the another-gender category in either supplied table. Both election totals reconcile to 338.

### Q2

Group Table 12 by the unique district number (rather than names), count candidate records, identify the top two vote totals and calculate the difference as a percentage of the district's total candidate votes. Compute Pearson correlation and an ordinary least-squares linear fit on unrounded margins. Each election contains 338 districts. Results: 2019 r = -0.047740; 2021 r = +0.089436. Mean district margins are 22.07% and 20.52%, respectively. The figure uses separate horizontal ranges because candidate counts differ, including an unusually large 2021 field; the vertical scales are shared.

### Q3

Use the English part of region names and select exact bilingual candidate-party suffixes for Liberal, Conservative and NDP. Sum votes by region and party, divide by the sum of votes for **all** candidates in that region, and express as a percentage. All other parties are retained in the denominator. Join the 2021 age table by region name. All 13 regions matched, and selected-party shares plus all-other shares sum to 100% for every region. Compute unweighted Pearson correlations across the 13 regions, separately for each election and each combination of four age bands and three selected parties. This is a supplemental descriptive analysis, not the original grouped-bar/line chart or a causal model.

| Age band | 2019 Liberal | 2019 Conservative | 2019 NDP | 2021 Liberal | 2021 Conservative | 2021 NDP |
|---|---:|---:|---:|---:|---:|---:|
| 15–24 | -0.18 | +0.04 | +0.62 | -0.11 | -0.19 | +0.73 |
| 25–44 | -0.41 | +0.24 | +0.36 | -0.48 | -0.12 | +0.56 |
| 45–64 | +0.49 | -0.21 | -0.63 | +0.44 | +0.07 | -0.74 |
| 65+ | +0.28 | -0.09 | -0.66 | +0.27 | +0.28 | -0.82 |

## Verification results and limitations

- Six original-script execution checks completed successfully with exit status 0 (Q1, Q2 and Q3 for both elections). This was a smoke test, not a full regression suite.
- The original Q3 string matching does not recognize the actual `NDP-New Democratic Party/NPD-Nouveau Parti démocratique` label and misses the 2021 `People's Party - PPC/Parti populaire - PPC` label; these can be assigned to Other. Portfolio figures use exact suffixes for the three displayed parties and do not reuse the original Q3 output. Full party classification should be corrected and unit-tested before wider use.
- Age percentages represent population, not actual voters; the bands omit children under 15 and should not be treated as exhaustive. Census values were manually transcribed in the original project and were not separately verified against individual census profiles in this audit.
- 2021 demographics were used for both elections. There is a temporal mismatch for 2019, and regional averages cannot establish individual voting behaviour (ecological fallacy). Only 13 geographic observations are available, regions differ substantially in population, and the correlations are unweighted and exploratory. No causal, significance or predictive claims are made.
- Seat counts and vote margins are descriptive. Missing demographic categories and candidate-field outliers should be investigated rather than silently discarded.
- Future work: validate source extraction and party labels, add automated tests for aggregation and edge cases, test robustness to outliers and weighting, and document data versions.
