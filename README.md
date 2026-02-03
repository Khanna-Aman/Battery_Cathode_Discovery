# 🔋 Physics-Guided Generative Design of Battery Cathodes

> **Novel battery cathode materials discovery via Structure-Free Chemical Encoding and Multi-Objective Evolutionary Algorithms**

[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Status: Complete](https://img.shields.io/badge/Status-Complete-green.svg)]()
[![Research Paper](https://img.shields.io/badge/Paper-ResearchGate-00CCBB.svg)](https://www.researchgate.net/publication/400368393_A_Theoretical_Framework_for_the_Physics_Guided_Generative_Design_of_High-Capacity_Battery_Cathodes_via_Structure_Free_Chemical_Encoding)

---

## 📄 Research Paper

**[A Theoretical Framework for the Physics-Guided Generative Design of High-Capacity Battery Cathodes via Structure-Free Chemical Encoding](https://www.researchgate.net/publication/400368393_A_Theoretical_Framework_for_the_Physics_Guided_Generative_Design_of_High-Capacity_Battery_Cathodes_via_Structure_Free_Chemical_Encoding)**

This repository contains the complete implementation of the framework described in the research paper. If you use this work, please cite:

```bibtex
@article{khanna2025battery,
  title={A Theoretical Framework for the Physics-Guided Generative Design of High-Capacity Battery Cathodes via Structure-Free Chemical Encoding},
  author={Khanna, Aman},
  journal={ResearchGate},
  year={2025},
  month={February},
  url={https://www.researchgate.net/publication/400368393}
}
```

---

## 🎯 Project Overview

This project implements a **Hybrid Knowledge System** for discovering novel high-capacity battery cathode materials. Unlike traditional approaches that rely on crystal structure data, our system uses **structure-free chemical encoding** combined with physics-based constraints.

### Key Innovations

- **Anti-Survivorship Bias**: Training on both successful materials AND synthetic "failures"
- **Physics Guardrails**: Charge neutrality, Goldschmidt tolerance factor validation
- **Hybrid Knowledge Engines**: Literature mining (RAG), TRIZ principles, combinatorial expansion
- **Multi-Objective Optimization**: NSGA-II balancing capacity AND stability
- **Hallucination Filter**: Faraday's Law validation to catch impossible predictions

---

## 📊 Results

| Metric | Value |
|--------|-------|
| Materials Processed | 1,363 (933 positive + 430 negative) |
| Features Engineered | 17 physics-aware features |
| Seed Candidates | 28 from 3 knowledge engines |
| Pareto-Optimal Candidates | 100 |
| Top Capacity Achieved | 256.56 mAh/g (Li₂MoO₃) |
| Validation Pass Rate | ~90% (Faraday's Law check) |

---

## 🏗️ Architecture

```
┌──────────────────────────────────────────────────────────────────────┐
│                     5-PHASE DISCOVERY PIPELINE                        │
└──────────────────────────────────────────────────────────────────────┘

  Phase I          Phase II         Phase III        Phase IV         Phase V
┌──────────┐    ┌──────────┐    ┌──────────────┐  ┌──────────┐    ┌──────────┐
│  Domain  │───▶│ Feature  │───▶│    Seed      │─▶│ Evolution│───▶│Validation│
│ Mapping  │    │Engineer  │    │  Generation  │  │ (NSGA-II)│    │  (DoA)   │
│          │    │          │    │              │  │          │    │          │
│ • Kaggle │    │ • 17     │    │ • RAG Engine │  │ • XGBoost│    │• Faraday │
│ • Synth- │    │   physics│    │ • TRIZ Agent │  │ • Physics│    │• Physics │
│   etics  │    │   features│   │ • Combinat.  │  │ • Pareto │    │• SHAP    │
│ • K-Means│    │          │    │              │  │          │    │          │
└──────────┘    └──────────┘    └──────────────┘  └──────────┘    └──────────┘
    ↓               ↓                ↓                ↓               ↓
  933+430         17 × N           28 seeds        100 optimal    Top candidates
  materials       features                         candidates     with confidence
```

---

## 🚀 Quick Start

### Installation

```bash
# Clone repository
git clone <repository-url>
cd 02_Materials_Science_Project

# Install dependencies (WSL/Linux recommended)
pip install pandas numpy scikit-learn xgboost deap pymatgen mendeleev matplotlib seaborn
```

### Run Full Pipeline

```bash
# Phase I: Domain Mapping (~35 seconds)
wsl python3 -m src.data.cli all --verbose

# Phase II: Feature Engineering (~10 seconds)
wsl python3 -m src.features.cli --verbose

# Phase III: Seed Generation (~5 seconds)
wsl python3 -m src.knowledge.cli all --max-candidates 100

# Phase IV: Evolution (~2 minutes)
wsl python3 -m src.evolution.cli all --generations 20 --verbose

# Phase V: Validation (~30 seconds)
wsl python3 -m src.validation.cli validate --verbose
```

### Run Notebooks

```bash
# Start Jupyter
jupyter notebook notebooks/

# Open Phase_I_Standalone.ipynb through Phase_V_Standalone.ipynb
```

---

## 📁 Project Structure

```
02_Materials_Science_Project/
├── src/                    # Source code (33 Python scripts)
│   ├── data/               # Phase I: Data processing
│   ├── features/           # Phase II: Feature engineering
│   ├── knowledge/          # Phase III: Knowledge engines
│   ├── evolution/          # Phase IV: NSGA-II optimization
│   └── validation/         # Phase V: Validation pipeline
├── notebooks/              # Jupyter notebooks (10 total)
├── outputs/                # Generated outputs by phase
├── Data/                   # Input data (Kaggle CSV)
├── Reference_Docs/         # Original approach & plans
└── docs/                   # Project documentation
```

---

## 📚 Documentation

| Document | Description |
|----------|-------------|
| [Architecture](docs/ARCHITECTURE.md) | System design and component overview |
| [Installation](docs/INSTALLATION.md) | Setup instructions for WSL/Linux |
| [Usage Guide](docs/USAGE.md) | CLI commands and notebook usage |
| [Completion Analysis](docs/PROJECT_COMPLETION_ANALYSIS.md) | 92% completion vs objectives |

---

## 🔬 Scientific Approach

### The Problem
Traditional ML models for materials discovery suffer from **survivorship bias** - they only see successful materials in databases like Materials Project, leading to overconfident predictions.

### Our Solution
1. **Anti-Survivorship**: Generate synthetic "failures" (charge violations, absurd stoichiometries)
2. **Physics Features**: 17 features capturing ionicity, strain, VEC, size mismatch
3. **Knowledge Engines**: Extract forgotten candidates from literature, apply TRIZ innovation principles
4. **Constrained Evolution**: NSGA-II with charge neutrality and Goldschmidt constraints
5. **Hallucination Check**: Validate against Faraday's Law theoretical maximum

---

## 🛠️ Technology Stack

- **Python 3.10** - Core language
- **XGBoost** - Surrogate model for capacity prediction
- **DEAP** - NSGA-II multi-objective optimization
- **pymatgen** - Chemical composition parsing
- **mendeleev** - Element property database
- **scikit-learn** - Clustering and preprocessing
- **pandas/numpy** - Data manipulation
- **matplotlib/seaborn** - Visualization

---

## 📈 Roadmap & Status

| Phase | Module | Status |
| :--- | :--- | :--- |
| **I** | **Domain Mapping** | ✅ Complete |
| **II** | **Feature Engineering** | ✅ Complete |
| **III** | **Seed Generation** | ✅ Complete |
| **IV** | **Optimization** | ✅ Complete |
| **V** | **Validation** | ✅ Complete |

---

## � Citation

If you use this work in your research, please cite:

```bibtex
@article{khanna2025battery,
  title={A Theoretical Framework for the Physics-Guided Generative Design of High-Capacity Battery Cathodes via Structure-Free Chemical Encoding},
  author={Khanna, Aman},
  journal={ResearchGate},
  year={2025},
  month={February},
  url={https://www.researchgate.net/publication/400368393}
}
```

**Paper:** [ResearchGate Publication](https://www.researchgate.net/publication/400368393_A_Theoretical_Framework_for_the_Physics_Guided_Generative_Design_of_High-Capacity_Battery_Cathodes_via_Structure_Free_Chemical_Encoding)

---

## 🤝 Contributing

Contributions are welcome! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

---

## �📝 License

MIT License - See [LICENSE](LICENSE) for details.

---

## 👤 Author

**Aman Khanna**
- ResearchGate: [View Profile](https://www.researchgate.net/profile/Aman-Khanna)
- GitHub: [@Khanna-Aman](https://github.com/Khanna-Aman)

---

*Last Updated: February 3, 2025*
