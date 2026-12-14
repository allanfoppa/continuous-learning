---
layout: month
title: September
permalink: /2027/september/
---

## Focus: Production AI, Security & Guardrails

The month ends with a deployed stack containing a gateway, cache, guardrails, and prompt-injection tests.

| Week | Focus | Deliverable |
| --- | --- | --- |
| 1 | Serving and inference: Ollama, vLLM, batching, VRAM, API vs hosted deployment | Local July model stack with latency and cost comparison |
| 2 | Routing and resilience: complexity/cost/latency routing, fallbacks, semantic retries, degradation, caches | Gateway with routing, fallback, cache, and cost metrics |
| 3 | Security: direct and indirect prompt injection, tool exfiltration, least privilege, secrets | Capstone threat model and injection tests |
| 4 | Guardrails and reliability: input/output validation, moderation, human approval, timeouts, retries, deployment | Guarded deployment and basic red-team suite |

### Reference Materials

- OWASP Top 10 for Large Language Model Applications
- Simon Willison articles on prompt injection
- vLLM documentation
- Prompt-caching documentation from selected providers
