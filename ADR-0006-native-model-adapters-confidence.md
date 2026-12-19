# Model communication uses native adapters, no default, and self-reported confidence

Penny Pilot talks to its models (ADR-0003's classifier and reasoning roles) through three native provider adapters — OpenAI, Anthropic, and Ollama — implemented over one shared HTTP client (`reqwest`) behind one shared trait. Each adapter speaks its provider's native wire protocol, so each keeps its exact native semantics (Anthropic's tool use and system prompt, Ollama's local keep-alive and JSON output) instead of being flattened through an OpenAI-compatible layer. One client covers all three protocols, so the project does not take on per-provider SDK crates. No model is configured by default: agentic features stay off until the user picks a provider, so nothing is called out of the box. Auto-categorization confidence is the model's own self-reported score on a structured `{category, confidence}` suggestion, gated by a user-configurable threshold (default 0.7).

## Considered Options

- **OpenAI-compatible HTTP only** — one adapter covering OpenAI, Ollama, and llama.cpp. Rejected: it flattens Anthropic's native API and loses first-class semantics for each provider; the user explicitly wants native paths.
- **Three native adapters on per-provider SDK crates** — rejected: three dependency trees for the same job the shared HTTP client already does, plus beta-SDK churn.
- **Three native adapters over one shared HTTP client** — chosen.

## Consequences

- One HTTP client and three wire protocols behind a single trait; adding or removing a provider is incremental.
- Native provider semantics are preserved without per-provider SDK crates, at the cost of maintaining each protocol's request and response shape by hand.
- No surprise egress: with no model configured, the app does not call out and auto-categorization jobs park as pending (see ADR-0007).
- The confidence gate applies only to the model suggestion; deterministic merchant rules, applied first, need no confidence.
