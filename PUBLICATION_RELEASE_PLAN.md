# Publication Release Checklist

## Pre-Publication (Current Status)

### Repository Content
- [x] Code framework uploaded (visualization, analysis, optimization)
- [x] Documentation complete (README, REPRODUCIBILITY, CONTRIBUTING)
- [x] Data sources documented (README_DATA.md)
- [x] .gitignore configured to exclude results
- [x] Demonstration scripts functional (sample outputs only)
- [x] README clearly states "results pending publication"

### Protected Content (Excluded Until Publication)
- [ ] Main figures (Figure 1-4)
- [ ] Supplementary figures (S1-S2)
- [ ] Graphical abstract (final version)
- [ ] Supplementary tables (S1-S3 with real data)
- [ ] Quantitative results tables
- [ ] Country-specific optimization outputs

## Post-Acceptance Actions

### When Manuscript Accepted (Before Online Publication)

1. **Update Repository with Full Results**
   ```bash
   # Copy final figures
   cp -r figures/*.png github-upload/results/figures/
   cp -r figures/tiff/*.tiff github-upload/results/figures/
   
   # Copy final tables
   cp results/supplementary_table_*.csv github-upload/results/tables/
   cp results/*_summary.csv github-upload/results/tables/
   
   # Commit changes
   git add results/
   git commit -m "Add publication results (accepted manuscript)"
   git push
   ```

2. **Update README.md**
   - Remove "pending publication" notes
   - Add full results table with quantitative findings
   - Update citation with DOI
   - Add journal name and publication date

3. **Update CHANGELOG.md**
   - Add v1.1.0 release with publication details
   - Include all key quantitative results
   - Reference DOI

4. **Create GitHub Release**
   - Tag: `v1.1.0-publication`
   - Title: "Publication Release: [Journal Name]"
   - Description: Include abstract, key results, DOI
   - Attach: Graphical abstract PNG

### After Online Publication

5. **Obtain Zenodo DOI**
   - Link GitHub repo to Zenodo
   - Create release to trigger DOI minting
   - Add DOI badge to README

6. **Update All Documentation**
   - README.md: Add Zenodo DOI badge
   - Cover_Letter.md: Update with GitHub + Zenodo URLs
   - Manuscript_Draft.md: Add Data Availability statement with URLs

7. **Notify Collaborators**
   - Send GitHub URL to co-authors
   - Share on academic social media (Twitter, LinkedIn)
   - Consider blog post or press release

8. **Community Engagement**
   - Respond to GitHub Issues
   - Monitor forks and stars
   - Consider creating Discussions section

## Optional Enhancements (Post-Publication)

### v1.2.0 - Enhanced Reproducibility
- [ ] Add Docker container for exact environment replication
- [ ] Create Binder notebook for interactive exploration
- [ ] Add unit tests for core functions
- [ ] Generate HTML documentation with Sphinx

### v2.0.0 - Extended Analysis
- [ ] Expand to 20+ countries
- [ ] Add water footprint analysis
- [ ] Add land use change assessment
- [ ] Create web dashboard (Shiny/Dash)

## Timeline

| Milestone | Expected Date | Actions |
|-----------|---------------|---------|
| Submission | December 2025 | Repository online (code only) |
| Reviews | February 2026 | Address reviewer comments |
| Acceptance | April 2026 | Add all results (Step 1-4) |
| Publication | May 2026 | Zenodo DOI (Step 5-7) |
| v1.2.0 | June 2026 | Docker + tests |
| v2.0.0 | 2027 | Extended analysis |

## Notes

- **First Publication Rights**: Journals require that main results are not publicly available before peer review
- **Code vs Results**: Code frameworks can be shared pre-publication; quantitative outputs cannot
- **Preprint Servers**: Check journal policy on arXiv/bioRxiv (some allow, some don't)
- **Data Sharing**: Raw data sources (GBD, FAO) cannot be redistributed—provide download scripts instead
- **Reproducibility**: Full reproducibility requires both code AND results; release together post-publication

## Contact

Questions about repository content or publication timeline:
- Email: [email@institution.edu]
- GitHub Issues: https://github.com/username/feasible-diets-2035/issues
