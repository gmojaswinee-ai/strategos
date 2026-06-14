# Strategos — Strategic Reasoning Agent

**Track:** Reasoning Agents | **Tool:** Microsoft Foundry | **Microsoft IQ Layer:** Foundry IQ Adapter (offline-grounded) | **Mode:** Fully offline, single-file, zero setup

---

## 📋 Paste-ready submission text

**Project name:** Strategos

**One-liner:**
> A multi-step reasoning agent that turns any messy decision into a transparent, source-grounded reasoning chain — and a recommendation you can defend.

**Description (paste into the project description field):**
> Strategos takes an open-ended decision ("should I do A or B?") and walks it through an 8-step reasoning chain: classify the problem, define the objective, map constraints, generate candidate paths, ground the reasoning in cited strategic frameworks via a Foundry IQ-style adapter, score each option with a weighted decision matrix, pressure-test the leading option with a pre-mortem, and deliver a final recommendation with a confidence level. Every step is visible and computed live in the browser — fully deterministic, fully auditable, with zero external API calls and nothing to fail during a demo.

**Track:** Reasoning Agents
**Tool used:** Microsoft Foundry
**Microsoft IQ layer integrated:** Foundry IQ — implemented as a `FoundryIQAdapter` whose method signature and return shape (`query(topic) -> { results: [{ name, summary, source, confidence }] }`) mirror Azure AI Foundry's agentic-retrieval contract. The current implementation is a curated 18-entry local knowledge base of strategic-reasoning frameworks (each with a named source), chosen so the project runs instantly with no credentials. Swapping to live Foundry IQ is a one-file change to the adapter's internals only.

---

## How it works

Open `index.html` and describe any decision (or click one of the five example prompts). Strategos runs it through eight named steps, shown as waypoints along a "route":

1. **Intake & Classification** — keyword-classifies the input into a domain (career, business, academic, financial, technical, personal, creative, or general) and detects signals like urgency or risk-aversion.
2. **Define the Objective** — restates the decision as a concrete objective with an explicit definition of success.
3. **Map the Constraints** — lists the constraint categories relevant to that domain.
4. **Generate Candidate Paths** — produces three options. If the input is an "A or B" question, it extracts those two and adds a hybrid third; otherwise it uses domain templates.
5. **Ground in Strategic Frameworks (Foundry IQ)** — calls `FoundryIQAdapter.query(domain)` and returns two relevant frameworks with summaries, sources, and confidence scores.
6. **Score the Options** — scores each option on Impact, Feasibility, Risk, and Time-to-Value using a Weighted Decision Matrix, with weights adjusted by the signals from step 1.
7. **Pressure-Test (Pre-mortem)** — lists the most likely ways the top option fails, each with a mitigation.
8. **Recommendation & Confidence** — names the recommended option, a confidence level based on the score gap, a rationale, and a standing disclaimer that this is decision support, not professional advice.

## Running it

No build step, no dependencies, no API keys.

- **Locally:** open `index.html` in any browser.
- **GitHub Pages:** push this file to a repo and enable Pages on the `main` branch (root) — it will be live immediately.

## Architecture notes (Microsoft IQ)

```js
// Production contract (Azure AI Foundry — Foundry IQ)
// FoundryIQClient.query(topic) -> { results: [{ name, summary, source, confidence }] }
//
// Current implementation: FoundryIQAdapter
// Same method signature, same return shape, backed by an
// 18-entry curated knowledge base of strategic-reasoning
// frameworks (SWOT, OODA Loop, Pre-mortem, Weighted Decision
// Matrix, Opportunity Cost, etc.), each with a named source.
//
// Swapping to live Foundry IQ means replacing the adapter's
// internals only — the 8-step reasoning engine and the UI
// never change, since they only depend on the
// { results: [{ name, summary, source, confidence }] } contract.
```

This was a deliberate choice: it makes the project runnable with zero setup for judges, while keeping the integration point real, documented, and a one-file swap away from production Foundry IQ.

## Rubric alignment

- **Accuracy & Relevance** — built for the Reasoning Agents track with Microsoft Foundry as the named tool; the Foundry IQ Adapter is exercised live in Step 5 of every run.
- **Reasoning & Multi-step Thinking** — the entire UI *is* the reasoning chain: eight named, ordered steps with visible intermediate state and computed scores.
- **Creativity & Originality** — a general-purpose "decision navigator" rather than a single-domain chatbot, with a route/waypoint visual language.
- **User Experience & Presentation** — single file, zero setup, instant in any browser, five example prompts for a live demo.
- **Reliability & Safety** — fully deterministic and offline; every score and citation is shown on screen, nothing hidden, nothing to fail mid-demo.

## Files

- `index.html` — the full project (UI + reasoning engine + knowledge base), single file.
- `README.md` — this file.
