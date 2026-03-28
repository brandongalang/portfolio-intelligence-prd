# PRD: Apex Capital Portfolio Intelligence Platform (v1)

**Author:** Jordan Reeves
**Last Updated:** March 18, 2026
**Design Partner:** Verdana Labs

---

## 1. Problem & Opportunity

### The Problem

When Apex Capital acquires a software company, the portfolio PM and engineering team inherit a product roadmap built on founder instinct and ad hoc customer conversations. The foundational questions — *What are customers actually complaining about? Which features are requested across multiple accounts? What does the support queue reveal about unmet needs vs. bugs?* — are answerable in theory. The data exists in CRMs and project management tools. But synthesizing it into actionable intelligence requires weeks of manual discovery because every acquired company encodes decisions differently: bespoke Jira label taxonomies, idiosyncratic HubSpot field usage, custom deal stages that mean different things in different companies.

This is a context synthesis problem, not a data access problem. Access requires one onboarding meeting. Synthesis requires learning a company's operational language — how they categorize support tickets, what their Jira labels actually mean, where customer signal connects (or doesn't) to engineering execution. That manual learning doesn't scale when a PM's portfolio grows from one company to five to twenty, and Apex Capital acquires at a pace of roughly one company per week.

The result: product leadership operates with stale, shallow context. Roadmap decisions at portfolio companies continue to be made on intuition rather than aggregated signal. The opportunity cost compounds with each acquisition.

### What "Good" Looks Like

A PM inherits a new acquisition. Once the company's tool integrations are connected, the platform's deep research agent runs autonomously — mapping how the company actually uses its tools, surfacing customer friction themes, cataloging engineering activity, and identifying where the two diverge. Within roughly an hour, the PM opens a unified briefing interface showing:

- **How this company uses its tools** — not the schema documentation, but what the data reveals about conventions, labeling patterns, and field usage.
- **What customers are saying** — top friction themes weighted by account value with representative evidence.
- **What engineering is doing** — active work clusters and whether they connect to customer signal.
- **Where the gaps are** — explicit divergences where customer pain is loud and engineering response is absent.
- **What to investigate next** — synthesized hypotheses the PM can validate in their next meeting.

The PM reads the brief, follows their intuition into the findings that catch their attention, asks follow-up questions conversationally, and leaves with enough context to function. They don't perform analysis — the agent already did it. They orient, deepen where it matters, and act.

When the PM returns weeks later to re-engage, the same interface re-roots them in the company's current state. The experience is identical whether the underlying stack is HubSpot + Jira or HubSpot + Linear. That consistency across heterogeneous tooling is what makes this a platform, not a one-off integration.

The platform drives three core outcomes:

- **Prioritization:** Which engineering investments execute against verified customer signals?
- **Persistent Signal Tracking:** What do customers consistently raise that engineering deprioritizes?
- **Calibrated Confidence:** Which signals are reliable vs. thin, lagging, or structurally ambiguous — and does the platform say so explicitly?

---

## 2. Primary Users

### User 1: Portfolio Product Manager

**JTBD:** Get oriented on a company's customer reality and engineering execution state — fast enough to be useful in the next meeting, deep enough to trust their own judgment.

**What they need to see:**
- A synthesized brief covering customer friction themes (with ticket volume and ACV weighting), engineering activity clusters (with customer signal linkage), and explicit signal-execution gaps.
- Evidence underneath every claim — expandable ticket IDs, issue references, and account names so the PM can validate the synthesis against raw data if they choose.
- Suggested follow-up questions that reflect what a smart analyst would ask next, specific to the findings surfaced — not generic templates.

**Frequency:**
- **At onboarding:** Full synthesis. The PM knows nothing about the company and needs to absorb its operational landscape end-to-end.
- **Recurring (weekly/bi-weekly):** Re-orientation. The PM manages a growing portfolio and needs to re-root in a company's context. The same interface serves both modes — at onboarding it's comprehensive; on return it's a refresher grounded in current data.

### User 2: Portfolio Engineer / Tech Lead

**JTBD:** Distinguish Jira issues tied to customer complaints from internally-driven technical debt to prioritize sprint execution.

