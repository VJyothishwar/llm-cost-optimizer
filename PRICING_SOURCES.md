# Pricing Sources

Prices used in `index.html`, USD per 1M tokens (input / output). These are estimates captured during the build and MUST be re-checked on each provider's official pricing page before final submission, because model versions and prices change.

| Model in app | Input | Output | Source to verify |
|---|---:|---:|---|
| GPT-4o mini | 0.15 | 0.60 | OpenAI API pricing page |
| GPT-4o | 2.50 | 10.00 | OpenAI API pricing page |
| Claude Haiku | 0.80 | 4.00 | Anthropic pricing page (confirm exact Haiku version) |
| Claude Sonnet | 3.00 | 15.00 | Anthropic pricing page (confirm exact Sonnet version) |
| Gemini Flash | 0.075 | 0.30 | Google Gemini API pricing page (confirm exact Flash version) |
| Llama 3.1 8B (hosted) | 0.05 | 0.08 | Hosted provider pricing (confirm provider) |

Note: hosted open-model prices vary by provider, so that row is the least stable. A production version would store a dated price table with a source URL per row.
