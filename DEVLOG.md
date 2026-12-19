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
