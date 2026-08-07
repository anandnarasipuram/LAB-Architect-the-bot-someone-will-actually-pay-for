# Autonomous Agent Project Plan
### School Book-Order Consolidation Agent

> Working draft for instructor discussion. Sections 1–6 are the planning deliverable. Section 7 (Proof of Learning) is a placeholder to be completed after the thin-slice build runs.

---

## 1. Use Case

**Problem statement**
A family-run book supply business in India supplies textbooks to 30+ schools [confirm exact number] across the region. Every school year, each school sends in its book requirements as a messy, free-form message — usually over WhatsApp, often as photos of handwritten lists. A person then reads every message and hand-sorts thousands of titles into a **separate consolidated order for each of the 4–5 publishers**, tallying quantities by class and by title. It is slow, error-prone, and happens under deadline pressure at the same time every year.

**Target users**
- Primary: the shop owner / staff who currently do the manual sorting.
- Indirect beneficiaries: the 30+ schools (faster, more accurate fulfillment).

**How we know it's working (verification)**
The consolidated per-publisher order quantities must equal the sum of the individual school requests, checkable to the unit. Example: if School A requests 10 of "Full Marks Science 6" and School B requests 15, the Publisher order must show 25. This exact-match arithmetic is the core verifiable claim of the project.

**Current process (manual, today)**
Staff open each WhatsApp message, interpret the (often handwritten, sometimes multilingual) contents, identify the correct publisher and edition for each title, and manually accumulate quantities per publisher / class / title on paper or in a notebook before placing orders.

---

## 2. Technology Stack

**Technology Selection Framework — answers**

| Question | Answer | Lab framework → our decision |
|---|---|---|
| Does it need external knowledge? | Yes | **Needs RAG.** The agent must look each title up in an external product catalog (title → publisher, class, price). *See "On RAG" below — at MVP scale this is a simple lookup, not vector RAG.* |
| Does it need to interact with external systems? | Yes | **Needs tools/integrations**, handled via n8n — messaging intake (WhatsApp/Telegram) and Notion/Sheet output. |
| Does it need multi-step reasoning? | Yes | Framework suggests **LangGraph**; we use an **n8n linear pipeline** (parse → match → aggregate → compose) instead. *See "Why n8n, not LangGraph" below.* |
| Does it need to integrate with business systems? | Yes | **n8n** for orchestration and integrations. |
| Does it need to be autonomous? | Yes | **Needs scheduling, error handling, monitoring** — scheduled ~3h run, `pending → ordered` status guards, and human review of low-confidence matches. |

**On RAG.** This is a "yes" to external knowledge, but the honest form depends on scale. For the MVP (~15–20 seeded titles), the entire catalog fits inside the LLM prompt, so matching is an in-context lookup — *not* classic RAG, and no vector database is needed. It becomes true RAG (embeddings + vector retrieval via `pgvector`) only at production scale, when a shop's catalog runs to thousands of SKUs that can't fit in a prompt. So: RAG is the right architecture for the scaled product; the MVP proves the pipeline with a simpler lookup first.

**Why n8n, not LangGraph.** The reasoning here is a fixed linear pipeline, not branching or looping agentic control — every request follows the same parse → match → aggregate → compose path. n8n expresses that clearly and natively handles the integrations. LangGraph earns its place when you need stateful, conditional, multi-path agent behavior; if the logic grows that way later, it's the natural upgrade.

**Selected stack**
- **Core LLM:** OpenAI (or Anthropic) API — used for language tasks only: parsing free text, matching messy titles, composing the final message.
- **Catalog / matching:** MVP — a small seeded catalog table with LLM-assisted matching. At scale — embeddings + vector search (pgvector) for title-to-SKU matching across thousands of items.
- **Orchestration / agent framework:** n8n — visual, fast, integration-rich, and already familiar. Deterministic aggregation handled in a Function/code node (not the LLM).
- **Storage:** MVP — Notion or Google Sheet (requests table, catalog, output log). Productized — Postgres/Supabase.
- **Integrations:** Intake channel (WhatsApp Business for production; simpler channel such as a Form/Telegram for the MVP proof), Notion/Sheets for output.

**Core design principle: LLM for language, code for math.**
The LLM parses, matches, and composes. The arithmetic consolidation is deterministic code. This division keeps the numeric output reliable and independently verifiable — the LLM never sums quantities.

**Alternatives considered & trade-offs**
- *n8n vs. LangChain/LangGraph in code:* n8n is faster for an integration-heavy MVP and easier to demo; code gives more control and testability. Plan: build the MVP in n8n; graduate the core logic to backend code if the project is productized.
- *pgvector vs. Pinecone:* for a small MVP catalog, plain LLM matching is enough; at scale, pgvector keeps the vector store inside the same Postgres, avoiding a separate service.
- *LLM doing the math vs. deterministic code:* LLM arithmetic is unreliable and unverifiable; deterministic code is both correct and provable — hence the split above.

