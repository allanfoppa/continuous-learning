---
layout: home
title: 2027 Learning Path
permalink: /2027/
months:
  - name: january
    topic: LLM Foundations & Prompting
  - name: february
    topic: Tool Use, Function Calling & Advanced MCP
  - name: march
    topic: RAG Fundamentals
  - name: april
    topic: Advanced RAG, Context Engineering & Memory
  - name: may
    topic: Agent Engineering
  - name: june
    topic: Evals & Observability
  - name: july
    topic: Fine-tuning
  - name: august
    topic: Agentic Development Environment
  - name: september
    topic: Production AI, Security & Guardrails
  - name: october
    topic: Capstone - Personal AI Engineering Platform
  - name: november
    topic: Annual Review
  - name: december
    topic: 2028 Planning
---

<nav style="display: flex; justify-content: space-between; margin-bottom: 1.5rem;">
  <a href="{{ '/' | relative_url }}">← Home</a>
  <a href="{{ '/2026/' | relative_url }}">2026 →</a>
</nav>

## 2027 Learning Path

The 2027 plan builds the complete AI engineering stack: 10 months of study, one review month, and one planning month. Each month is divided into 4 weeks with one weekly deliverable.

### Phases

- **January-February:** LLM foundations, prompting, tool use, and MCP
- **March-April:** RAG, advanced retrieval, context engineering, and memory
- **May-June:** Agent engineering, evals, and observability
- **July:** Fine-tuning
- **August-October:** Agentic development, production deployment, security, and the capstone
- **November-December:** Annual review and 2028 planning

{% for month in page.months -%}
- **[{{ month.name | capitalize }}]({{ "/2027/" | append: month.name | append: "/" | relative_url }})** - {{ month.topic }}
{% endfor %}
