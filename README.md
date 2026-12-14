# Predicting Repeat Purchases with ML – Group 30

Machine Learning 1 group project (Master in Data Science, NOVA IMS, 2026/2027)

**Group members:** Tiago, Kilian, Pia, Chantal

## Repository structure

```
ML_Group30_main/
├── data/
│   ├── raw/          # train.csv, test.csv, clientes.csv, sample_submission.csv
│   └── interim/      # purchases_train.csv, written by Notebook 1
├── logs/             # chosen_settings.json and final_model.json, written by Notebook 2
├── notebooks/
│   ├── Project_Group30_1_exploration_preprocessing.ipynb
│   ├── Project_Group30_2_classification.ipynb
│   ├── Project_Group30_3_openended_deployment.ipynb
│   ├── Project_Group30_experiments.ipynb
│   └── preprocessing.py
├── results/          # submission file, written by Notebook 3
└── environment.yml
```

## Notebooks

| Notebook | Content |
|---|---|
| 1 – Exploration & Preprocessing | Group member contribution, abstract, Section I (business needs) and Section II (data exploration and preprocessing) |
| 2 – Classification | Section III: assessment strategy, feature selection, tuning and comparison of the candidate models |
| 3 – Open-ended & Deployment | Section IV (open-ended section) and Section V (deployment, final predictions for test.csv) |
| Experiments | Supporting experiments: Error analysis, variants of the final model and hyperparameter studies |

preprocessing.py contains the shared preparation steps and pipeline functions that the notebooks import.

