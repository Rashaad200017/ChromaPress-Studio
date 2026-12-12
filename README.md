# ChromaPress Studio

A standalone port of the ChromaPress DTF Studio Gemini Canvas preview. The original layout, styling, catalog, garment SVGs, and JavaScript quote builder were carried over, with no redesign. Gemini’s preview wrapper was removed.

## Open or deploy

Open `index.html` in a browser, or run `python3 -m http.server 8000` here and open http://localhost:8000. The site uses the original Tailwind, Font Awesome, and Google Fonts CDN dependencies. For GitHub Pages, use the repository root as the publishing source. No build is required.

## Prototype scope

The builder estimates quotes locally; artwork previews stay in the browser. The original order dialog was a simulation: it did not submit requests, store artwork, charge payments, or email an invoice. This port states that clearly in the confirmation instead of reporting an order as received. A real order intake service and review of business claims and prices are needed before a public launch.