**What they need to see:**
- Which active Jira issues have corresponding customer signal in HubSpot, and which don't.
- The customer-facing weight of engineering work — are the tickets driving this epic from high-ACV accounts or low-touch users?

**Frequency:** Weekly during sprint planning. Engineers access the platform's data layer through an MCP server integrated into their existing tools (e.g., Cursor, Claude). The deep research agent's Context Graph — the map of how the company's tools are structured — is exposed as a reusable skill, so any agent the engineer works with inherits an understanding of the company's bespoke conventions without re-discovery.

---

## 3. Minimal Viable System Scope (v1: Verdana Labs)

### Data Sources In Scope

v1 targets HubSpot and Jira. These represent the two sides of the core signal gap: customer-facing reality and engineering execution. Incorporating additional sources before validating this baseline adds noise without adding clarity.

**HubSpot:**
- **Support Tickets** — The primary source of qualitative customer pain, feature requests, and friction signals. Tickets are time-stamped, categorized, and attributable to specific accounts. This is where the customer's voice lives.
- **Deals / Accounts** — Weights ticket signals by account health (ACV, deal stage, churn risk). Without this, all tickets look equally important. A bulk import failure affecting three $120K accounts is a different problem than the same issue on a free trial.
- **Contacts** — Maps tickets to accounts to distinguish end-user friction from decision-maker escalations.

**Jira:**
- **Issues & Epics** — The ground truth for engineering execution. Epics provide roadmap signal; issues provide sprint-level specifics.
- **Labels & Custom Fields** — The company-specific semantic layer. This is where bespoke conventions live — a `cust-reported` label, a custom field linking to HubSpot ticket IDs, priority schemes that mean different things in different companies. The platform must learn these, not assume them.
- **Comments** — Captures unstructured prioritization reasoning absent from structured fields. Often contains the "why" behind a decision that status fields don't.

### Additional Instrumentation Worth Considering for v1

**Product Analytics (e.g., Amplitude, Mixpanel):** If the portfolio company has an existing product analytics deployment, integrating usage data adds a behavioral signal layer that neither support tickets nor Jira provide. Support tickets tell you what customers *report*; analytics tell you what customers *do*. For example, a feature request for "easier bulk import" carries more weight if analytics show that 40% of users who start a bulk import abandon it midway. The investment is justified in v1 *only* if the instrumentation already exists — standing up a new analytics deployment is out of scope.

### Deferred to v1.5 / v2

- **Conversational Intelligence (Fireflies, Granola, or equivalent):** Meeting recordings and call transcripts capture unprompted customer voice that bypasses support ticket submission friction. High-value signal source, but integration complexity is higher (unstructured audio/transcript data, privacy considerations). Worth adding once the baseline HubSpot + Jira synthesis is validated.
- **Slack / Internal Comms:** Founders and engineers often document decisions in Slack channels rather than Jira. This "shadow data" is real but integrating it before validating core signal sources spreads the platform too thin.
- **Zendesk:** Represents the equally common alternative to Jira for support ticketing. v1 validates the connector pattern with Verdana Labs's stack; Zendesk follows as a priority to ensure the playbook generalizes to other acquired companies.

### Explicitly Out of Scope for v1

- **Data Warehousing / ETL Pipelines:** Data is synthesized live in-context by the agent. Warehousing adds engineering overhead before validating signal utility.
- **Custom Dashboards / BI Tools:** The platform is a briefing interface with conversational follow-through, not a dashboard. Adding filters, date pickers, or pivot tables would shift the PM from consumer to analyst — the opposite of the design intent.

---

## 4. Instrumentation & Visibility Requirements

### Baseline Expectations (Verdana Labs)

We expect Verdana Labs's stack to provide:

- **HubSpot API access (read-only):** Support tickets with timestamps, associated contacts, and account linkage. Deal records with ACV and stage data. Standard HubSpot API with well-documented endpoints.
- **Jira API access (read-only):** Issues and epics with status, labels, custom fields, and comments. Standard Jira REST API.
- **Reasonable data volume:** Enough ticket and issue history (ideally 6-12 months) to identify recurring themes vs. one-off anomalies.

