# Tests

Manual checks against the formula `requests x (input tokens x input price + output tokens x output price) / 1,000,000`.

## Case 1 - default
100,000 requests, 800 input tokens, 300 output tokens.
Expected monthly costs: Llama 3.1 8B (hosted) $6.40, Gemini Flash $15.00, GPT-4o mini $30.00, Claude Haiku $184.00, GPT-4o $500.00, Claude Sonnet $690.00.
With Balanced quality and $100 budget, recommendation should be Gemini Flash (cheapest tier >= 2 within budget), $180.00/year.

## Case 2 - small chatbot
10,000 requests, 500 input tokens, 200 output tokens.
Expected: Llama 3.1 8B (hosted) $0.41, Gemini Flash $0.97 (rounded), GPT-4o mini $1.95, Claude Haiku $12.00, GPT-4o $32.50, Claude Sonnet $45.00.

## Case 3 - large summarization
1,000,000 requests, 4,000 input tokens, 400 output tokens.
Expected: Llama 3.1 8B (hosted) $232.00, Gemini Flash $420.00, GPT-4o mini $840.00, Claude Haiku $4,800.00, GPT-4o $14,000.00, Claude Sonnet $18,000.00.

## UI checks
- Changing use case updates input/output token fields (chatbot 500/200, support 1000/350, summary 4000/400, code 2000/800).
- Results are sorted cheapest first and the cheapest row is marked.
- Recommendation respects minimum quality and reports within/above budget.
- Copy cost report copies the recommended model with monthly and yearly cost.
- Page works on a mobile-width screen with no horizontal scrolling of the main card.
