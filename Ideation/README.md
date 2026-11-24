# Ideation

I worked with AI to start my research process (Claude Sonnet 5.5) and were used to explore ideas for the project. They are not the final work. I wanted to quickly get some prototypes with AI to see what works and what direction I want to polish and move in for my final pass. This section will be more heavily AI usage just for my coding exploration, but for my final notebooks the code will be mostly me.

For the ideation section all of them use MIMIC-IV 3.1 (hosp tables) with the target "high chronic comorbidity burden" (Charlson >= 2) predicted from the first 24 hours of the admission, evaluated on a time-based split (train 2008-2013, validation 2014-2016, test 2017-2022). Labs, admission type and demographics only, no drug columns. Any LLM calls run locally with Ollama (medgemma:4b), so no MIMIC rows leave the machine.

## What was tried

| Notebook | Idea | Outcome |
|---|---|---|
| notebook1_make_data, notebook1b_make_time_split_data_v2 | Build the cohort and the random / time-based splits | Data prep |
| notebook2_llm_weighted_xgboost | LLM rates each boosting tree and sets its weight | No gain over random weights |
| notebook3_quick_tests | Smaller data, planted junk columns, sharper weights | No gain |
| notebook4_random_forest | LLM rates random forest trees | No gain |
| notebook5_llm_row_weights_v2 | LLM rates each row blind and the rating weights training rows | About +0.009 AUROC on the later test period, not on validation |
| notebook6_cheap_llm_checks | Rating as a feature, controls, subset checks | Small, inconsistent |
| notebook7_labs_only_headroom | Learning curve and feature-group check | Shows how much room there is at each data size |
| notebook8_llm_lab_ranges | LLM-written lab reference ranges as features | No gain |
| notebook9_llm_combinations | LLM rating column plus LLM tree actions, XGBoost and random forest, small and large data | All effects within noise, tree ratings do not track tree usefulness |
| notebook10_limited_data | Limited labeled data (20 to 500 rows): blend model with LLM rating | Large gain over label-only models, but most of it comes from any simple prior (age alone), the LLM adds about 0.005 to 0.015 |
| notebook11_explainability | SHAP plus an LLM explanation shown the relevant trees | Faithful to SHAP, trees add no measurable benefit, human preference test still to do |

## Notes

- Every LLM variant was compared with a random or simple control, since several early "gains" disappeared once the control was added.
- MedGemma was trained on MIMIC-CXR, and the ICD-9 to ICD-10 switch (October 2015) falls inside the split. Both are limitations.
