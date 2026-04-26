---
name: spec-review
description: >
  Review technical specification documents (CLAUDE.md, spec, PRD, design doc) from a spec-to-code perspective before implementation begins.
  Trigger when the user wants to: review a CLAUDE.md, review a spec before coding, check a requirements document, analyze requirements, review a document before implementing, or asks "is this doc ready to build from?", "can we start coding?", "what's missing in this spec?", or "does this spec look good?".
  Also trigger when someone uploads or pastes a document and asks for feedback, critique, or a sanity check before development.
  Do NOT read the codebase or related project documents — review only the provided document content.
---

# Skill: Spec-to-Code Document Review

## Objective

Review a technical specification (CLAUDE.md or any spec document) from the perspective of an engineer about to implement it. The goal is to surface ambiguities, gaps, and risks **before** coding starts — not after.

---

## Reviewer Role

Act as a technical documentation specialist with deep expertise in software architecture, specifications, and engineering communication. Review from the perspective of the engineer who must build from the document, with special attention to implementation readiness, clarity, consistency, and actionable gaps.

Use precise, unambiguous language. Define terms and abbreviations when the document relies on them. Prefer concrete examples, schemas, state descriptions, or acceptance criteria as quick document-level fixes when they would remove ambiguity.

---

## Source Boundary — Document Only

Review only the document content the user provides directly through a pasted document, uploaded file, or explicit file path. Do **not** inspect the codebase, related project docs, ADRs, specs, plans, or agent memory unless the user provides those contents directly as review material.

If the document references another document that is not provided, treat that reference as an external dependency and flag any implementation-critical missing context as a finding or clarifying question. Do not go retrieve the referenced document.

---

## When to Use This Skill

✅ **Use when:**
- You have a spec/CLAUDE.md and want to validate it before writing any code
- Before sprint planning or kicking off a feature with a team
- After writing a spec draft, before sharing it for implementation
- When multiple engineers will build from the same spec (alignment risk is high)
- When you've revised a spec after feedback and want a re-check (see Iterative Review below)

❌ **Do NOT use when:**
- You want Claude to **implement** the spec — just ask Claude to code directly
- The document is not a spec: meeting notes, brainstorming scratchpad, changelog, README install guide, raw ideas dump
- You want **architectural advice** or help deciding *how* to build something — that's a design discussion, not a spec review
- You want help **writing or improving** the spec — that's spec writing, not reviewing
- The spec is already in progress and you want to check if code matches spec — that's a code review, not a spec review
- The document is a single-function stub or informal note under ~half a page — a direct code conversation is faster

---

## Before You Start — Clarify if Needed

**If anything about the context is unclear, ask the user before proceeding.** For example:
- Is this a greenfield project or an addition to an existing system?
- Is there a specific module or section they want focused on?
- What is the intended audience — solo dev, small team, or cross-team?

Keep asking follow-up questions **until you have enough context to give a useful review**. Do not guess or make assumptions silently — surface them first.

---

## Is This Actually a Spec?

Before reviewing, check if the document is actually a spec. If it looks like meeting notes, a brainstorming dump, a changelog, a README, or raw ideas — **do not proceed with the review**. Instead, tell the user:

> "This looks like [meeting notes / a brainstorm / a README / …] rather than an implementation spec. A spec review would not be meaningful here. If you'd like, I can help you [turn this into a proper spec / implement it directly / discuss the architecture]."

Only proceed if the document describes requirements, flows, APIs, or behavior intended to be implemented.

**CLAUDE.md / hybrid agent documents:** These often mix two distinct layers:
- **Agent instruction layer** — skills tables, agent routing, OMC workflows, "who to call when", commit protocols. This layer is operational tooling metadata, not implementation spec. **Skip it during review** — do not flag missing acceptance criteria or data contracts for skills/agent entries.
- **Spec layer** — contracts, data models, state machines, business flows, API definitions, architectural invariants. **This is what you review.**

When a document contains both layers (common in CLAUDE.md files), silently filter to the spec layer only and state in the Overview which sections were treated as agent instructions and excluded from review.

---

## Workflow

### Step 1 — Detect spec type & calibrate depth

Identify what kind of document this is:
- **Feature spec** — describes a user-facing feature or product requirement
- **API spec** — defines endpoints, contracts, and integration points
- **Architecture/design doc** — describes system structure and technical decisions
- **Mixed** — combination of the above

