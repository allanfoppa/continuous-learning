---
layout: home
title: 2026 Learning Path
permalink: /2026/
months:
  - name: january
    topic: OOP & Clean Code
  - name: february
    topic: Clean Architecture & Dependency Injection
  - name: march
    topic: Design Patterns
  - name: april
    topic: Testing & Quality Assurance with AI
  - name: may
    topic: Distributed Systems & Database Fundamentals
  - name: june
    topic: AI Integration & MCP
  - name: july
    topic: Backend Framework (NestJS) & Web APIs
  - name: august
    topic: CI/CD & DevOps
  - name: september
    topic: Spec-Driven Development (SDD) & Context Engineering
  - name: october
    topic: AI-Driven Development (AIDD) & Agentic Workflows
  - name: november
    topic: Revision
  - name: december
    topic: 2027 Planning
---

<nav style="display: flex; justify-content: space-between; margin-bottom: 1.5rem;">
  <a href="{{ '/' | relative_url }}">← Home</a>
  <a href="{{ '/2027/' | relative_url }}">2027 →</a>
</nav>

## 2026 Learning Path

{% for month in page.months -%}
- **[{{ month.name | capitalize }}]({{ "/2026/" | append: month.name | append: "/" | relative_url }})** - {{ month.topic }}
{% endfor %}
