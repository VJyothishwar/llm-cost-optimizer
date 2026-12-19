# Unit Economics (illustrative)

The app itself is a static page on free hosting, so running cost is near zero. The economics below are about the user's LLM bill, using the app's default example.

## Default example
100,000 requests/month, 800 input tokens, 300 output tokens.
- Cheapest overall (Llama 3.1 8B hosted): $6.40/month.
- Recommended Balanced model (Gemini Flash): $15.00/month.
- Costliest compared (Claude Sonnet): $690.00/month.
- Saving from costliest to recommended: $675.00/month, $8,100/year.

## Per-request view
At the default workload, Gemini Flash costs about $0.00015 per request ($0.15 per 1,000 requests). If a product charges even $1 per user per month and a user makes 100 requests, LLM cost is about $0.015 per user, leaving most of the price for other costs.

## Main cost levers
1. Model choice (largest lever in the table).
2. Output token cap.
3. Input context size.
4. Caching and routing simple requests to a smaller model.
