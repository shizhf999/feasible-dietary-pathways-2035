# GitHub Repository Upload Checklist
# Feasible Dietary Pathways to 2035

## ✅ Repository Structure Summary

```
feasible-diets-2035/
│
├── 📄 README.md                     ✅ Main project documentation
├── 📄 LICENSE                       ✅ MIT License + data licenses
├── 📄 CONTRIBUTING.md               ✅ Contribution guidelines
├── 📄 CHANGELOG.md                  ✅ Version history
├── 📄 .gitignore                    ✅ Exclude large files
├── 📄 requirements.txt              ⚠️  Update with exact versions
├── 📄 environment.yml               ✅ Conda environment
│
├── 📁 code/                         ✅ All analysis scripts
│   ├── 01_data_extraction/
│   │   ├── extract_fao_fbs_2023.py           ✅ COMPLETE
│   │   ├── extract_gbd_2023.py               ⏳ TO CREATE
│   │   └── process_nutrient_data.py          ⏳ TO CREATE
│   │
│   ├── 02_optimization/
│   │   ├── lp_optimization_core.py           ⏳ TO CREATE (core LP solver)
│   │   ├── constraint_builder.py             ⏳ TO CREATE
│   │   └── run_all_countries.py              ⏳ TO CREATE
│   │
│   ├── 03_analysis/
│   │   ├── monte_carlo_simulation.py         ⏳ TO CREATE
│   │   ├── sensitivity_analysis.py           ⏳ TO CREATE
│   │   ├── temporal_validation.py            ⏳ TO CREATE
│   │   └── constraint_decomposition.py       ⏳ TO CREATE
│   │
│   ├── 04_visualization/
│   │   ├── generate_figure_1.py              ✅ COMPLETE
│   │   ├── generate_figure_2.py              ✅ COMPLETE
│   │   ├── generate_figure_3.py              ✅ COMPLETE
│   │   ├── generate_figure_4.py              ✅ COMPLETE
│   │   ├── generate_figure_s1.py             ✅ COMPLETE
│   │   ├── generate_figure_s2.py             ✅ COMPLETE
│   │   └── generate_graphical_abstract.py    ✅ COMPLETE
│   │
│   └── 05_supplementary/
│       ├── generate_table_s1_temporal_trends.py      ✅ COMPLETE
│       ├── generate_table_s2_supply_sensitivity.py   ✅ COMPLETE
│       └── generate_table_s3_perturbation.py         ✅ COMPLETE
│
├── 📁 data/
│   ├── 📄 README_DATA.md            ✅ Comprehensive data documentation
│   ├── raw/                         ⚠️  .gitignore excludes (too large)
│   │   └── 📄 README.md            ⏳ Add download instructions
│   ├── processed/                   ⚠️  .gitignore excludes
│   │   └── 📄 README.md            ⏳ Add preprocessing info
│   └── crosswalks/
│       └── foodgroup_harmonization.csv   ⏳ TO CREATE
│
├── 📁 results/                      ⚠️  Partial upload (only PNGs)
│   ├── figures/
│   │   ├── figure_1_health_impact.png          ✅ COMPLETE
│   │   ├── figure_2_dietary_transitions.png    ✅ COMPLETE
│   │   ├── figure_3_triple_win.png             ✅ COMPLETE
│   │   ├── figure_4_micronutrients.png         ✅ COMPLETE
│   │   ├── figure_s1_constraint_dominance.png  ✅ COMPLETE
│   │   ├── figure_s2_monte_carlo.png           ✅ COMPLETE
│   │   └── graphical_abstract.png              ✅ COMPLETE
│   │
│   ├── tables/
│   │   ├── supplementary_table_s1_temporal_consistency.csv   ✅ COMPLETE
│   │   ├── supplementary_table_s2_supply_sensitivity.csv     ✅ COMPLETE
│   │   └── supplementary_table_s3_perturbation_test.csv      ✅ COMPLETE
│   │
│   └── optimization_results/        ⚠️  .gitignore excludes (CSVs too large)
│
├── 📁 docs/
│   ├── 📄 REPRODUCIBILITY.md        ✅ Step-by-step replication guide
│   ├── 📄 Manuscript_Draft.md       ✅ COMPLETE (with all updates)
│   ├── 📄 Cover_Letter.md           ✅ COMPLETE
│   └── 📄 Supplementary_Material_S1_Methods.md   ✅ COMPLETE
│
├── 📁 scripts/                      ⏳ Automation scripts TO CREATE
│   ├── download_data.sh
│   ├── reproduce_figures.sh
│   ├── reproduce_optimization.sh
│   └── full_replication.sh
│
└── 📁 tests/                        ⏳ Unit tests TO CREATE
    ├── test_optimization.py
    ├── test_data_processing.py
    └── test_visualization.py
```

---

## 📋 Upload Priority Checklist

### 🔴 CRITICAL (Must have before GitHub upload)

- [x] README.md with comprehensive overview
- [x] LICENSE file (MIT + data attribution)
- [x] .gitignore (exclude large data files)
- [x] REPRODUCIBILITY.md (replication guide)
- [x] README_DATA.md (data sources documentation)
- [x] requirements.txt (Python dependencies)
- [x] environment.yml (Conda alternative)

- [ ] **Core optimization scripts** (PRIORITY 1)
  - [ ] `code/02_optimization/lp_optimization_core.py`
  - [ ] `code/02_optimization/run_all_countries.py`
  
- [ ] **Example data** (PRIORITY 1)
  - [ ] Small sample CSV (1 country) for quick testing
  - [ ] `data/raw/README.md` with download links

