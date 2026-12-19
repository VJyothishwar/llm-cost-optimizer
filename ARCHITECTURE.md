# Architecture

## Shape
One static page (`index.html`) with embedded CSS and JavaScript, hosted on GitHub Pages. No backend, database, login, or API key, so the calculator works offline after load and costs nothing to host.

## Parts
1. Input card: use-case preset, requests/month, input tokens, output tokens, minimum quality (1 Basic, 2 Balanced, 3 Premium), monthly budget.
2. Model data: a `MODELS` array with name, input price, output price (USD per 1M tokens), and quality tier.
3. Calculation: cost per model, sorted cheapest first; monthly cost, cost per 1,000 requests, comparison bars, and saving versus the costliest model.
4. Recommendation: filter models with tier >= selected quality, pick the cheapest within budget if one exists, otherwise the cheapest suitable model; show monthly/yearly cost and budget status.
5. Report: copy a plain-text summary to the clipboard.

## Data flow
User input -> preset fills token averages -> calculate() -> results table + bars -> recommendation -> optional copied report. Nothing leaves the browser.

## Limits / next steps
- Prices are hard-coded estimates; a production version should fetch dated provider pricing.
- Quality tiers are simple labels, not benchmark scores.
- No saved scenarios or accounts yet.
