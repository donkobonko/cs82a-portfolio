# Does Release Timing Affect Success at The Game Awards? (2014–2025)

## Problem & Research Question
With the recent release of GTA VI and with it winning this year's Game of the Year, people have been a little shocked at how a game that just barely came out won all the awards, but last year a game that got release around the same time didn't even get nominated. So, that brought me to propose the following:

> **Question:** Does release timing (specifically Q4 proximity to the November eligibility deadline) significantly increase a game's nomination count and win rate across The Game Awards (2014–2025)?

**Short answer:** No. While more total nominations come from fall releases (volume), Q4 games average essentially the same number of nominations per game (**2.00 vs. 2.02**, *p* = 0.905) and win at a statistically indistinguishable rate (**21.3% vs. 19.5%**, *p* = 0.545) compared to Q1–Q3 releases.

## Data Source & License
* **Source:** The Game Awards (2014–2025) Nominees and Winners dataset (compiled from English Wikipedia articles and Wikidata via the `wbgetentities` API).
* **Files used:** `nominations.csv` (1,774 rows), `games.csv` (709 rows), `ceremonies.csv` (12 rows).
* **License:** CC BY-SA 4.0 (Wikipedia contributors) and CC0 1.0 (Wikidata).
* **PII:** None. All records describe public video games, studios, and award categories.

## Cleaning Log
1. **Start (`nominations.csv`):** 1,774 raw nomination rows.
2. **Filter to valid released game nominations:** Kept only `entity_type == "work"`, non-honorary (`is_honorary == False`), non-rescinded (`nomination_rescinded == False`), and excluded `Most Anticipated Game` (unreleased titles) → **1,353 rows** remaining (421 removed).
3. **Merge release dates:** Left-joined `games.csv` on `game_qid` to attach `is_video_game` and `first_release_month` → **1,353 rows** (0 lost in join).
4. **Drop non-video-games & missing release months:** Kept `is_video_game == True` and non-null `first_release_month` (1–12) → **1,256 final nominations** across **623 unique games** (97 removed).
5. **Feature engineering:** Derived `release_quarter` (`Q1`–`Q4`) and boolean `is_q4` from `first_release_month`.

## Key Findings & Visualizations

### 1. Average Nominations per Game by Release Quarter
![Average Nominations by Quarter](chart1_avg_noms_by_quarter.png)
* Game-level average nominations are nearly flat across all four quarters (~2.0 nominations/game).
* **Two-sample t-test (Q4 vs. Q1–Q3):** Q4 mean = **2.00** (*n* = 162) vs. Non-Q4 mean = **2.02** (*n* = 461), *t* = -0.119, ***p* = 0.905**. We fail to reject $H_0$.

### 2. Win Rate (%) by Release Quarter
![Win Rate by Quarter](chart2_win_rate_by_quarter.png)
* **Q2** actually posts the highest win rate (**25.8%**), followed by **Q4 (21.3%)**, Q3 (17.8%), and Q1 (16.0%).
* **Chi-square test (Q4 vs. Q1–Q3):** Q4 win rate = **21.3%** vs. Non-Q4 = **19.5%**, $\chi^2$ = 0.366, ***p* = 0.545**. We fail to reject $H_0$.

### 3. Total Nominations by Release Month (Jan–Dec)
![Total Nominations by Month](chart3_noms_by_month.png)
* Pooling 2014–2025 together, total nomination **volume** spikes in late summer/fall—explaining why late-year releases *feel* dominant even though per-game odds are not higher.

## Limitations
* Vote counts and jury scores are not published by The Game Awards; only nomination and winner outcomes are observed.
* The 2026 ceremony is not included in the dataset.
* Small, student, and fan games without a Wikipedia/Wikidata entry lack release-date metadata and were excluded during cleaning (97 rows dropped after merge).
* This analysis tests **association**, not causation (e.g., publishers may intentionally schedule high-budget AAA releases in Q4).

## How to Run
1. Clone this repository and open `Final Project/final_project.ipynb` in VS Code or Jupyter.
2. Ensure `tga_dataset/` contains `nominations.csv`, `games.csv`, and `ceremonies.csv` in the same folder.
3. Click **Kernel > Restart & Run All** to reproduce all tables, tests, and PNG charts.

## AI Use Disclosure
AI assistance (Gemini) was used to help with pandas syntax (`merge`, `groupby`, `crosstab`), `scipy.stats` hypothesis testing syntax, matplotlib chart formatting, and drafting this README structure, because I'm not trying to remember everything done in this long assignment. Like damn, I didn't even know I could put in pictures, learning that was so cool. The research question, cleaning judgment calls, verification of all outputs, and walkthrough voice are my own. Gemini also suggested making a separate `.md` file for the full AI Prompt Log, and I thought that sounded pretty cool, so I guess check out `AI_PROMPT_LOG.md` for the full log.