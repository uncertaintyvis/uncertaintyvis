# Certainty Charts Folder

This folder contains pre-generated, self-contained chart HTML files created by `pre-generated-certainty-charts.html`.

## Contents

Each chart file (`certainty-chart-01.html`, `certainty-chart-02.html`, etc.) is a fully self-contained HTML document that includes:
- Pre-rendered SVG visualization
- All necessary CSS styles
- D3.js library (via CDN)

## Certainty vs. Uncertainty Charts

**Certainty Charts** (this folder):
- All data has `uncertainty_type: null`
- No uncertainty encodings or visual indicators
- No interactive uncertainty features (no question marks, no tooltips)
- Clean, straightforward visualizations
- 25 total datasets

**Uncertainty Charts** (`charts/` folder):
- Data includes uncertainty encodings (inferential_derivation, surface_form_normalization, precision_boundaries)
- Interactive features for exploring uncertainty
- Question mark badges and hover tooltips
- 20 total datasets

## Usage

1. Open `pre-generated-certainty-charts.html` in a browser
2. Click "Generate All Charts" or "Load Existing Charts"
3. Save/view each generated chart file in this folder
4. Navigate between charts using the gallery interface

## File Naming Convention

- `certainty-chart-01.html` - Chart #1
- `certainty-chart-02.html` - Chart #2
- ... and so on up to `certainty-chart-25.html`

## Standalone Usage

Each chart file can also be opened directly in a browser and will function independently as a static visualization.
