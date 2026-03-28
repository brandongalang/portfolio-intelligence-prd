# PRD: Atlas Portfolio Intelligence — Interactive Prototype (v0)

**Author:** Jordan Reeves  
**Last Updated:** March 28, 2026  
**Design Partner:** Verdana Labs (synthetic briefing content)

---

## 1. Purpose & Audience

This document specifies **the interactive prototype only** — the portfolio demonstration of **Atlas**, a briefing-first interface for portfolio product managers at **Apex Capital**. It is a **writing and UX spec** paired with static/synthetic data, not a production integration document.

A separate body of work (outside this prototype) covers the full agentic platform: live HubSpot/Jira connectors, Context Graph generation, and MCP exposure. **v0 proves the reading, navigation, and trust model** before anyone commits to connector hardening.

**Primary reader:** PM evaluating the prototype experience.  
**Secondary:** Engineering scoping a v1 that would hydrate the same UI from real APIs.

---

## 2. Problem (Prototype Framing)

When Apex acquires a software company, portfolio PMs inherit roadmaps built on intuition. Useful signal lives in CRMs and work trackers, but every company encodes it differently. The **prototype** must show how a PM could **orient in one sitting**: company context, customer friction themes, engineering activity, explicit gaps, and cited evidence — without opening five tabs.

---

## 3. Prototype Goals (What v0 Must Demonstrate)

1. **Company switcher** — At least two synthetic portfolio companies (e.g., Veridia, Meridian Field Services) with distinct copy, stacks, and briefing content.
2. **Structured brief** — Sections for: thesis / company context, friction themes (with volume/weight cues), engineering/signal gaps, and “what to explore next.”
3. **Evidence affordance** — Claims can expand to **mock** ticket/issue/account citations so the PM pattern-learns “trust but verify.”
4. **Conversational follow-through** — A chat panel with realistic placeholder assistant responses and **suggested prompts** tied to the visible brief (not generic filler).
5. **Loading / freshness metaphor** — Brief “context updated” or shimmer states so the demo feels alive without backend jobs.
6. **No live SaaS dependencies** — All data is authored JSON/inline content or bundled fixtures; no OAuth, no API keys in the demo artifact.

Non-goals for v0: warehouse/ETL, auth, role-based access, MCP packaging, accuracy of real inference, or multi-tenant administration.

---

## 4. Primary User & Core Jobs (Prototype)

**Portfolio Product Manager**

| Job | Prototype behavior |
|-----|---------------------|
| Onboard mentally to a new asset | Read switchable company brief in ≤10 minutes |
| Decide what to dig into next | Use gap callouts + suggested chat prompts |
| Sanity-check synthesis | Expand evidence rows; see that citations exist (mock) |
| Return later | Same layout; copy can imply “refreshed” state |

---

## 5. Information Architecture (Screens & Regions)

### 5.1 Global chrome

- **Product name:** Atlas  
- **Company selector:** Changes all brief content (title, thesis, sections, chat seed).  
- **Stack badge:** Short text (e.g., HubSpot + Jira) — illustrative, not queried live.  
- **Freshness line:** e.g., “Context updated *n hours ago*” (static or toggled for demo).

### 5.2 Main briefing surface (scrollable)

Ordered blocks (exact labels may be tuned in implementation):

1. **Company title + thesis** — One paragraph investment / operating thesis.  
2. **Company context** — How this asset uses its tools (labels, fields, conventions) — **plain language**, not schema dumps.  
3. **Friction themes** — Ranked or grouped issues from “customers”; each row shows volume/weight and expands to mock evidence.  
4. **Engineering / signal alignment** — What engineering is focused on vs. what customers are saying; missing links called out.  
5. **Hypotheses / open questions** — Explicitly framed as *unvalidated* prompts for the PM’s next conversation.  

Optional: compact KPI strip (purely decorative numbers for demo).

### 5.3 Assistive panel (chat)

- Suggested prompts reflect **visible section** (e.g., import failures, epic misalignment).  
- Responses should **cite** mock ticket/issue IDs in prose to reinforce the product pattern.  
- No requirement for RAG or tool use in v0; transcripts are authored.

---

## 6. Content & Data Rules

- **Synthetic only:** Names, companies, ticket text, and metrics are fictional; no real customer strings.  
- **Two company profiles minimum** — Different enough to show the switcher is not cosmetic (different thesis, themes, stacks).  
- **Confidence language:** Where the full platform would annotate uncertainty, the prototype may use **static** footnotes (“inferred from 3 tickets — weak signal”).  
- **Accessibility:** Semantic headings, sufficient contrast, keyboard-reachable disclosure for evidence.

---

## 7. Acceptance Criteria (Prototype Done)

- [ ] Switching companies updates **all** narrative blocks — no dead placeholders.  
- [ ] Every major claim in friction/gap sections has at least one **expandable evidence** UI state.  
- [ ] Chat suggestions change meaningfully when the active company changes.  
- [ ] Demo runs from a **static host** or local `file`/Next dev server with no secrets.  
- [ ] README states clearly: *demonstration artifact, not production software.*

---

## 8. Relationship to the Full Platform

The broader Apex **Portfolio Intelligence** vision — autonomous deep-research agents, Context Graph, MCP tools for engineers, recurring drift detection — remains the **north star** for a later PRD or architecture memo. **This v0 PRD is only the experiential shell** that makes that vision legible to PMs in a sales or interview context.

---

## 9. Open Questions (For Future v1)

- Single-page vs. routed deep-links for portfolio review decks?  
- How much of chat history should persist in-session for the demo?  
- When live data lands, what is the minimum viable **confidence** taxonomy that maps 1:1 onto this UI?
