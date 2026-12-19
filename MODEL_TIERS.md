# Model Tiers

Simple quality tiers used by the recommendation logic. They are guidance labels, not benchmark results.

## Tier 1 - Basic
Simple classification, short replies, tagging, routing.
- Llama 3.1 8B (hosted)

## Tier 2 - Balanced
Most product features: chatbots, support answers, summaries, extraction.
- Gemini Flash
- GPT-4o mini
- Claude Haiku

## Tier 3 - Premium
Hard reasoning, complex code, long multi-step tasks where quality matters most.
- GPT-4o
- Claude Sonnet

## Rule
The recommendation only considers models with tier >= the user's selected minimum quality, then chooses the cheapest one that fits the budget.