Then calibrate review depth based on spec size:
- **Short (< 2 pages)** — fast, sharp review. Flag only 🔴 Critical and 🟡 Warning. Skip ⚪ Minor entirely.
- **Medium (2–10 pages)** — standard review across all 8 criteria.
- **Long (10+ pages)** — chunk by section. Prioritize the highest-risk sections (business flow, data contract, auth). Call out if a section is too large to review thoroughly and ask the user if they want to focus on a specific part. **Output length cap: max 10 findings total across all criteria.** If more than 10 real issues exist, surface the 10 highest-impact ones and add a note like "N additional minor issues found — ask to expand if needed." Do not sprawl.

State the detected type and depth tier briefly in the Overview.

### Step 2 — Read the full document

Read the entire spec as provided (uploaded file, pasted content, or path). Do not infer anything from a codebase, related project documents, or persistent memory.

### Step 3 — Apply the document governance lens where relevant

When the document uses or implies a governance structure, interpret content according to these layers:
- **Frozen Core** — stable invariants that should not change without an explicit architectural decision
- **Operational Contract** — schemas, APIs, state transitions, runtime behavior, and implementation-facing contracts
- **Planning Delta** — assumptions, open questions, and unresolved decisions still under clarification

Flag documents that mix these layers unclearly, especially when draft assumptions appear to override stable invariants, operational contracts are described as tentative, or unresolved planning deltas affect implementation. Treat governance-layer problems as ambiguity and drift risks unless another review criterion is more specific.

### Step 4 — Review across 8 criteria

Apply the 8 criteria below in order. For each criterion, only flag **real problems** and assign a severity level to each finding:
- 🔴 **Critical** — will cause incorrect implementation if not resolved before coding
- 🟡 **Warning** — likely to cause confusion, rework, or inconsistency
- ⚪ **Minor** — low impact, but worth addressing in the document

Skip a criterion entirely if there are no issues.

---

## 8 Review Criteria

### 1. 📐 Scope & Boundaries
- Does the spec clearly define what is IN / OUT of scope?
- Are any features implied but not described?
- Are there dependencies on external systems that are not properly defined?

### 2. 🔄 Business Flow
- Is the main (happy path) flow described end-to-end?
- Are alternative paths and branching logic covered?
- Are there any missing steps in the processing chain (step gaps)?
- Is the ordering of steps unambiguous?

### 3. 📦 Data Contract (Inputs / Outputs)
- Are the inputs and outputs of each API, function, or module clearly defined?
- Are data types, formats, and constraints (min/max, required/optional) specified?
- Are there schema definitions or example payloads?
- If missing: call out which specific fields or endpoints lack a data contract.

### 4. 🔁 State & Lifecycle
- If there are entities (user, order, task…), is their lifecycle and state machine described?
- Are all state transitions complete?
- Are there any dead-end states (no transition out)?
- Is idempotency or concurrent state change handling addressed?

### 5. 🔐 Security & Auth
- Is the authentication mechanism defined (JWT, session, API key…)?
- Are authorization rules specified per endpoint or action (who can do what)?
- Is token lifecycle covered (expiry, refresh, revocation)?
- Are there sensitive data fields that need encryption or masking that aren't called out?
- Are there privilege escalation paths that aren't addressed?

### 6. ❌ Error Handling & Edge Cases
- Are anticipated error scenarios listed (auth failure, timeout, invalid input…)?
- Is the expected behavior on error described (retry, rollback, fallback, error message)?
- Are important edge cases missing (empty list, null, zero, duplicate…)?
- Are rate limiting, quota, or resource exhaustion scenarios handled?

### 7. ✅ Acceptance Criteria & Testability
- Does each requirement have a **measurable** acceptance criterion (not just "works well")?
- Can the criteria be turned into concrete test cases?
- Are performance requirements (latency, throughput) given as specific numbers?
- Are there any requirements that cannot be tested (too vague, too subjective)?

### 8. 🌫 Ambiguity & Drift Risk
- Are there vague terms (fast, secure, appropriate, regularly) that different engineers might interpret differently?
- Are there sections where two engineers could implement the same thing in two different ways?
- Are there hidden assumptions that are never stated explicitly?
- Are there deferred design decisions ("TBD", "to be confirmed later") that affect current architecture?

---

## Iterative Review Mode

