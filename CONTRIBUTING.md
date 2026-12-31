# Contributing

المطور مرتضى / Developer Mortada welcomes issues and pull requests.

- Keep everything bilingual (Arabic RTL / English LTR) and in the single
  `index.html` with no external libraries/CDN.
- Every simplified/empirical model must stay labelled educational in both
  languages; never present results as landfill design/permitting, certified
  LCA or construction documents.
- Composition must never be silently normalised; synthetic data must stay
  labelled SYNTHETIC wherever shown or exported.
- Validate inputs, never leak NaN/Infinity, KPIs show — on invalid input.
- Test formula changes headlessly and record them in `TEST_LOG.md`.
