# Prompts

Example prompts a user can use to estimate token sizes for each use case, and to test whether a cheaper model is good enough.

## Chatbot
"Answer this customer question in two short sentences: How do I reset my password?"
Estimate: about 500 input tokens with system prompt and history, 200 output tokens.

## Customer support
"Given this order history and policy text, write a polite reply explaining the refund timeline."
Estimate: about 1,000 input tokens, 350 output tokens.

## Summarization
"Summarize this long article into five bullet points with the key numbers."
Estimate: about 4,000 input tokens, 400 output tokens.

## Code assistant
"Explain this function, find the bug, and give the corrected code."
Estimate: about 2,000 input tokens, 800 output tokens.

## Quality test prompt
Run the same 20 real examples on the recommended model and on the premium model. If the cheaper model's answers are acceptable on at least 18 of 20, keep the cheaper model and route only failures upward.