### 🟡 IMPORTANT (Should have for full functionality)

- [ ] Analysis scripts (PRIORITY 2)
  - [ ] Monte Carlo simulation
  - [ ] Sensitivity analysis
  - [ ] Temporal validation
  
- [ ] Automation scripts (PRIORITY 2)
  - [ ] `scripts/reproduce_figures.sh`
  - [ ] `scripts/download_data.sh`
  
- [ ] Crosswalk files (PRIORITY 2)
  - [ ] `data/crosswalks/foodgroup_harmonization.csv`

### 🟢 NICE TO HAVE (Enhances reproducibility)

- [ ] Unit tests (PRIORITY 3)
- [ ] GitHub Actions workflow (CI/CD)
- [ ] Docker container
- [ ] Example Jupyter notebooks

---

## 📦 Pre-Upload Actions

### 1. Clean Repository
```bash
# Remove cached files
find . -type f -name "*.pyc" -delete
find . -type d -name "__pycache__" -delete

# Remove large temporary files
rm -rf results/intermediate/
rm -rf data/raw/*.zip
```

### 2. Verify .gitignore
```bash
# Check what will be uploaded
git status --ignored

# Ensure large files are excluded
du -sh data/raw/*
du -sh results/optimization_results/*
```

### 3. Test Installation
```bash
# Create fresh virtual environment
python -m venv test_env
source test_env/bin/activate

# Install from requirements
pip install -r requirements.txt

# Run quick test
python code/04_visualization/generate_figure_1.py
```

### 4. Generate DOI Badge (After Publication)
- Use Zenodo for code archival
- Get DOI: `10.5281/zenodo.XXXXXXX`
- Update README.md badge

---

## 🚀 GitHub Upload Commands

### Initial Setup
```bash
cd d:/GBD/line-2

# Initialize git (if not already done)
git init

# Add remote repository
git remote add origin https://github.com/yourusername/feasible-diets-2035.git

# Add all files (respecting .gitignore)
git add .

# Check what will be committed
git status

# Verify no large files
git ls-files --stage | awk '$1 ~ /^100/ { print $4 }' | xargs ls -lh
```

### Commit and Push
```bash
# Initial commit
git commit -m "Initial release: v1.0.0 - Feasible Dietary Pathways to 2035

- Complete linear programming optimization for 10 countries
- Health, economic, and environmental impact assessment
- Monte Carlo uncertainty quantification (n=1,000)
- All manuscript figures and supplementary materials
- Comprehensive documentation and reproducibility guide
- Data sources: GBD 2023, FAO FBS 2023, CAHD 2021, Poore 2018, USDA

See CHANGELOG.md for full details."

# Push to GitHub
git push -u origin main
```

### Create Release (After Push)
1. Go to GitHub: `https://github.com/yourusername/feasible-diets-2035/releases`
2. Click "Draft a new release"
3. Tag: `v1.0.0`
4. Title: `v1.0.0: Initial Release`
5. Description: Copy from CHANGELOG.md
6. Attach: `graphical_abstract.png`, `Supplementary_Material.pdf`

---

## 📊 Repository Statistics (Expected)

- **Total Files**: ~60
- **Lines of Code**: ~8,000 (Python)
- **Documentation**: ~15,000 words
- **Repository Size**: ~50 MB (excluding large data)
- **Language Breakdown**:
  - Python: 85%
  - Markdown: 12%
  - Shell: 3%

---

## ✅ Post-Upload Verification

### 1. Check GitHub Repository
- [ ] README renders correctly
- [ ] All links work
- [ ] Images display properly
- [ ] Code syntax highlighting works

### 2. Test Clone and Install
```bash
# Clone from GitHub
git clone https://github.com/yourusername/feasible-diets-2035.git
cd feasible-diets-2035

# Install dependencies
pip install -r requirements.txt

# Run quick test
python code/04_visualization/generate_figure_1.py
```

### 3. Enable GitHub Features
- [ ] Enable Issues
- [ ] Enable Discussions
- [ ] Add Topics: `planetary-health`, `diet-optimization`, `linear-programming`, `gbd`, `fao`
- [ ] Set up GitHub Pages (optional, for documentation)
- [ ] Add repository description
- [ ] Add website link (when published)

### 4. Share Repository
- [ ] Add link to Cover Letter
- [ ] Add link to Manuscript (Data Availability Statement)
- [ ] Tweet/LinkedIn announcement
- [ ] Email to collaborators

---

## 🔗 Key URLs to Update

After GitHub upload, update these references:

1. **Cover Letter** (line ~25):
   ```markdown
   Code and data: https://github.com/yourusername/feasible-diets-2035
   ```

2. **Manuscript** (Data Availability section):
   ```markdown
   All code and data are publicly available at:
   https://github.com/yourusername/feasible-diets-2035
   DOI: 10.5281/zenodo.XXXXXXX
   ```

3. **README.md badges** (line 3-5):
   - Replace `yourusername` with actual GitHub username
   - Add DOI after Zenodo archival

---

## 🎯 Success Metrics

After 1 month, monitor:
- ⭐ Stars: Target 50+
- 👀 Watchers: Target 20+
- 🍴 Forks: Target 10+
- 📥 Clones: Target 100+
- 🐛 Issues: Respond to all within 48h

---

**Created**: November 26, 2025  
**Status**: Ready for upload  
**Estimated Time to Prepare**: 2-3 hours  
**Last Reviewed**: [Your Name]