---

## 3. MVP Scope

**Included (MVP)**
- One intake channel feeding a structured "requests" table.
- LLM parse: one school message → structured line items `{class, title, publisher, qty}`.
- LLM match: messy title strings → canonical catalog item (with unit price).
- Deterministic consolidation: group by publisher → class → title, sum quantities.
- Output: one order sheet (per publisher) **plus** a paste-ready WhatsApp message.
- Status guard: each request flagged `pending → ordered` so scheduled re-runs don't double-count.
- Routing rule (DECIDE): a requested title with no confident catalog match is routed to an "unmatched — needs manual price/review" line, never guessed.

**Out of scope (v2 / v3)**
- Handwritten / image OCR of school lists (hard; own verification story) — v2.
- WhatsApp Business multi-number onboarding — v2.
- Schools sending orders directly (QR / self-service) — v2.
- Multi-tenant SaaS for other bookstores (multi-tenancy, auth, billing) — v3.
- Full catalog import of thousands of SKUs; GST and per-school discount logic — v2.
- Inventory reorder alerts; textbook edition-change tracking — v3.

**Success metrics**
- Correctness: consolidated quantities match the manual tally to the unit (target: 100% on the proof run).
- Coverage: % of line items auto-matched to catalog vs. routed to manual review.
- Value: time saved per order cycle vs. the manual process.

---

## 4. Risk Assessment

**Technical**
- *LLM misparses messy / multilingual text.* Probability: Medium · Impact: High · Mitigation: human-in-the-loop review of low-confidence matches; surface a confidence score; keep all arithmetic deterministic so a parse error can't corrupt the totals silently.
- *API cost from repeated calls.* Probability: Low–Medium · Impact: Medium · Mitigation: use smaller models for parsing, batch where possible, monitor usage.
- *WhatsApp integration complexity/failure.* Probability: Medium · Impact: Medium · Mitigation: start the MVP on a simpler intake channel; in production, funnel messages through the owner as a single trusted entry point.

**Business**
- *Owner trust / adoption.* Probability: Medium · Impact: High · Mitigation: run the agent in parallel with the manual process first; the review step keeps a human in control until trust is earned.
- *Scope creep.* Probability: High · Impact: High · Mitigation: hard MVP boundary (Section 3); everything else parked in a written v2/v3 backlog.

**Data**
- *Messy / handwritten input quality.* Probability: High · Impact: Medium · Mitigation: OCR deferred to v2; the MVP proves the critical path on structured/seeded input so errors are isolated to one stage.
- *Catalog accuracy / staleness (editions, prices).* Probability: Medium · Impact: High · Mitigation: a catalog editor and versioning; treat catalog data as a first-class operational task.
- *Privacy of school data.* Probability: Low (single shop) · Impact: Medium · Mitigation: tenant isolation once productized (per-store data separation).

---

## 5. Implementation Plan

**Phase 1 — Setup & data**
Define the catalog and requests table schemas; seed a small catalog (~15 titles across 2–3 publishers) and a few structured sample requests across 2–3 schools.

**Phase 2 — Core agent (language)**
Build the LLM parse node (free text → line items) and the LLM match node (title → catalog item + price, with confidence + unmatched routing).

**Phase 3 — Consolidation & output (deterministic + compose)**
Build the deterministic group-and-sum by publisher; add the LLM compose step for the WhatsApp message; write output to sheet; add the `pending → ordered` status guard.

**Phase 4 — Run, verify, extend**
Execute one end-to-end run; verify one publisher's totals against the seeded requests by hand. Then layer on the real intake channel and the review UI.

**Timeline (build week):** [fill in day-by-day allocation]
**Key milestones:** first successful end-to-end run; verified totals; intake channel live.
**Dependencies:** LLM API key; catalog seed data; n8n instance; output destination (Notion/Sheet).

---

## 6. Success Metrics

- **Accuracy:** per-publisher consolidated quantities match the manual tally to the unit.
- **Auto-match rate:** share of line items matched without human intervention.
- **Time saved:** manual order-cycle time vs. agent-assisted time.
- **Trust indicator:** number of runs the owner accepts without correction.

---

## 7. Proof of Learning — _to complete after the thin-slice build_

_Placeholder. Fill in once the workflow has run once:_
- [ ] Workflow export or configuration
- [ ] One execution trace (data at each hop: raw message → parsed rows → matched items → summed totals → final message)
- [ ] One input payload (a sample school request)
- [ ] One output record (the consolidated per-publisher order)

**Justification of the mapping & operational risk** _(to write against the real run):_ why each field maps as it does, and where the operational risk sits (parse/match accuracy vs. the deterministic sum).

---