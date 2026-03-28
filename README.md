# Portfolio Intelligence Platform — PRD

Product Requirements Document for an agentic data platform that synthesizes cross-portfolio intelligence for PE-backed software companies.

---

## What This Is

This is a **product artifact / writing sample** — not runnable code. It demonstrates product thinking for a complex agentic platform designed to solve a real operational problem in private equity portfolio management.

The PRD was written for a PE firm that acquires ~one software company per week. Each acquired company uses the same categories of tools (CRM, project management) but configures them in completely bespoke ways. The platform described here uses AI agents to autonomously learn each company's operational language and synthesize cross-system intelligence for portfolio leadership.

## Key Concepts

- **Context Graph** — A structured, queryable representation of how a specific company uses its tools. Generated autonomously by a deep research agent that maps schema metadata, forms hypotheses about conventions, and validates them against live data.

- **MCP Architecture** — The platform exposes the Context Graph and data connectors via [Model Context Protocol](https://modelcontextprotocol.io/) servers, making portfolio intelligence available inside existing AI tools (Claude, Cursor) rather than requiring a custom UI.

- **Agentic Workflows** — Multi-pass deep research agents that scan, hypothesize, and validate. Lightweight maintenance agents that detect process drift over time. Briefing agents that synthesize findings into structured intelligence.

- **Multi-Company Data Synthesis** — A repeatable playbook that onboards any acquired company's tooling without schema normalization or database migrations. The same structural questions are answered regardless of whether the company uses Jira or Linear, HubSpot or Zendesk.

## The Problem It Solves

When a PE firm acquires companies at pace, portfolio PMs inherit product roadmaps built on founder intuition. The data to make better decisions exists in CRMs and project management tools — but every company encodes decisions differently. Bespoke Jira label taxonomies, idiosyncratic HubSpot field usage, and custom deal stages that mean different things in different companies make manual synthesis unsustainable as a PM's portfolio grows from one company to twenty.

This platform replaces weeks of manual discovery with an autonomous agent that learns how each company operates and delivers synthesized intelligence within an hour of integration.

## Note

This is a product artifact demonstrating PRD writing, systems thinking, and agentic architecture design. It is not associated with runnable source code.
