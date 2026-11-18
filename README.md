# AI_AGENT

A lightweight, responsive landing page for **AI_AGENT**, featuring an animated particle field and a polished, modern visual style. The experience is built with plain HTML, CSS, and JavaScript—no frameworks, package installation, or build step required.

## Features

- **Live particle animation:** A canvas-based field of softly glowing particles drifts across the hero section, with subtle connections between nearby points.
- **Responsive layout:** The page adapts to mobile, tablet, and desktop screens.
- **Motion-aware:** The animation respects the visitor's reduced-motion preference and pauses when the page is not visible.
- **Accessible controls:** The particle animation can be paused or resumed with a clearly labeled button.
- **Self-contained:** No external libraries, fonts, or runtime services are required.

## Run locally

Open `index.html` in a modern browser. Alternatively, serve the repository with any static web server, for example:

```bash
python -m http.server 8000
```

Then visit [http://localhost:8000](http://localhost:8000).

## Project files

- `index.html` — complete landing page, including its styles, particle animation, and interaction logic.
- `README.md` — project overview and usage instructions.

## Customize

Edit the copy and theme variables in the `<style>` block in `index.html`. The particle count and animation behavior are configured in the page's script; the pause button and reduced-motion support are included by default.

## Browser support

Designed for current versions of browsers that support HTML5 Canvas, CSS custom properties, and modern JavaScript.

## License

No license has been specified for this project. Add a license file if you intend to grant reuse or distribution rights.
