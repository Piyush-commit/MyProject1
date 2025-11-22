# MOVIESTORE

Simple static movie storefront built with HTML, CSS and JavaScript.

## Project Overview

This repository contains a small client-side web app for browsing and managing movie lists (cart, favorites, watchlists). It's implemented using static HTML pages and vanilla JavaScript—no build step required.

**Main files:**

- `index.html`: Home / entry page for the app.
- `movies.html`: Movie listing page.
- `cart.html`: Cart page.
- `favorites.html`: Favorites page.
- `watchlists.html`: Watchlists page.
- `app2.js`: Primary JavaScript file powering interactive features.
- `style.css`: Styling for the site.

## How to open / run

Because this is a static site you can open `index.html` directly in a browser by double-clicking it. For a more reliable local development experience (recommended) run a simple static server.

If you have Python installed, run this from the project folder in PowerShell:

```powershell
cd "c:\Users\Piyush Panday\OneDrive\Apps\MOVIESTORE"
python -m http.server 8000
```

Then open http://localhost:8000 in your browser.

Alternative: Use the VS Code Live Server extension and open `index.html` with Live Server.

## Development notes

- No external package manager or build step is required.
- JavaScript is plain/ES5-compatible; if you plan to add bundling or modules, consider adding `package.json` and a bundler.
- Keep resources in the project root for correct relative paths.

## Suggested next steps

- Add a small `README` badge or preview screenshot.
- Add tests or accessibility checks.
- Optionally add a `package.json` and a small `serve` script for convenience.

## License

Use as you like — add a LICENSE file if you want to specify terms.

## Contact

If you'd like, I can help: run the app locally, add a screenshot, or initialize a `package.json` and a simple `npm run start` script.