### Expected Gaps

- **Inconsistent labeling:** Jira labels are likely applied unevenly — some customer-reported issues tagged correctly, others not. This is not a gap to fix in the source system; it's a gap the platform's Context Graph addresses by inferring categorization patterns from unstructured text (comments, ticket descriptions) when structured metadata is incomplete.
- **Sparse cross-system linking:** HubSpot tickets may not consistently reference Jira issue IDs, and vice versa. The platform bridges this through semantic matching — correlating ticket descriptions with issue titles/descriptions rather than relying on explicit ID references.
- **Missing account attribution:** Some support tickets may lack account association. The platform flags these as data quality limitations in its confidence annotations rather than silently excluding them.

The key insight: data inconsistency is the norm across portfolio companies, not an exception. The platform is designed to work *with* messy data and annotate its uncertainty, rather than requiring clean data as a precondition.

### The Repeatable Playbook

This approach generalizes to future acquisitions without database migrations or schema normalization:

1. **Integrate:** Configure read-only API credentials for the acquired company's tools during a 60-minute technical discovery session.
2. **Map:** The deep research agent runs autonomously — executing multi-pass scans to map schema metadata, form hypotheses about tool usage conventions, and validate them against the data. Pass 1 maps the schema. Pass 2 spawns sub-agents to test specific hypotheses (e.g., "Are Jira tickets tagged with HubSpot IDs?" or "Do deal stages correlate with ticket volume?").
3. **Synthesize:** The agent produces a Context Graph (a structured representation of how the company uses its tools) and an initial briefing. Both are available through the unified interface.
4. **Expose:** The Context Graph is published as a reusable skill on the MCP server, so any downstream agent — whether a PM's briefing query or an engineer's IDE assistant — inherits the company's operational context automatically.
5. **Maintain:** Webhooks from the company's tools feed a delta log. A lightweight agent evaluates changes on a nightly/weekly cadence to detect process drift (e.g., new labels introduced, conventions changing) and updates the Context Graph accordingly.

The playbook is tool-agnostic at the pattern level. Whether the acquired company uses Jira or Linear, HubSpot or Zendesk, the agent is always answering the same structural questions: *How do they encode customer pain? How do they encode engineering intent? What's the bespoke semantic layer? Where are the gaps between the two?*

---

## 5. Core User Stories & Acceptance Criteria

### Workflow 1: Onboarding Briefing

- **Who:** Portfolio PM
- **Cadence:** Once per acquisition (triggered automatically when integrations are connected)
- **Story:** As a Portfolio PM inheriting an acquisition, I want the platform to autonomously scan the company's HubSpot and Jira, synthesize what it finds, and present me with a structured brief so I can walk into my first technical discovery session with grounded context and testable hypotheses.
- **Acceptance Criteria:**
  - Given read-only API credentials, the deep research agent completes its scan and produces a Context Graph and briefing without human intervention.
  - The brief surfaces at least 3 customer friction themes with ticket counts and ACV weighting.
  - The brief identifies at least 2 signal-execution gaps — areas where customer signal volume and engineering activity diverge — citing specific ticket IDs and issue keys as evidence.
  - Every claim in the brief is expandable to show underlying evidence (ticket titles, issue references, account names).
  - The brief includes a "Company Context" section explaining how the company uses its tools (label conventions, field usage patterns, deal stage semantics) so all other findings are interpretable.
  - The brief concludes with agent-generated hypotheses explicitly framed as unvalidated — patterns the system noticed that warrant human verification.
  - All findings carry confidence annotations. The system states what it cannot conclude as clearly as what it can.

### Workflow 2: Conversational Follow-Through

- **Who:** Portfolio PM
- **Cadence:** Ad hoc, during or after reviewing the brief
- **Story:** As a Portfolio PM reviewing a company brief, I want to ask follow-up questions about any finding and receive grounded, cited answers so I can build my mental model without leaving the interface or manually searching source systems.
- **Acceptance Criteria:**
  - Each brief section includes contextual suggested prompts specific to the findings surfaced (e.g., "Which accounts are most affected by import failures?" not "Tell me more").
  - Clicking a suggested prompt initiates a conversational session pre-populated with that question (editable before sending).
  - If the PM clicks a prompt while a session is active, they are asked whether to continue the current session or start fresh.
  - Agent responses include source citations (HubSpot ticket IDs, Jira issue keys) that the PM can click to view the underlying evidence.
  - The agent uses the company's Context Graph to interpret data correctly — understanding bespoke label meanings, field conventions, and schema structure without the PM having to explain them.

