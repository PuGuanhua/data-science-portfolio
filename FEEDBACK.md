# Peer Review Record — Data Science Portfolio

**Reviewer:** Chen Weilin (mc664421), CISC7204 Class C, University of Macau
**Review received:** 2026-11-30, via chat (full text preserved below)
**Reviewed artefacts:** live portfolio site <https://puguanhua.github.io/data-science-portfolio/> and the linked repositories.

This file records the peer feedback and the concrete improvements made in
response, with the corresponding commits, so the feedback-to-revision chain is
identifiable (CISC7204 Student Self-Check List, "Feedback and Responsible
Sharing").

---

## 1. Feedback (verbatim)

> **My take**
>
> **What I really like:**
> You actually tested a claim instead of just vibes. You took a thing people say — "scoring 20+ is way more common now" — turned it into something you can measure, checked it, and then said "yeah, mostly, but not perfectly." That kind of "partly supported" answer instead of a triumphant "confirmed!" is exactly what makes someone look like a real analyst rather than a chart-maker.
> You did the unglamorous stuff right. You admitted the 40-game cutoff was a classroom choice, not some official NBA rule. You re-ran everything with a 20-game cutoff to see if the answer would flip (it didn't). You even went back and hand-checked the 2024-25 number. Nobody makes you do that — which is exactly why it stands out.
> You're honest about what the data can't tell you. No usage rate, no pace, no age — so you can't say why scoring went up, and you say so plainly. You also caught the classic trap of clarifying that points is per-game, not a season total. Good instincts.
> Everything runs, and you came clean about AI. The data's in the repo, there's a requirements file, the README says where the data came from, and your AI declaration spells out what the models did versus what you did. That honesty reads as confidence, not weakness.
>
> **What's holding it back:**
> It's one project. And it's homework. Right now the page feels like "here's an assignment I did," not "here's the kind of work I do." The irony is you're sitting on something much better — your CISC7204 final project, the whole 51-region unemployment-vs-spending panel with clustered standard errors and a one-command rerun — and it's nowhere on the page.
> No error bars, no intervals. You say the share "roughly doubled," but 7% of ~284 players is a small-ish sample. Slap some Wilson intervals on those bars and suddenly "doubled" is a statistical claim, not just eyeballing.
> Your skills list writes checks your projects don't cash. You list SQL and scikit-learn, but the only project on display is pandas and matplotlib. Recruiters notice that gap.
> Little polish things. The repo has no description, "data-science-project" is a forgettable name, and the page has no way to contact you, no link to your GitHub profile, no CV.
>
> **One suggestion**
> Put your CISC7204 final project on the page — and put it first. It's already done, already public, and honestly it's a much heavier lift than the NBA exercise: four messy data sources wrangled into one clean panel, bootstrap and permutation tests with honest caveats, two-way clustered errors, eleven annotated charts, and a runner that rebuilds the whole thing with one command. Leading with that instantly changes the story from "I did a class exercise" to "I can run a full analysis end to end — cleaning, inference, visualization, reproducibility." While you're in there, add confidence intervals to the NBA chart and drop your contact info and GitHub link at the top of the page. Ten minutes of work, big difference.
>
> **Bottom line:** your instincts for honesty and reproducibility are genuinely good. The problem isn't the quality — it's that you're only showing one small piece of what you've actually built. And you already have the material to fix that.

---

## 2. Improvements made in response

| # | Feedback point | Action taken | Evidence (commit / change) |
|---|---|---|---|
| 1 | Put the CISC7204 final project on the page, first | The semester project (Unemployment and Consumption Growth, 51 jurisdictions, 1,275 state-years, clustered SEs, one-command rerun) was added as Project 1 on the portfolio site. Note: this commit predates the review — the reviewer appears to have seen a cached older page; the ordering was re-verified after the review. | `data-science-portfolio` commit [`71a792a`](https://github.com/PuGuanhua/data-science-portfolio/commit/71a792a255ff9b18f520f237bdab80480afe06a4) |
| 2 | Add Wilson confidence intervals to the NBA chart | Added `wilson_intervals.py` + `wilson_intervals.csv` to the NBA repo; regenerated `nba_share_trend.png` with Wilson 95% CI error bars (2015-16: 7.04% [4.60, 10.63]; 2024-25: 14.92% [11.30, 19.43] — non-overlapping); README and portfolio site updated with the interval-backed claim. | `data-science-project` commit [`fa044d1`](https://github.com/PuGuanhua/data-science-project/commit/fa044d18c853d489ac35192c21fec46218ce2319); `data-science-portfolio` commit [`071ffdc`](https://github.com/PuGuanhua/data-science-portfolio/commit/071ffdc7a8d8347265a0e072446e90f973ef9d33) |
| 3 | Skills list overclaims (SQL, scikit-learn not shown in projects) | Skills section split into "used in all projects below" (Python, pandas, NumPy, Matplotlib) vs "coursework" (SQL, Seaborn, scikit-learn); added statistical-inference foundations actually demonstrated (OLS, bootstrap, permutation, Wilson). | `data-science-portfolio` commit [`071ffdc`](https://github.com/PuGuanhua/data-science-portfolio/commit/071ffdc7a8d8347265a0e072446e90f973ef9d33) |
| 4 | Repos have no description | Descriptions set on all four public repositories (`cisc7204-Class_C-Team_04`, `data-science-portfolio`, `CISC7204-mc644061-2026GitHub`, `data-science-project`) via GitHub API on 2026-11-30. | Repository pages (About section) |
| 5 | No contact info / GitHub profile link on the page | Added GitHub profile link and a contact line at the top of the portfolio site. | `data-science-portfolio` commit [`071ffdc`](https://github.com/PuGuanhua/data-science-portfolio/commit/071ffdc7a8d8347265a0e072446e90f973ef9d33) |
| 6 | NBA project page lacks a limitation statement | Added an explicit Limitation paragraph (no usage rate / possessions / age / opponent strength; group trend ≠ individual improvement). | `data-science-portfolio` commit [`071ffdc`](https://github.com/PuGuanhua/data-science-portfolio/commit/071ffdc7a8d8347265a0e072446e90f973ef9d33) |
| 7 | Forgettable repo name; no CV | Deferred deliberately: renaming `data-science-project` would break URLs already registered in the course forum; a CV will be added when available. Recorded here for transparency. | — (future work) |

AI-usage declarations in the affected READMEs were updated to disclose AI
assistance on these revisions (Doubao, 2026-11-30).

---

## 3. Verification

- Live site after revisions: <https://puguanhua.github.io/data-science-portfolio/>
- NBA chart with intervals: <https://raw.githubusercontent.com/PuGuanhua/data-science-project/main/nba_share_trend.png>
- Interval table: [`wilson_intervals.csv`](https://github.com/PuGuanhua/data-science-project/blob/main/wilson_intervals.csv)
- All commits above are public and timestamped 2026-11-30, on or after the review date.