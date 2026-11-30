# text warp/wrap

A single-page tool that fits text into a vector shape and exports it as vector outlines (SVG or PDF).

Open `index.html` in a browser. No build step, no install. It loads [opentype.js](https://github.com/opentypejs/opentype.js) from a CDN to read font outlines, so it needs an internet connection the first time.

## What it does

- **Two modes**:
  - *Deforma* (warp): each line of text becomes one row that is stretched and bent to fill the shape, like an envelope distort. *Aderenza al contorno* sets how much the letters follow all four sides of the outline instead of staying vertical.
  - *Impagina* (flow): the text wraps inside the shape. Line width follows the outline at each line, and *Auto* finds the largest font size that fits. Alignment: justified, centred, left, right.
- **Shape**: edit the outline directly on the stage. Drag points and their tangent handles, click the edge to add a point, double-click a point to switch between smooth and corner, Alt + drag to pull handles out of a point, right-click to delete. Magenta dotted guides snap to the artboard edges, centre lines and other points (Ctrl / ⌘ turns them off).
- **Custom shapes**: *Importa SVG…* (or drop an SVG on the stage), or paste SVG code or path data. The largest closed outline is used and scaled to fit. *Reimposta forma* restores the starting shape.
- **Fonts**: four built-in fonts, or load your own .ttf, .otf or .woff (button or drop on the stage).
- **Export**: *Scarica SVG*, *Scarica PDF*, or *Copia codice SVG*. Text is exported as outlines, so the files need no fonts; each line is its own group. Options: outline on/off and its colour, text colour, transparent or filled background.
- Settings and shape are kept in `localStorage`.

The interface follows the tramontana lab UI note (same tokens and components as videologo).
