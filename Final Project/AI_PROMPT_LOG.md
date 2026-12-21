# AI Prompt Log

* **Tool used:** Gemini
* **Purpose:** Syntax help for pandas data merging/cleaning, hypothesis structuring and statistic test efficiency, matplotlib chart formatting, and README structuring.
* **Key prompts:**
  1. Comparing local `.zip` CSV loading vs. `kagglehub` for reproducibility.
  2. Understanding pandas inspection syntax (`shape`, `columns.tolist()`, `head()`).
  3. Filtering `nominations.csv` and left-joining `games.csv` on `game_qid` to create `release_quarter` and `is_q4`.
  4. Selecting explainable statistical tests (`ttest_ind` and `chi2_contingency`) instead of non-parametric alternatives, and stating $H_0$/$H_a$ beforehand.
  5. Generating 3 labeled matplotlib bar charts and interpreting pooled monthly nomination volume vs. per-game averages.
  6. Structuring `README.md` and the 3–5 minute walkthrough outline.
* **Verification:** Had to verify all generated info, corrected overshooting with generation, fixed errors in missing hypotheses.