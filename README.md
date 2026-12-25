# CO₂ Emissions — Web-Based 3D and AR Visualisation

**Environmental data visualisation prototype**

## Overview

This project explores how climate-related indicators can be communicated through web-based 3D and augmented reality visualisation. The repository includes a CO₂ emissions example that represents values as colour-coded 3D bars across multiple years (2000, 2015, 2023 and 2030). It connects interactive visualisation with communication of climate action and sustainable development indicators.

## Technical approach

- HTML and JavaScript for the browser interface.
- Three.js and WebGL for 3D rendering.
- JSON for structured year-based input values.
- Separate experimental scripts and pages for 3D / AR views and camera interaction.

## Repository guide

| File | Purpose |
| --- | --- |
| `index.html` | Browser-based 3D bar-chart prototype |
| `co2_ar_data.json` | Data used by the CO₂ example |
| `3DAR.html` | Experimental AR interface |
| `3D.js`, `3D bars.js`, `animate.js`, `camera.js` | 3D and interaction experiments |
| `user_country.html` | Additional country interface experiment |

## Running the prototype

Clone the repository and serve the files using a local HTTP server so the JSON fetch can work. For example, with Python installed:

```bash
git clone https://github.com/Swathysuresh95/AR_WEB_CO2.git
cd AR_WEB_CO2
python -m http.server 8000
```

Open `http://localhost:8000/` in a WebGL-compatible browser. The example uses an externally hosted Three.js library, so internet access may be required. The experimental AR pages may also require device support and camera permissions.

## Scientific scope

This is a visualisation prototype, not a validated climate projection or official emissions inventory. The source, units and interpretation of the dataset should be checked before scientific use; 2030 values must not be interpreted as measured observations.

## Related research

[Scientific research portfolio](https://swathy-suresh-portfolio.cabledmulberry32.chatgpt.site/) · [LinkedIn](https://www.linkedin.com/in/swathy-suresh-8179b0165/)
