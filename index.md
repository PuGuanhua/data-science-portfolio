# Pu GuanHua

Student at the **University of Macau**.
Interested in data analysis, applied statistics, and data-driven problem solving.

**GitHub:** [github.com/PuGuanhua](https://github.com/PuGuanhua) ·
**Contact:** via GitHub — open an issue on any repository below, or use the
contact details on my GitHub profile.

---

## Technical skills

- **Languages:** Python (used in all projects below); SQL (coursework)
- **Libraries:** pandas, NumPy, Matplotlib (used in all projects below);
  Seaborn, scikit-learn (coursework)
- **Tools:** Jupyter Notebook, Git / GitHub, VS Code
- **Foundations:** exploratory data analysis, data cleaning, data visualization,
  statistical inference (OLS, bootstrap, permutation tests, Wilson intervals)

---

## Projects

### 1. Semester Project — Unemployment and Consumption Growth (CISC7204, Class C · Team 04)

**Status:** Completed (team role: Analyst)

**Research question:** Is higher unemployment associated with weaker nominal
personal consumption expenditure (PCE) growth across U.S. states, and how does
the pattern differ by period? The main panel covers 50 states plus the District
of Columbia, 2000–2024 — **1,275 state-years**.

**Findings:** A consistent negative association (Pearson **r = −0.4543**,
pooled OLS slope **−0.6403**, **R² = 0.2063**). Within-state correlations are
negative in **all 51 jurisdictions**, and the slope is steeper during the
**2008–09 crisis (−0.8815)** and the **2020–21 pandemic (−2.2598)** than in
normal periods (−0.3601). Robustness checks include bootstrap confidence
intervals, two-way cluster-robust standard errors and permutation tests.
Estimates describe association, not causality.

**Visualization:**

![Unemployment rate vs PCE growth, pooled scatter with OLS fit](https://raw.githubusercontent.com/PuGuanhua/cisc7204-Class_C-Team_04/main/figures/fig08_scatter_core.png)

*Pooled state-year scatter with OLS fit; the archive contains eleven figures in total.*

**Repository (fully reproducible archive):**
[github.com/PuGuanhua/cisc7204-Class_C-Team_04](https://github.com/PuGuanhua/cisc7204-Class_C-Team_04)
— executed notebook, unchanged source datasets, processed panel, eleven figures,
statistical results, codebook, reproduction runner and checksums.

### 2. NBA Claim Lab — Did High-Scoring Players Become More Common?

**Status:** Completed

**Research question:** Among eligible NBA player-seasons (games ≥ 40, minutes ≥ 15),
did the share averaging 20+ points per game rise across the ten regular seasons
from 2015-16 to 2024-25?

**Findings:** The share roughly doubled, from **7.04% in 2015-16** to
**14.92% in 2024-25**, peaking at **18.12% in 2022-23**. The trend is robust to
relaxing the games-played cutoff from 40 to 20. After peer review, Wilson 95%
confidence intervals were added: 2015-16 **[4.60, 10.63]** vs 2024-25
**[11.30, 19.43]** — non-overlapping intervals, so the increase holds as a
statistical claim, not just eyeballing.

**Limitation:** The dataset has no usage rate, possessions, age or
opponent-strength fields, so the analysis cannot explain *why* scoring rose;
a group-level trend also does not prove individual players improved.

**Visualization:**

![Share of eligible NBA player-seasons averaging 20+ PPG by season, with Wilson 95% confidence intervals](https://raw.githubusercontent.com/PuGuanhua/data-science-project/main/nba_share_trend.png)

*Blue: 40-game cutoff; Orange: 20-game cutoff (sensitivity check). Error bars: Wilson 95% confidence intervals.*

**Repository:** [github.com/PuGuanhua/data-science-project](https://github.com/PuGuanhua/data-science-project)

---

## Coursework

### CISC7204 Assignment 01 — Data Science Workflow (Modules 01–06)

Executed notebooks covering importing data sets, data wrangling, exploratory
data analysis, model development, model evaluation and refinement, and a final
house-price analytics project, applied to used-car, laptop, insurance and
house-price datasets. The notebooks are hosted in this portfolio repository.

**Repository:** [github.com/PuGuanhua/data-science-portfolio](https://github.com/PuGuanhua/data-science-portfolio)

### CISC7204 Assignment 02 — Module Work (Modules 1–5)

Coursework organised by module in a dedicated public repository.

**Repository:** [github.com/PuGuanhua/CISC7204-mc644061-2026GitHub](https://github.com/PuGuanhua/CISC7204-mc644061-2026GitHub)

---

## Peer review

This portfolio was reviewed by a classmate (Chen Weilin, mc664421) on
2026-11-30. The feedback and the improvements made in response, with commit
links, are recorded in [FEEDBACK.md](FEEDBACK.md).

---

_Last updated: November 2026_