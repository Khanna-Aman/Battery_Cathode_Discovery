# System Architecture

## Overview

This project implements a **Physics-Guided Generative Design** system for discovering novel battery cathode materials. The architecture follows a 5-phase pipeline approach.

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    BATTERY CATHODE MATERIALS DISCOVERY                   │
│                         Architecture Overview                            │
└─────────────────────────────────────────────────────────────────────────┘

    ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
    │ PHASE I  │───▶│ PHASE II │───▶│ PHASE III│───▶│ PHASE IV │───▶│ PHASE V  │
    │  Domain  │    │ Feature  │    │   Seed   │    │ Evolution│    │Validation│
    │ Mapping  │    │ Engineer │    │Generation│    │  (NSGA)  │    │  (DoA)   │
    └──────────┘    └──────────┘    └──────────┘    └──────────┘    └──────────┘
```

---

## Directory Structure

```
02_Materials_Science_Project/
├── src/                          # Source code modules
│   ├── data/                     # Phase I: Data processing
│   │   ├── mp_fetcher.py         # Kaggle data loading
│   │   ├── negative_generator.py # Synthetic negative generation
│   │   ├── stoich_clusterer.py   # K-Means clustering
│   │   └── cli.py                # Phase I CLI
│   │
│   ├── features/                 # Phase II: Feature engineering
│   │   ├── base_encoder.py       # Base atomic properties
│   │   ├── interaction_encoder.py# Interaction features
│   │   ├── mendeleev_encoder.py  # Complete encoder (17 features)
│   │   ├── feature_pipeline.py   # Feature extraction pipeline
│   │   └── cli.py                # Phase II CLI
│   │
│   ├── knowledge/                # Phase III: Seed generation
│   │   ├── rag_engine.py         # RAG for forgotten candidates
│   │   ├── triz/                 # TRIZ-based modifications
│   │   │   └── agent.py          # TRIZ agent
│   │   ├── combinatorial/        # Systematic substitutions
│   │   │   └── generator.py      # Combinatorial generator
│   │   ├── seed_merger.py        # Merge all engines
│   │   └── cli.py                # Phase III CLI
│   │
│   ├── evolution/                # Phase IV: Optimization
│   │   ├── surrogate_model.py    # XGBoost capacity predictor
│   │   ├── nsga2_optimizer.py    # NSGA-II implementation
│   │   ├── physics_constraints.py# Charge neutrality, Goldschmidt
│   │   ├── genetic_operators.py  # Crossover, mutation
│   │   ├── pareto_analyzer.py    # Pareto frontier analysis
│   │   └── cli.py                # Phase IV CLI
│   │
│   └── validation/               # Phase V: Validation
│       ├── hallucination_filter.py # Faraday's Law check
│       ├── domain_of_applicability.py # DoA check
│       ├── shap_explainer.py     # SHAP analysis
│       ├── validation_pipeline.py# Main validation pipeline
│       └── cli.py                # Phase V CLI
│
├── notebooks/                    # Jupyter notebooks
│   ├── Phase_I_Testing.ipynb     # Phase I wrapper notebook
│   ├── Phase_I_Standalone.ipynb  # Phase I standalone notebook
│   ├── Phase_II_*.ipynb          # Phase II notebooks
│   ├── Phase_III_*.ipynb         # Phase III notebooks
│   ├── Phase_IV_*.ipynb          # Phase IV notebooks
│   └── Phase_V_*.ipynb           # Phase V notebooks
│
├── outputs/                      # Generated outputs
│   ├── phase_1/                  # Phase I outputs
│   ├── phase_2/                  # Phase II outputs
│   ├── phase_3/                  # Phase III outputs
│   ├── phase_4/                  # Phase IV outputs
│   └── phase_5/                  # Phase V outputs
│
├── Data/                         # Input data
│   └── data_mp_battery.csv       # Kaggle battery materials dataset
│
├── Reference_Docs/               # Project documentation
│   ├── Approach.md               # Scientific approach
│   └── Detailed_ImplementationPlan_Phase_*.md
│
└── docs/                         # Project documentation
    ├── PROJECT_COMPLETION_ANALYSIS.md
    ├── ARCHITECTURE.md           # This file
    ├── INSTALLATION.md           # Setup instructions
    └── USAGE.md                  # How to run each phase
```

---

## Core Components

### 1. Data Pipeline (Phase I)
- **Input**: Kaggle battery materials CSV (6,683 materials)
- **Processing**: Filter Li-ion cathodes, generate negatives, cluster
- **Output**: 1,363 materials (933 positive + 430 negative), 3 clusters

### 2. Feature Engineering (Phase II)
- **Input**: Phase I output CSV
- **Processing**: Extract 17 physics-aware features per material
- **Output**: Feature matrix (N × 17), target vector

### 3. Seed Generation (Phase III)
- **Input**: Domain knowledge, TRIZ principles
- **Processing**: 3 engines (RAG, TRIZ, Combinatorial)
- **Output**: 28 unique seed candidates

### 4. Evolutionary Optimization (Phase IV)
- **Input**: Features, seeds, surrogate model
- **Processing**: NSGA-II with physics constraints
- **Output**: 100 Pareto-optimal candidates

### 5. Validation (Phase V)
- **Input**: Pareto frontier candidates
- **Processing**: Hallucination filter, DoA check
- **Output**: Validated candidates with confidence scores

---

## Key Design Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Data Source | Kaggle CSV | MP API has Python 3.10 issues |
| ML Model | XGBoost | Fast, interpretable, works with small data |
| Optimization | NSGA-II | Industry standard for multi-objective |
| Features | 17 physics-aware | Captures atomic interactions |
| Validation | Faraday's Law | Fundamental physics constraint |

---

## Technology Stack

- **Python 3.10.12** (WSL Ubuntu)
- **XGBoost** - Surrogate model
- **DEAP** - NSGA-II optimization
- **pymatgen** - Chemical formula parsing
- **mendeleev** - Element properties
- **scikit-learn** - Clustering, preprocessing
- **pandas/numpy** - Data manipulation
- **matplotlib/seaborn** - Visualization

---

*Architecture Document - Last Updated: February 2, 2026*

