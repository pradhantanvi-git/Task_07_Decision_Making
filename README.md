# Task 7 — Ethics, Reliability, and Stakeholder Report

This folder contains the stakeholder-facing report, code, prompts, raw LLM outputs, and appendices to reproduce results.

## Contents
- `Stakeholder_Report_Task7.md` — main report with uncertainty and ethics.
- `analysis_scripts/script_validation.py` — validation logic.

### Figures (all used or supporting)
- `figures/top_venues_chase_rate.png` — top venues by chase win rate (>=5 matches).
- `figures/first_innings_scores_boxplot.png` — first-innings score distribution at top 5 venues.
- `figures/toss_winner_vs_match_winner.png` — matches where toss winner also won vs lost.
- `figures/close_game_win_rates.png` — close-game win rates by team with 95% CI.
- `figures/llm_vs_python_heatmap.png` — ChatGPT vs Claude vs Python answers for Q6–Q8 (heatmap).

### Prompts and LLM Outputs
- `prompts/ChatPT_prompt.md` — LLM prompt used in Task 5.
- `llm_outputs/ChatGPT_LLM_analysis.md` — raw LLM outputs.

### Appendices
- `appendix/Task06_README.md` — Task 6 deep-fake project README.
- `appendix/interview_script_IPL2022.txt` — Task 6 AI street-interview script.
- `appendix/ChatGPT_Error_Analysis.md` — GPT error analysis.
- `appendix/Claude_Error_Analysis.md` — Claude error analysis.

## How to Reproduce
1. Python 3.x; install `pandas numpy matplotlib`.
2. Set seeds: `numpy.random.seed(42)`.
3. Run: `python analysis_scripts/script_validation.py`.
4. Open: `Stakeholder_Report_Task7.md`.

## LLM Labeling
LLM-assisted sections are labeled in the report. Prompts and raw outputs are included for audit.
