# Devlog

## Problem
Teams pick an LLM by quality or habit, then discover the monthly bill later. The same workload can cost many times more on a premium model than on a smaller one.

## Decisions
- Static single page: fastest to deploy, free hosting, no keys or backend to secure.
- Show cost per 1,000 requests as well as monthly cost, because teams think in both units.
- Recommendation is quality-aware, not just cheapest: a Basic model should not be recommended for a Premium task.
- Budget check is explicit (within / above) so the result is a decision, not only a table.

## What I learned
- Output tokens usually dominate cost, so capping output length is a strong saving lever.
- Routing simple requests to a smaller model can save more than negotiating price.

## Day 5 - Final check and submission (2026-12-20)
- Re-verified the live site at https://vjyothishwar.github.io/llm-cost-optimizer/ : the calculator loads with its default workload (1,000 input tokens, 500 output tokens, 10,000 requests/day) and ranks GPT-4o mini, Gemini Flash, GPT-4o, Claude Sonnet and GPT-4 Turbo by monthly cost, with a cost chart, per-1,000-requests cost and a budget-aware recommendation.
- Confirmed the public repository https://github.com/VJyothishwar/llm-cost-optimizer contains the app (index.html), README, DEVLOG, BUILD_LOG, METRICS, GTM and pricing notes, so the work can be reviewed end to end without any setup or API keys.
- Final state: a working, deployed cost-comparison tool. Known limits, stated honestly: prices are a fixed snapshot in the page (not a live pricing feed), quality tiers are a simple Basic/Standard/Premium label, and there is no account, usage import or alerting yet. Next steps would be live pricing data, CSV usage import and per-feature routing rules.
- Submitting today, 2026-12-20, as the Day 5 final version.
