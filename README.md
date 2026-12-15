# Sigma trading plugins

Two small [Sigma](https://www.sigmacomputing.com) plugins, built on `@sigmacomputing/plugin` 1.2.0 (vendored UMD build, no bundler).

| Plugin | Path | What it does |
|---|---|---|
| Heat-grid | `/heatgrid/` | Row × column heat map with a metric switcher. Clicking a cell writes both keys to two workbook controls and can fire an action trigger. |
| Dial | `/dial/` | Draggable what-if curve. Drag the handle (or use the arrow keys) to set a numeric control; shows the zero line and the sweet spot. |

Open either page with `?demo=1` to see it with sample data outside Sigma.
