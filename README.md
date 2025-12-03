# Feasible Dietary Pathways to 2035: Health, Economic, and Climate Co-benefits

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)

## Overview

This repository contains code and documentation for:

**"Feasible Dietary Pathways to 2035: Country-Level Health, Economic, and Climate Co-benefits Across Ten Food Systems"**

We demonstrate that culturally feasible dietary modifications by 2035 can achieve simultaneous health, economic, and environmental benefits across diverse food systems.

## ⚠️ Data Availability

This repository provides **code and methodology** for reproducibility. 

| Content | Status |
|---------|--------|
| Analysis code | ✅ Available |
| Sample data | ✅ Available |
| Documentation | ✅ Available |
| **Result figures** | ⏳ Upon publication |
| **Result tables** | ⏳ Upon publication |
| **Manuscript** | ⏳ Upon publication |

**Full results will be released upon acceptance of the associated manuscript.**

## Methodology Highlights

- Linear Programming optimization with ±50% cultural feasibility constraints
- 10 diverse countries: Brazil, China, Egypt, Ethiopia, India, Indonesia, South Africa, UK, USA, Vietnam
- Multi-dimensional assessment: Health (DALYs), Economics (cost), Environment (GHG), Nutrition
- Robust validation: Monte Carlo simulation, sensitivity analyses, temporal trends

## Key Features

- **Linear Programming Optimization**: Minimize distance to Theoretical Minimum Risk Exposure Levels (TMRELs)
- **Cultural Feasibility Constraint**: ±50% window around baseline consumption
- **10 Diverse Countries**: Brazil, China, Egypt, Ethiopia, India, Indonesia, South Africa, UK, USA, Vietnam
- **Multi-dimensional Assessment**: Health (DALYs), Cost, Environment (GHG), Nutrition (7 micronutrients)
- **Robust Validation**: Monte Carlo simulation (n=1,000), sensitivity analyses, temporal trends

## Repository Structure

```
├── code/                           # Analysis scripts ✅
│   ├── 01_data_extraction/        # FAO/GBD data extraction
│   ├── 02_optimization/           # Linear programming solver
│   ├── 03_analysis/               # Monte Carlo & sensitivity
│   ├── 04_visualization/          # Figure generation scripts
│   └── 05_supplementary/          # Supplementary table scripts
│
├── data/                          # Input data
│   ├── sample/                    # Sample data for testing ✅
│   └── README_DATA.md            # Data sources documentation ✅
│
├── results/                       # Output files (⏳ post-publication)
│   ├── figures/                   # PNG figures (300 DPI)
│   └── tables/                    # Supplementary tables CSV
│
├── docs/                          # Documentation
│   └── REPRODUCIBILITY.md         # Step-by-step replication guide ✅
│
├── tests/                         # Unit tests ✅
│
├── LICENSE                        # MIT License
├── README.md                      # This file
├── CONTRIBUTING.md                # Contribution guidelines
├── CHANGELOG.md                   # Version history
└── requirements.txt               # Python dependencies
```

## Quick Start

### Installation
```bash
git clone https://github.com/yourusername/feasible-diets-2035.git
cd feasible-diets-2035
pip install -r requirements.txt
```

### Run Sample Scripts

```bash
# Generate demonstration graphical abstract
python code/04_visualization/generate_graphical_abstract.py

# Generate sample supplementary tables
python code/05_supplementary/generate_table_s1_temporal_trends.py
python code/05_supplementary/generate_table_s2_supply_sensitivity.py
python code/05_supplementary/generate_table_s3_perturbation.py
```

See `docs/REPRODUCIBILITY.md` for full methodology details.

## Data Sources

All data from publicly available sources:
1. **GBD 2023**: Dietary intake and disease burden ([IHME](http://ghdx.healthdata.org/gbd-2023))
2. **FAO FBS 2023**: National food supply ([FAOSTAT](https://www.fao.org/faostat/en/#data/FBS))
3. **FAO CAHD 2021**: Food prices ([FAO](https://www.fao.org/faostat/en/#data/CAHD))
4. **Poore & Nemecek 2018**: GHG emissions ([Science](https://doi.org/10.1126/science.aaq0216))
5. **USDA FoodData Central**: Nutrient composition ([USDA](https://fdc.nal.usda.gov/))

See `data/README_DATA.md` for details.

## Key Features

- **Triple-Win Optimization**: Simultaneous health, economic, and environmental benefits across 10 diverse countries
- **Cultural Feasibility**: ±50% constraint ensures realistic dietary transitions
- **Robustness**: Results stable across Monte Carlo simulations (n=1,000), supply scenarios, and temporal validation (2019-2023)
- **Open Methodology**: Complete code for linear programming optimization, health impact assessment, and multi-dimensional evaluation

## Citation

If you use this code or data:

```bibtex
@article{Author2025FeasibleDiets,
  title={Feasible Dietary Pathways to 2035: Country-Level Health, Economic, and Climate Co-benefits},
  author={[Authors]},
  journal={[Journal]},
  year={2025},
  url={https://github.com/yourusername/feasible-diets-2035}
}
```

## License

- **Code**: MIT License
- **Data**: See individual source licenses in `data/README_DATA.md`

## Contact

**Corresponding Author**: [Name] ([email@institution.edu])  
**Issues**: https://github.com/yourusername/feasible-diets-2035/issues

## Acknowledgments

Data from GBD (IHME), FAO, USDA, and Poore & Nemecek (2018).

---

**Last Updated**: December 3, 2025  
**Status**: ✅ Ready for Publication | 🔄 Maintained | 📖 Documented