### Workflow 3: Recurring Re-Engagement

- **Who:** Portfolio PM
- **Cadence:** Weekly or bi-weekly
- **Story:** As a Portfolio PM managing a growing portfolio, I want to return to any company's briefing and quickly re-root in its current state so I can maintain working context across many companies without manually reviewing source systems.
- **Acceptance Criteria:**
  - The briefing reflects current data (based on the most recent Context Graph update, not a stale snapshot).
  - The PM can review the brief and initiate follow-up conversations identically to the onboarding flow.
  - The experience is consistent across companies regardless of their underlying tool stack.

### Workflow 4: Engineer Sprint Context

- **Who:** Portfolio Engineer / Tech Lead
- **Cadence:** Weekly during sprint planning
- **Story:** As a Portfolio Engineer, I want to query the platform's data layer from my existing development tools to understand which Jira issues in my sprint are connected to customer signal and which are internally driven, so I can prioritize accordingly.
- **Acceptance Criteria:**
  - The MCP server exposes tools for querying HubSpot tickets, Jira issues, and the company Context Graph from any MCP-compatible client (Claude, Cursor).
  - The Context Graph is loaded as a skill before data queries, so the agent interprets company-specific conventions (labels, custom fields) without explanation.
  - Responses include source citations enabling the engineer to verify against raw tools.

### Workflow 5: Cross-Portfolio Pattern Recognition

- **Who:** Portfolio PM or Apex Capital leadership
- **Cadence:** Monthly or at portfolio reviews
- **Story:** As a Portfolio PM managing multiple companies, I want to identify friction patterns that recur across portfolio companies so Apex Capital can invest in shared solutions or recognize systemic acquisition risks.
- **Acceptance Criteria:**
  - The PM can query across multiple company Context Graphs (e.g., "Which portfolio companies have unaddressed data import issues?").
  - Responses attribute findings to specific companies with evidence citations.
  - The platform flags where pattern similarity is structural (same root cause) vs. superficial (similar keywords, different problems).

---

## 6. Success Metrics

### User Behavior (Leading Indicators)

- **Brief-to-Conversation Rate:** What percentage of PM sessions that start with the brief lead to at least one follow-up query? High rate = the brief is surfacing things worth investigating. Low rate = the brief is either comprehensive enough or not compelling enough (qualitative feedback disambiguates).
- **Session Depth:** Average number of follow-up queries per session. Increasing depth over time suggests PMs are building more sophisticated mental models and asking harder questions.
- **Source System Fallback Rate:** How often do PMs log into native HubSpot or Jira after using the platform? Sustained native tool usage indicates the platform isn't providing sufficient depth or trust.
- **Returning Usage:** Do PMs come back for recurring re-engagement, or is the tool used once at onboarding and abandoned? Retention is the strongest signal of ongoing value.

### Platform Delivery (Technical Metrics)

- **Time to First Brief:** Duration from API credential configuration to a complete briefing available in the interface. Target: under 1 hour.
- **Context Graph Accuracy:** Measured via structured PM feedback during the shadow comparison period — "the agent inferred X, reality was Y." Target: >80% accuracy on tool convention inferences by end of Phase 2.
- **Connector Reliability:** Uptime on the MCP/API layer without exhausting target SaaS rate limits. Target: 99%.

---

## 7. Key Risks & Open Questions

