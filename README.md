# Environmental Risk Assessment of Emerging Contaminants (ERAEC)

Basic machine learning workflow and configuration files for chemical-biological data integration and pattern discovery purposes.
This project explores how machine learning (ML) can identify and prioritize emerging contaminants (ECs) that disrupt microbial functions in various environments. It focuses on pattern discovery rather than predictive modeling, demonstrating how ML-based workflows highlight chemicals most likely driving community shifts or pathway disturbances. It stands for an example for integrated chemical-biological environmental risk assessment (ICBERA).

Key Objectives

- Data Integration: Combine EC concentration data (often scaled by PNEC) with metagenomic or omics-derived endpoints (e.g., ARG abundance, metabolic pathways).

- Modeling Framework: Apply gradient boosting or random forest models with feature selection, cross-validation, and interpretability tools (SHAP, PDP).

Methodology Highlights:

- Preprocessing:  

  - Log-transform and normalize concentration/PNEC ratios or concentrations, depending on YAML configuration files.
  
  - Normalize biological endpoints, depending on YAML configuration files.
  
  - Filter out low-detection features.

- Cross-Validation:
  - 5-fold cross-validation for both hyperparameter tuning and model evaluation
  - Leave-One-Dataset-Out (LODO) cross-validation available to respect site boundaries
  - Interpretation: CV R² represents variance explained within dataset under p ≫ n conditions, indicating reproducible structure sufficient for interpretable candidate driver prioritization
  - Future Enhancement: Stricter validation (fully nested CV, external test sets) appropriate as larger, paired datasets become available


Interpretability:

  - XGBoost feature importance.
  
  - SHAP summary plots.
  
  - Partial dependence curves to show concentration–response thresholds.

Case Studies:

- Case1_leachate:
    - Landfill Leachate: Highly contaminated environment analyzed for carbon/nitrogen metabolic pathways.

- Case2_arg:
    - Yangtze River Sediment: Broader antibiotic and heavy metal contamination profiles linked to ARG dissemination.

# Repository Contents

Main_workflow/: Python scripts for data preprocessing, model training, and interpretability plots (with YAML configuration files).

data/: All relevant datasets for both cases in Main_workflow/.

Biodata_preprocessing: Describe the packages we used to process the biological data, which are irrelevant for the Main_workflow.



# Requirements

OS & Environment: Windows 11, Python 3.12.7 (tested on VS Code).

Dependencies (install via pip install -r requirements.txt or individually):

```
pandas numpy scikit-learn xgboost matplotlib seaborn shap pyyaml scipy networkx brokenaxes torch
```

Installation typically takes 5–10 minutes on a standard desktop (Windows 11, Python 3.12.7). Running either case study completes in under 10 minutes with the provided demo data.

# Instruction

1. Download the data from data/, YAML configuration and scripts for the case studies from Main_workflow/.

2. Edit file paths in configuration_path.yaml and configuration_arg.yaml.

  - YAML configuration files should be placed in the same directory with the scripts. 

4. Run:

  - case1_path_main.py for pathway case study.
  
  - case2_arg_main.py for ARG case study.
Results (figures, feature rankings, SHAP plots) will be saved automatically.

# Licensing

License: MIT License (OSI-approved). See LICENSE file for details.

# Contact & Contributing

Contributors: Hanlin Cui, Bin Liang, Aijie Wang
OrganizationL: State Key Laboratory of Urban Water Resource and Environment, School of Civil & Environmental Engineering, Harbin Institute of Technology.
Contributions: Feel free to open issues or pull requests for improved data integration, advanced ML models, or additional visualization features.
For questions or collaboration, contact 21B929086@stu.hit.edu.cn; liangbin1214@hit.edu.cn
