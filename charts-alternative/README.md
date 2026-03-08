# Evaluation Charts Folder

This folder contains pre-generated, self-contained chart HTML files created by `pre-generated-evaluation-charts.html`.

## Contents

Each chart file (`evaluation-chart-01.html`, `evaluation-chart-02.html`, etc.) is a fully self-contained HTML document that includes:
- Pre-rendered SVG visualization
- All necessary CSS styles
- D3.js library (via CDN)
- Interactive uncertainty features

## Evaluation vs. Main Uncertainty Charts

**Evaluation Charts** (this folder):
- 25 total datasets
- Use **alternative uncertainty type assignments** for research/evaluation purposes
- Same source texts as main charts, but with different categorizations
- Examples:
  - Data classified as `precision_boundaries` instead of `inferential_derivation`
  - Different applications of `surface_form_normalization`
  - Inclusion of `non_inferrable_gaps` for missing data
- Purpose: Compare different approaches to uncertainty classification

**Main Uncertainty Charts** (`charts/` folder):
- 20 total datasets
- Original uncertainty type assignments
- Standard classifications using inferential_derivation, surface_form_normalization, and precision_boundaries

**Certainty Charts** (`certainty-charts/` folder):
- 25 total datasets
- All data has `uncertainty_type: null`
- No uncertainty encodings or visual indicators

## Usage

1. Open `pre-generated-evaluation-charts.html` in a browser
2. Click "Generate All Charts" or "Load Existing Charts"
3. Save/view each generated chart file in this folder
4. Navigate between charts using the gallery interface

## File Naming Convention

- `evaluation-chart-01.html` - Chart #1
- `evaluation-chart-02.html` - Chart #2
- ... and so on up to `evaluation-chart-25.html`

## Standalone Usage

Each chart file can also be opened directly in a browser and will function independently with full interactive uncertainty features.