| Risk | Impact | Mitigation | Resolution Timeline |
|---|---|---|---|
| **Inferred conventions are wrong** — The Context Graph misreads how a company uses its tools (e.g., assumes a Jira label means "customer-reported" when it doesn't). | High — PM acts on incorrect synthesis. | Every inference is annotated with confidence. The brief includes an "Open Hypotheses" section explicitly flagging uncertain inferences for human validation. PM feedback during Phase 2 trains the system. | Weeks 3-4 (shadow comparison period) |
| **Data quality is too poor to synthesize** — HubSpot tickets lack account attribution, Jira labels are inconsistent, cross-system linking is absent. | Medium — Brief is thin or low-confidence. | The platform is designed to work with messy data. It infers from unstructured text when structured fields are incomplete and flags data quality gaps explicitly. The brief says "this inference is based on 3 tickets, treat as weak signal." | Validated during Phase 1 with Verdana Labs sandbox |
| **Unstructured "shadow" data** — Key decisions documented in Slack, Zoom calls, or founder conversations that never reach HubSpot or Jira. | High — Context Graph has structural blind spots. | Surfaced as a known limitation during the technical discovery session. Conversational intelligence (Fireflies) is the v1.5 mitigation. The brief explicitly notes what data sources it does and doesn't have access to. | v1.5 (Weeks 8-12) |
| **API rate limit exhaustion** — Deep research agent runs sustained queries against live APIs during the initial scan. | Medium — Scan fails or is throttled. | Implement caching (TTL ~1 hour) for bulk objects. Constrain agent pagination depth. Use batch endpoints where available. | Addressed in initial build |
| **PM doesn't trust the synthesis** — Even with citations, the PM doesn't believe the agent's analysis enough to act on it. | High — Platform is unused. | Trust is built through the evidence layer (every claim expandable to raw data), confidence annotations, and the shadow comparison period where PMs verify agent output against their own manual findings. | Ongoing through Phase 2-3 |
| **Generalization fails** — The approach works for Verdana Labs (HubSpot + Jira) but doesn't transfer to companies with different stacks. | Medium — Platform doesn't scale with acquisitions. | The Context Graph schema is tool-agnostic — it always answers the same structural questions regardless of source system. Validate by running the agent against a second company with a different stack in Phase 1. | Weeks 1-2 (retrospective calibration) |

---

## 8. Rollout Plan

### Phase 1: Prototype & Validation (Weeks 1-2)

- Build a functional prototype demonstrating the full PM experience: company home → structured brief → conversational follow-through → company switching.
- Use synthetic data modeled on Verdana Labs's stack (HubSpot + Jira) and a second fictional company with a different stack (e.g., HubSpot + Linear) to validate that the interface generalizes.
- Acquire read-only sandbox API credentials during a 60-minute technical discovery session with Verdana Labs engineering.
- Run the deep research agent against the Verdana Labs sandbox to validate that it can autonomously map tool conventions and produce a meaningful Context Graph.
- **Retrospective calibration:** Run the agent against 2-3 previously onboarded companies. Compare agent output to what PMs learned manually to identify prompt-level gaps.

### Phase 2: Shadow Comparison & Feedback (Weeks 3-4)

- Deploy to two portfolio PMs using real Verdana Labs data.
- Run the platform's briefing concurrently with a manual onboarding process — the PM does their normal discovery work and then compares what they found to what the platform surfaced.
- Collect structured feedback: "the agent inferred X, reality was Y." This becomes the training signal for prompt optimization.
- Iterate on brief structure, suggested prompts, and confidence calibration based on what PMs actually find useful vs. what they skip.

### Phase 3: Production & Expansion (Weeks 5-8)

- Harden the platform for ongoing production use across the portfolio.
- Onboard 2-3 additional portfolio companies to validate the repeatable playbook.
- Publish internal documentation codifying the onboarding process (API config → agent scan → Context Graph → brief available).
- Execute an executive demo showing the end-to-end experience: a PM onboards to a new company, reviews the brief, asks follow-up questions, then switches to a second company — same interface, different stack, same quality of synthesis.

### Gathering Early Signal Without Overbuilding

The prototype uses synthetic data to demonstrate the full experience loop before investing in production infrastructure. The shadow comparison in Phase 2 validates accuracy against real PM judgment before scaling. The company switcher in the prototype demonstrates generalizability without requiring multiple production integrations. At each phase gate, the question is: *are PMs making better decisions faster?* If yes, expand. If not, the investment is two weeks of prototyping and a few weeks of iteration — not a multi-month platform build.
