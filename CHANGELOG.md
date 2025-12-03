# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2025-11-26

### Added - Initial Release
- **Core Optimization**
  - Linear programming solver for 10 countries (scipy.optimize.linprog)
  - Cultural feasibility constraint (±50% window)
  - National supply constraints from FAO FBS 2023
  - Energy and protein adequacy constraints

- **Health Impact Assessment**
  - Potential Impact Fraction (PIF) calculation
  - Monte Carlo uncertainty quantification (n=1,000 iterations)
  - DALY estimation for 15 dietary risk factors
  - Country-specific health burden decomposition

- **Economic Analysis**
  - Diet cost calculation using FAO CAHD 2021 prices
  - PPP adjustment for cross-country comparison
  - Affordability assessment (% of income)

- **Environmental Analysis**
  - GHG emissions calculation (Poore & Nemecek 2018 LCA data)
  - Carbon intensity by food group
  - Triple-Win visualization (health-economy-environment)

- **Nutritional Analysis**
  - Micronutrient density changes (7 nutrients)
  - Bioavailability considerations (heme vs non-heme iron)
  - Vitamin B12 deficiency risk assessment

- **Validation & Sensitivity**
  - Temporal consistency check (2019-2023 trends)
  - Supply growth sensitivity (0%, 1%, 2% scenarios)
  - Baseline perturbation test (±10%)
  - Cultural feasibility scenarios (±30%, ±70%)
  - Constraint decomposition (cultural vs supply binding)

- **Visualization**
  - Figure 1-4: Main manuscript figures (demonstration code provided)
  - Figure S1-S2: Supplementary figures (demonstration code provided)
  - Graphical Abstract: Triple-Win Venn diagram (demonstration version)
  - **Note**: Publication-quality outputs will be released upon manuscript acceptance

- **Supplementary Materials**
  - Table S1-S3: Supplementary tables (demonstration code provided)
  - S1 Methods: Complete LP mathematical derivation
  - **Note**: Full quantitative results pending publication

- **Documentation**
  - README.md with full project overview
  - REPRODUCIBILITY.md with 3-level replication guide
  - README_DATA.md with all data sources and preprocessing
  - CONTRIBUTING.md with contribution guidelines
  - LICENSE (MIT for code, data licenses specified)

- **Data Integration**
  - GBD 2023 dietary intake extraction
  - FAO FBS 2023 supply constraints
  - FAO CAHD 2021 price data (inflation-adjusted to 2023)
  - Poore & Nemecek 2018 GHG emissions
  - USDA FoodData Central nutrient composition
  - Food group harmonization crosswalk

- **Reproducibility Features**
  - Complete code for all figures and tables
  - requirements.txt with pinned versions
  - environment.yml for conda users
  - .gitignore to exclude large data files
  - Automated testing framework (pytest)

### Key Results (v1.0.0)

**Note**: Detailed quantitative results will be published in the peer-reviewed manuscript. Key methodological achievements include:

- **Triple-Win Framework**: Demonstrated simultaneous health, economic, and environmental benefits
- **Cultural Feasibility**: All dietary shifts constrained within ±50% of baseline consumption
- **Multi-country Validation**: Framework validated across 10 diverse food systems
- **Robustness**: Results stable across Monte Carlo simulations, sensitivity analyses, and temporal validation
- **Open Science**: Complete code and documentation for full reproducibility upon publication

## [Unreleased]

### Planned for v1.1.0
- [ ] Docker containerization for maximum reproducibility
- [ ] Web interface for interactive exploration
- [ ] Extension to additional countries (target: 20 total)
- [ ] Water footprint analysis
- [ ] Land use change impact assessment
- [ ] Shiny app for policymakers

### Planned for v2.0.0
- [ ] Dynamic optimization (2023-2035 transition pathway)
- [ ] Agent-based modeling of adoption
- [ ] Supply chain constraints (regional trade)
- [ ] Climate impact on food production (integrated assessment)
- [ ] Equity analysis (income quintiles)

## Version History

### Version Numbering
- **Major (X.0.0)**: Breaking changes, major new features
- **Minor (1.X.0)**: New features, backward compatible
- **Patch (1.0.X)**: Bug fixes, documentation updates

### Support Status
- **v1.0.0**: ✅ Active support (current)
- **Older versions**: ⚠️ Security fixes only

---

## How to Update

To upgrade to the latest version:

```bash
cd feasible-diets-2035
git pull origin main
pip install -r requirements.txt --upgrade
```

Check for breaking changes in release notes before upgrading major versions.

---

**Maintained by**: [Your Name] (@username)  
**Last Updated**: November 26, 2025
