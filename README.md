# Measurement Effort Score

Web tool for the Measurement Effort Score (MES), a deliberately simple measure of how much measurement a household food waste quantification study is built on. The page shows the reference distribution of published studies and places a study you enter in it, with its effort E, score S and percentile.

Live page: https://malefors.github.io/measurement-effort-score/

## Files

- `index.html`: the page.
- `data.js`: the reference dataset (version and freeze date are shown in the page footer). Generated from the dataset in the main project with `python3 score.py --docs`; do not edit by hand.
- `plotly-2.35.2.min.js`: Plotly, bundled locally (MIT licence).

The page is fully static. To try it locally, run `python3 -m http.server` in this folder.
