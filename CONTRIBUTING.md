# Contributing to Feasible Dietary Pathways to 2035

Thank you for your interest in contributing! This project aims to provide reproducible, high-quality research code for planetary health optimization.

## Ways to Contribute

### 1. Report Bugs
If you find a bug, please [open an issue](https://github.com/yourusername/feasible-diets-2035/issues/new) with:
- **Description**: What went wrong?
- **Steps to reproduce**: Minimal code example
- **Expected behavior**: What should have happened?
- **Environment**: OS, Python version, installed packages (`pip list`)
- **Error message**: Full traceback if applicable

### 2. Suggest Enhancements
Have ideas for improvements? Open an issue with:
- **Feature description**: What should be added/changed?
- **Use case**: Why is this useful?
- **Proposed solution**: How would you implement it?

### 3. Submit Pull Requests

#### Before You Start
1. Fork the repository
2. Create a new branch: `git checkout -b feature/your-feature-name`
3. Check existing issues to avoid duplicate work

#### Code Standards
- **Style**: Follow PEP 8 (use `flake8` or `black` formatter)
- **Documentation**: Add docstrings to all functions
  ```python
  def optimize_country(country, feasibility_window=0.5):
      """
      Optimize diet for a single country.
      
      Parameters
      ----------
      country : str
          ISO3 country code (e.g., 'USA', 'CHN')
      feasibility_window : float, optional
          Cultural feasibility constraint (default: 0.5 for ±50%)
      
      Returns
      -------
      dict
          Optimization results with keys 'dalys_averted', 'cost_change', etc.
      
      Examples
      --------
      >>> results = optimize_country('USA', feasibility_window=0.5)
      >>> print(results['dalys_averted'])
      10.26
      """
  ```
- **Testing**: Add unit tests for new functions
  ```python
  # tests/test_optimization.py
  def test_optimize_country_usa():
      results = optimize_country('USA')
      assert results['dalys_averted'] > 0
      assert -1.0 <= results['cost_change_pct'] <= 0.0
  ```
- **Type hints**: Use type annotations
  ```python
  def calculate_ghg(intake: pd.DataFrame, emissions: dict) -> float:
      ...
  ```

#### Commit Messages
Use clear, descriptive messages:
- ✅ `Fix: Correct DALY calculation for Ethiopia`
- ✅ `Feature: Add sensitivity analysis for ±70% window`
- ✅ `Docs: Update README with Docker instructions`
- ❌ `fix bug`
- ❌ `changes`

#### Pull Request Process
1. **Update tests**: Ensure `pytest tests/` passes
2. **Update docs**: Add changes to `CHANGELOG.md`
3. **Run linter**: `flake8 code/` should have no errors
4. **Create PR**: Use the template below

**PR Template**:
```markdown
## Description
Brief summary of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Documentation update
- [ ] Performance improvement

## Testing
- [ ] All existing tests pass
- [ ] New tests added for new functionality
- [ ] Manual testing completed

## Checklist
- [ ] Code follows PEP 8
- [ ] Docstrings added/updated
- [ ] CHANGELOG.md updated
- [ ] README.md updated (if needed)
```

### 4. Improve Documentation
- Fix typos or unclear explanations
- Add examples to `docs/REPRODUCIBILITY.md`
- Translate documentation (non-English versions welcome!)

### 5. Share Extensions
Built something cool on top of this? We'd love to hear about it:
- New countries analyzed
- Alternative optimization methods (e.g., genetic algorithms)
- Integration with other datasets (e.g., water footprint)

Open an issue to discuss or add to our [Community Extensions](https://github.com/yourusername/feasible-diets-2035/wiki/Extensions) wiki.

## Development Setup

### 1. Clone and Install
```bash
git clone https://github.com/yourusername/feasible-diets-2035.git
cd feasible-diets-2035
pip install -r requirements.txt
pip install -r requirements-dev.txt  # Additional dev dependencies
```

### 2. Run Tests
```bash
pytest tests/ -v
```

### 3. Check Code Style
```bash
flake8 code/ --max-line-length=100
black code/ --check
```

### 4. Build Documentation (Optional)
```bash
cd docs
sphinx-build -b html . _build
```

## Code Review Process

All contributions will be reviewed by maintainers. We aim to:
- Respond to issues within 48 hours
- Review PRs within 1 week
- Provide constructive feedback

Be patient and respectful!

## Community Guidelines

We follow the [Contributor Covenant Code of Conduct](https://www.contributor-covenant.org/version/2/1/code_of_conduct/):

### Our Standards
- **Be respectful**: Treat everyone with dignity
- **Be constructive**: Focus on improving the project
- **Be collaborative**: Value diverse perspectives
- **Be patient**: Remember contributors are volunteers

### Unacceptable Behavior
- Harassment, discrimination, or personal attacks
- Trolling, insulting comments, or spam
- Publishing others' private information

Report violations to [conduct@institution.edu].

## Attribution

Contributors will be acknowledged in:
- `CONTRIBUTORS.md` file
- Manuscript acknowledgments (for substantial contributions)
- GitHub contributor graph

## Questions?

- **Technical questions**: [Open a discussion](https://github.com/yourusername/feasible-diets-2035/discussions)
- **Private inquiries**: Email [maintainer@institution.edu]

---

Thank you for contributing to open, reproducible planetary health research! 🌍🥗💚
