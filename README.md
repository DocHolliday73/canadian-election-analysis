# Canadian Federal Election Analysis

**How Canada Votes** | University of Guelph · CIS*2250 Software Design II · Winter 2026

An academic team data-analysis project investigating representation, electoral competitiveness and regional demographics in Canada's 43rd (2019) and 44th (2021) federal elections. This personal portfolio documents my contributions and the analytical workflow rather than distributing the original group submission.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white) ![Matplotlib](https://img.shields.io/badge/Matplotlib-Data%20Visualization-356B8C)

## Project at a glance

| | 2019 | 2021 |
|---|---:|---:|
| Electoral districts | 338 | 338 |
| Candidate records | 2,146 | 2,010 |
| Seats recorded as female | 98 | 101 |
| Seats recorded as male | 240 | 234 |
| Seats with unknown category | 0 | 3 |
| Candidate count vs. margin (Pearson r) | -0.048 | +0.089 |

## My role — Quality Assurance / Testability Lead

- Focused primarily on Question 3: provincial election results, age demographics and data merging; assisted with refinements to Questions 1 and 2.
- Sourced and prepared provincial and territorial age data from Statistics Canada's 2021 Census Profile.
- Validated analytical outputs and reviewed visualization scaling, colour coding and readability.
- Contributed to the project's technical documentation, final deliverable and Git-based collaboration.

This was a shared four-person project. My role is documented in the final milestone report; other team members contributed to implementation, architecture, project scope, communication and documentation. The original code also credits an earlier contributor. The original repository and attribution remain unchanged. I do not claim sole authorship of the application.

## Research questions and results

### Q1 — Seat distribution by political affiliation and candidate sex

The original program parsed bilingual Table 7 headers and aggregated seats by political party and the male/female categories. The portfolio recalculation accounts for unknown categories separately and reconciles to all 338 seats in each election.

![Grouped bars comparing party seat counts by candidate sex in 2019 and 2021](assets/seat-distribution.png)

The female category increased from 98 to 101 seats (29.0% to 29.9% of all seats); male counts fell from 240 to 234. Three 2021 seats were recorded as unknown. The source's categories do not measure candidate-level election success rates without the corresponding candidate denominators.

### Q2 — Candidate count and electoral competitiveness

Table 12 candidate votes were grouped by electoral district. The victory margin is the difference between the top two candidates' votes divided by total votes for candidates in the district, multiplied by 100.

![Scatter plots of candidates per district against percentage victory margin](assets/electoral-competitiveness.png)

The portfolio recalculation yields Pearson correlations of -0.048 (2019) and +0.089 (2021), consistent with a very weak linear association in both elections. This does not establish that candidate count has a causal effect on competitiveness.

### Q3 — Population age distribution and regional party vote share

The original project aggregated votes by province/territory and party, normalized by all regional votes, and joined age percentages using standardized region names. It used 2021 census data for both elections.

![Exploratory heatmaps of regional correlations between age groups and selected parties](assets/demographic-correlations.png)

The heatmap is a **new AI-assisted portfolio re-analysis**, not an original submission figure. It compares four age bands and three selected parties using corrected exact bilingual party suffixes. It illustrates variation across 13 regions, not the voting preferences of individuals. The original parser missed the official NDP label and the 2021 People's Party label; the new comparison explicitly avoids this issue for the selected parties.

## Technical workflow

```text
Official election CSVs             2021 Census age data
         |                                    |
Bilingual header / region cleanup             |
         |                                    |
Seat counts and district vote aggregation     |
         |                                    |
Regional party vote share ----------- Region-key join
         |                                    |
         +---- Descriptive analysis and visualizations
```

**Tools:** Python, CSV, NumPy, Pandas, Matplotlib, Git/GitHub, technical reporting and QA.

## Verification and reproducibility

All three original programs were executed locally for both election datasets (six successful headless executions) during portfolio preparation. Execution success does not establish full statistical or data correctness. The portfolio charts were independently recalculated and rendered with AI assistance; validation included 338 districts/seats per election and regional vote-share reconciliation.

See [Methodology and verification](docs/methodology.md) for the data transformations, local reproduction commands for the original authorized code, and limitations.

## Data sources

As listed in the original milestone report:

- Government of Canada — [43rd General Election: Official Voting Results](https://open.canada.ca/data/en/dataset/199e5070-2fd5-49d3-aa21-aece08964d18), Tables 7 and 12.
- Government of Canada — [44th General Election: Official Voting Results](https://open.canada.ca/data/en/dataset/065439a9-c194-4259-9c95-245a852be4a1), Tables 7 and 12.
- Statistics Canada — [Census Profile, 2021 Census of Population](https://www12.statcan.gc.ca/census-recensement/2021/dp-pd/prof/index.cfm?Lang=E), regional age distributions.

The figures are based on the archived course datasets, not a live retrieval. Census percentages were manually compiled for the original project and have not been independently re-extracted from the source profiles for this portfolio.

## Repository scope

This repository contains portfolio documentation and newly generated aggregate visualizations only. Original team source code, reports, raw datasets, personal identifiers and Git history are not included. No original coursework or group intellectual property is relicensed here. Review course and team sharing permissions before publishing even this summary.
