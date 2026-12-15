# Abhijeet Salimath — Editorial Portfolio

Static, responsive portfolio designed for GitHub Pages. The sustainability case study uses a synthetic-only dataset.

## Local preview
From this folder run:
```bash
python3 -m http.server 8000
```
Open http://localhost:8000

## Publish to the existing GitHub Pages site
This bundle is prepared as the site root. Review the files, then copy the contents of this folder into the root of the existing `Abbsal.github.io` repository (or whichever repository currently publishes `https://abbsal.github.io/`).

```bash
git clone https://github.com/Abbsal/Abbsal.github.io.git
cd Abbsal.github.io
# Back up the existing site before replacing files.
# Copy the contents of this portfolio folder into this repository root.
git add .
git commit -m "Build editorial analytics portfolio and synthetic sustainability case study"
git push origin main
```
If your repository uses a different name or publishing branch, use that actual repository/branch. In GitHub: Settings → Pages → Build and deployment → Deploy from a branch → select the publishing branch and `/ (root)`.

## Included
- `index.html`: editorial portfolio homepage
- `sustainability.html`: interactive synthetic CO2e case study
- `styles.css`, `script.js`, `sustainability.css`, `sustainability.js`
- `data/synthetic_co2e_hawb_dataset.csv`: 10,000 synthetic HAWB-grain rows
- `assets/Abhijeet_Salimath_Resume.docx`: CV copy for public download
- `DATA_DICTIONARY.md`, `validation_report.json`

## Accuracy and privacy notes
- Resume details are based on the supplied CV. Technical skills are represented as stated there; no unsupported Azure, dbt, Airflow, Spark, Snowflake or Databricks proficiency is claimed.
- Professional project summaries are generalized; no WD data, screenshots, internal identifiers or confidential implementation details are included.
- All CO2e case-study data is synthetic. The formula assumes the intensity field is g CO2e / tonne-km; verify any real source definition independently.
- The CV includes personal contact information and is linked for public download. Remove that file/link if you do not want those details publicly accessible.
