# The Fairest Slice

Cut a cake so that nobody envies anybody. For two it takes a minute. For any number, it took mathematicians until 2016.

**Live site:** https://vadym-rogynskyi.github.io/fair-slices/

![Screenshot of The Fairest Slice](cover.jpg)

## What it does

- Drag-to-cut cake against a partner with different tastes
- Moving knife for three where you shout stop
- Envy-free method run step by step with a table of who envies whom
- Set everyone's tastes yourself
- History from Abraham to 2016

## How it is built

Plain HTML, CSS and JavaScript with no framework, no build step and no tracking. Fonts are open source and hosted in this repository. To run it locally, serve the folder (for example `python3 -m http.server`) and open `index.html`.

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and text |
| `style.css` | Layout, type and color |
| `app.js` | All the behaviour specific to this site |
| `kit.js` | Small helper functions |

Built by Vadym Rogynskyi with Claude.
