# Petchefy

Onboarding funnel + offer page for Petchefy (fresh, human-grade dog food). Static site, no build step.

## View it
- Just open `index.html` in a browser, **or**
- Serve the folder: `python3 -m http.server 8000` then open http://localhost:8000

## Pages
- `index.html` — landing
- `me.html` — "how many dogs / name them" step
- `offer.html` — personalized plan/offer page (reads `?name1=` for the dog's name, e.g. `offer.html?name1=Rex`)

Images live in `assets/` (real product photos in `assets/real/`, generated lifestyle/hero in `assets/gen/`).
