    # IPL 2022 — Stakeholder Decision Report with Ethics & Reliability (Task 7)
    **One-line purpose:** Turn prior LLM narrative into actionable, risk-tiered decisions with uncertainty and ethical guardrails.

    ## Executive Summary
    Recommendation: Use venue one-pagers with confidence intervals to choose between predefined chase/defend plans at the toss (low risk). 
    Rationale: Chasing vs defending is balanced overall (37 vs 37), but venue chase rates vary; Wankhede 13/21 = 61.9% (95% CI 40.9–79.2%). 
    Confidence: moderate (see Methods).
    Additional notes: Do not automate personnel decisions; require human/HR/legal review (high risk).

    ## Background & Decision Question
    Translate LLM narrative and AI-street interview into decisions for pre-match planning while managing risk and ethics. 
    Decision: how to allocate prep time toward toss, chase, defend, and venue tactics without over-relying on unvalidated LLM outputs.

    ## Data & Methods (brief)
    Data: Course-provided IPL-2022 match-level CSV.
    Methods: pandas descriptives; Wilson 95% CI for proportions; bootstrap 95% CI for means (10k resamples; seeds fixed). Close game = ≤10 runs or ≤3 wickets; min 3 such games.
    Seeds: numpy.random.seed(42).

    ## Findings (with visualizations and uncertainty)
    - Most wins: Gujarat (12).
    - Most POTM: Kuldeep Yadav (4).
    - Toss→match: 36/74 = 48.6% (95% CI 37.6–59.8%).
    - Gujarat wins: chasing 8, defending 4.
    - POTM top innings: Quinton de Kock 140; Jos Buttler 116; Rajat Patidar 112.
    - Defend vs chase overall: Runs 37, Wickets 37 (chasing share 50.0% ; 95% CI 38.9–61.1%).
    - Batting-friendly: Brabourne Stadium, Mumbai mean first inns 177.2 (95% bootstrap CI 156.6–193.9).
    - Chase-friendly: Wankhede Stadium, Mumbai 13/21 = 61.9% (95% CI 40.9–79.2%).

    ### Close-game performance (≤10 runs or ≤3 wickets; min 3 close games)
       team  close_games  wins  win_rate   ci_low  ci_high
       Gujarat      3      2     0.666667 0.207660 0.938508
       Lucknow      3      2     0.666667 0.207660 0.938508
       Mumbai       3      1     0.333333 0.061492 0.792340
       Kolkata      4      0     0.000000 0.000000 0.489891

    ## Recommendations (tiered by risk)
    **Operational (low):** Publish venue one-pagers with CIs; maintain two toss plans; keep human override.
    **Investigatory (medium):** Collect dew/humidity/night flags; run post-match audits; test close-game drills.
    **High-stakes (high):** No personnel actions from descriptives; require HR/legal and committee review; establish model risk memo before any automation.

    ## Ethical / Legal Concerns
    Synthetic media must include disclosure; no cloning real voices without informed consent. Attribute data/tools; validate numbers with code; archive prompts and raw outputs for audit.

    ## Next Steps & Validation Plan
    Push repo; include seeds and scripts to reproduce tables/figures. Submit Qualtrics log and repo link by due date.

    ## LLM Content Labeling
    The interview script and portions of narrative are LLM-assisted (model: GPT-4 class). Prompts: prompts/ChatPT_prompt.md; raw outputs: llm_outputs/ChatGPT_LLM_analysis.md. The statistics in this report were computed with Python and include uncertainty intervals.
