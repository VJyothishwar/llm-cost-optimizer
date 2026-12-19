# LLM Cost Optimizer

Estimate, compare and reduce the monthly cost of LLM APIs for a product.

Live: https://vjyothishwar.github.io/llm-cost-optimizer/
Repo: https://github.com/VJyothishwar/llm-cost-optimizer

## What it does
- Choose a use case: chatbot, customer support, summarization, or code assistant.
- Enter requests per month, average input tokens, average output tokens, minimum quality, and monthly budget (USD).
- See monthly cost and cost per 1,000 requests for six models, cheapest first.
- Get a smart recommendation: the lowest-cost model that meets the selected quality level, with monthly/yearly cost and a budget check.
- Copy a short cost report.
- Read practical savings tips (caching, routing, prompt trimming, batching, output caps).

## How cost is calculated
`monthly cost = requests x (input tokens x input price + output tokens x output price) / 1,000,000`
Prices are USD per 1M tokens and are listed in `PRICING_SOURCES.md`. Verify prices before relying on an estimate; providers change pricing.

## Run locally
Open `index.html` in a browser. No build step, no backend, no API key needed.

## Tech
Single-page HTML, CSS and vanilla JavaScript. Deployed with GitHub Pages.
