<p align="center">
  <img src="assets/logo.png" alt="" width="56" height="56">
</p>

<h3 align="center">WETO 2026 charts</h3>

<p align="center">The figures of WETO 2026, redrawn as one interactive page.</p>

<p align="center">
  <a href="https://electrifysimon.github.io/weto-charts/"><img alt="live" src="https://img.shields.io/badge/live-open-FFB020?style=flat-square&labelColor=3A434E"></a>
  <img alt="licence" src="https://img.shields.io/badge/licence-MIT-2A323C?style=flat-square&labelColor=3A434E">
</p>

<p align="center">
  <img src="assets/screenshot.png" alt="WETO 2026 charts" width="900">
</p>

Charts of World Energy Transition Outlook 2026, 1.5C Pathway edition of October 2026, kept in report order and chapter by chapter so the page reads against the document. Figures are rebuilt in ECharts on the design tokens of the DashDist shell, and the data sits in `charts.json` with its series in `data.js` and the two supplementary files beside it.

| Field | Value |
|---|---|
| What it is | Chart gallery rebuilding the figures of WETO 2026 in report order |
| Source | World Energy Transition Outlook 2026, 1.5C Pathway, October 2026 |
| Contents | `charts.json`, `data.js`, `data2.js`, `data3.js` |
| Live page | https://electrifysimon.github.io/weto-charts/ |
| Build | None; open `index.html` |
| Status | Experiment, no support and no roadmap |

```bash
open index.html
```

## Constraints

Figures belong to the October 2026 edition and are not updated when the report revises a series. Order follows the document, so a reader looking for a topic works from the report index, and the page is an experiment with no support commitment.

## Licence

The code in this repository is MIT licensed; see LICENSE. Third-party data republished here remains subject to the terms of its original publisher, and those terms, not the MIT licence, govern its reuse.
