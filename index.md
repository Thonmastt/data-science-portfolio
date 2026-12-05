---
layout: default
title: Ran Fanshuo — Data Science Portfolio
---

# Ran Fanshuo — Data Science Portfolio

I am developing practical skills in data science and data visualization through CISC7204 at the University of Macau. I use Python to turn research questions into reproducible analyses and readable charts, with attention to source attribution and honest limitations.

[GitHub profile](https://github.com/Thonmastt) · [Portfolio source](https://github.com/Thonmastt/data-science-portfolio)

## Technical skills

- Python, pandas and NumPy for data cleaning and exploratory analysis
- Matplotlib and Seaborn for statistical visualization
- Regression, cross-validation and model evaluation through coursework
- Plotly and Dash for interactive dashboards
- Reproducible project structure, source documentation and GitHub Pages

## Featured individual project — Laptop Prices, RAM and CPU Frequency

**Question:** How do prices vary by RAM, and how strongly is normalized CPU frequency associated with price?

**Approach:** Analyze the actual 238-row course dataset, compare distributions by RAM, and summarize linear associations. This is a new AI-assisted portfolio extension of Assignment 01.

![Laptop price distributions by RAM, with group sample sizes](images/laptop_ram.png)

**Finding:** The median is 888 for 4 GB, 1,396 for 8 GB and 2,355 for 16 GB, in course dataset price units. Sample sizes differ greatly.

![Normalized CPU frequency and price, coloured by RAM](images/laptop_cpu.png)

**Finding:** CPU–price Pearson r is 0.367; RAM–price r is 0.549. These associations do not measure causal upgrade effects.

**Limitation:** This small teaching sample does not describe today's laptop market; 12 GB has only one observation. CPU frequency is normalized and unitless.

**Status:** Local analysis complete; publication and live verification pending.

[Code, data source, findings and reproduction](https://github.com/Thonmastt/data-science-project)

## Semester team project — Macao Pulse

**Question:** Did tourism arrivals, hotel occupancy and nominal retail sales recover together relative to 2019?

**Approach:** Compare 30 quarters from 2019Q1–2026Q2 using official DSEC statistics and two explicit 2019 baselines.

![Macao quarterly recovery curves relative to average 2019 quarters](images/macao_recovery.png)

**Finding:** At 2026Q2, the visitor, occupancy and retail indices are 98.8, 97.6 and 93.1 against their respective average 2019 quarters. Retail becomes 100.4 with the same-quarter baseline.

![Recovery of selected visitor markets against the same 2019 quarter](images/macao_markets.png)

**Finding:** Selected market recovery varies; Japan's same-quarter index is 33.2, compared with 106.1 for Taiwan and 104.8 for the Philippines.

**Limitation:** Retail is nominal, category coverage is selective, and results reflect the archived data vintage. No causal recovery explanation is established.

**Contribution:** Team 04 project, shared with the group's permission confirmed by the owner. My documented work package is visualization and report; data engineering and domain work are credited to the team in the repository.

**Status:** Team analysis available locally; manual publication and public verification pending.

[Team code, attribution and reproduction](https://github.com/Thonmastt/final-project)

## Assignment showcases

| Work | Research question and evidence | Limitation | Status |
|---|---|---|---|
| [Assignment 01](https://github.com/Thonmastt/assignment-01) | How does model complexity affect validation? Saved CPU polynomial results show validation R² falling from 0.053 at degree 1 to −1.376 at degree 5. | Reused validation split; small teaching sample. | Actual code and chart excerpts prepared; upload pending. |
| [Assignment 02](https://github.com/Thonmastt/assignment-02) | How do sales vary by time and economic period? Actual notebook charts and a Dash dashboard cover 1980–2023. | Teaching data and observational associations. | Actual code and chart excerpts prepared; upload pending. |

## Review and next improvement

Classmate feedback has not yet been obtained, and no feedback-based improvement commit is claimed. Next I will ask a classmate to review the live site, record their actual comment, make a specific improvement, and link the resulting commit. I will also test dependency installation in a clean environment.

## Responsible sharing and AI assistance

No private email, account credentials, group photographs or assessment scores are published. Dataset providers and team members retain their rights. AI assisted portfolio preparation, code extraction, the new descriptive analysis and documentation; I must review the results and ensure the disclosure matches my actual use.
