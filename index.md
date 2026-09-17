---
layout: home
title: Home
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

Welcome to my structured learning path for 2026! This repository tracks my progress through backend development, software architecture, and best practices.

## 2026 Learning Path

### Monthly Focus Areas

{% for month in page.months -%}
- **[{{ month.name | capitalize }}]({{ "/2026/" | append: month.name | append: "/" | relative_url }})** - {{ month.topic }}
{% endfor %}

## About This Journey

Recently, SDD (Spec-Driven Development) and AIDD (AI-Driven Development) have been in high demand across active projects, prompting a realignment of this learning path.

This roadmap is designed to build a solid foundation in my core areas of study while applying the practical knowledge gained during the "Payment Methods Workshop with a focus on Open Finance" at the Eldorado Research Institute.