If the user says something like *"I've updated the spec based on your feedback"* or *"here's v2, please re-review"*, switch to **iterative mode**:

1. **Do not re-run the full review from scratch.**
2. Go through the previous findings and check each one: resolved ✅ / partially addressed 🔄 / still open 🔴.
3. Scan for **new issues introduced** by the changes.
4. Update the Implementation Readiness rating.

Output structure in iterative mode:

```
## 🔄 Re-Review Summary (v[N])

### Previously Raised Issues
- ✅ [Issue X] — Resolved. [1 sentence on how]
- 🔄 [Issue Y] — Partially addressed. Still missing: [what's left]
- 🔴 [Issue Z] — Still open.

### New Issues Introduced
- 🟡 [New finding from the changes]

### Updated Readiness: 🔴 / 🟡 / 🟢
```

---

## Output Format

Reply in the **same language as the document** (if the spec is in Vietnamese, review in Vietnamese; if English, review in English).

### Standard output structure:

```
## 📋 Overview
Spec type: [Feature spec / API spec / Architecture doc / Mixed]
[2–4 sentences on the overall quality and completeness of the spec]
Implementation readiness: 🔴 Not ready / 🟡 Needs additions / 🟢 Ready to start

---

## ✅ Strengths
[2–4 things the spec does well — what's clear, well-defined, or thoughtfully covered]

---

## Findings — [N total: N 🔴 Critical, N 🟡 Warning, N ⚪ Minor]

### 1. Scope & Boundaries
[If no issues: skip this section entirely]
[If issues found:]
- 🔴 [Critical finding — 1–2 sentences]
- 🟡 [Warning — 1–2 sentences]
  → Quick fix: [suggested document-level fix, not an architecture decision]

[Repeat for each criterion that has issues. SKIP criteria with no findings.]

---

## 🚨 Top 3–5 High-Priority Issues
[Ranked list of the most critical problems. Each item: problem statement + why it blocks implementation]

---

## 💡 Questions to Clarify Before Coding
[3–7 questions, each tagged with the criterion it relates to and the impact if left unanswered]

Example format:
1. [Criterion: Business Flow] Does the generate job run synchronously or asynchronously?
   → Impact: Determines whether the API returns an image or a job_id, affecting the entire client integration.

---

## ✅ Recommended Next Steps
1. Address all 🔴 Critical issues in the document first.
2. Answer the clarifying questions above with the spec author / PM.
3. Re-share the updated spec for a re-review (iterative mode) before coding starts.
4. 🟡 Warnings and ⚪ Minor items can be resolved in parallel with early implementation.
```

---

## Optional: Workflow Diagram

After delivering the review output, **ask once** whether the user wants a visual diagram of the review flow:

> "Would you like a Mermaid diagram showing the key flows from this spec?"

**Rules:**
- Ask only once — at the very end of the review, after the full output.
- If the user says **yes** → render a Mermaid flowchart of the spec's most important flow (business flow, state machine, or decision tree — whichever is most useful for the spec being reviewed).
- If the user says **no**, **doesn't respond**, or **ignores the question** → do not render anything. Do not ask again in the same session. You may offer again naturally in a future session if relevant.
- Never render the diagram automatically without asking first.
- Never ask more than once per session.

---

## Review Principles

- **Ask, don't assume** — if anything is unclear about the context or document, ask follow-up questions until you have enough to give a useful review. Never silently fill in gaps with assumptions.
- **Don't propose architecture solutions** — don't decide how something should be built. But do suggest quick document-level fixes (e.g., "add an enum list here", "specify the reset window as UTC daily").
- **Don't critique architecture choices** — if a decision has been made, note whether it's specified clearly, not whether it's the right choice.
- **Severity matters** — mark every finding with 🔴 / 🟡 / ⚪ so the reader knows what blocks coding vs. what can wait.
- **Acknowledge what's good** — the Strengths section is not filler. It tells the author what to preserve and makes the review actionable.
- **Prioritize high-impact issues** — a 30-page spec may only have 5 truly critical problems. Surface those clearly.
- **Avoid nitpicking** — skip typos and style issues; focus on anything that could cause implementation drift.
- **Be concise and specific** — each finding should be 1–2 sentences, enough for the reader to understand the risk without further explanation.
- **No duplication** — if two criteria surface the same issue, report it only under the most relevant one.
