# Model communication uses native adapters, no default, and self-reported confidence

Penny Pilot talks to its models (ADR-0003's classifier and reasoning roles) through three native provider adapters — OpenAI, Anthropic, and Ollama — implemented over one shared HTTP client (`reqwest`) behind one shared trait. Each adapter speaks its provider's native wire protocol, so each keeps its exact native semantics (Anthropic's tool use and system prompt, Ollama's local keep-alive and JSON output) instead of being flattened through an OpenAI-compatible layer. One client covers all three protocols, so the project does not take on per-provider SDK crates. No model is configured by default: agentic features stay off until the user picks a provider, so nothing is called out of the box. Auto-categorization confidence is the model's own self-reported score on a structured `{category, confidence}` suggestion, gated by a user-configurable threshold (default 0.7). With `model.classifier_schema = "systemone"` the Ollama classifier instead calls the System One decision API (`/v1/systemone`): one `choice` question whose options are the category names, answered by a decision model such as Clef 2 with a probability per option and no generated text. The suggestion is the likeliest option, and its confidence is that option's probability rather than a self-reported score, so the same threshold applies. The reasoning role keeps the chat API, because a decision model writes no text.

## Considered Options

- **OpenAI-compatible HTTP only** — one adapter covering OpenAI, Ollama, and llama.cpp. Rejected: it flattens Anthropic's native API and loses first-class semantics for each provider; the user explicitly wants native paths.
- **Three native adapters on per-provider SDK crates** — rejected: three dependency trees for the same job the shared HTTP client already does, plus beta-SDK churn.
- **Three native adapters over one shared HTTP client** — chosen.

## Consequences

- One HTTP client and three wire protocols behind a single trait; adding or removing a provider is incremental.
- Native provider semantics are preserved without per-provider SDK crates, at the cost of maintaining each protocol's request and response shape by hand.
- No surprise egress: with no model configured, the app does not call out and auto-categorization jobs park as pending (see ADR-0007).
- The confidence gate applies only to the model suggestion; deterministic merchant rules, applied first, need no confidence.
