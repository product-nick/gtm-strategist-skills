---
name: approving-core
description: "Use this skill when the user wants to finalize, approve, lock, sign off, review or revise their Core (the approved ICP, positioning statement and messaging), asks what the current approved version says, or wants to change the Core after a fit check. Core guardrail skill, used after Phase 6: interactive guided workflow for a readiness and consistency check, assembling the Core document with guardrails and review triggers, recording founder approval with versioning, and revising the Core later."
---

# Approving the Core (Core Guardrail Skill)

This skill is an addition in this fork and sits alongside the 12 GTM Strategist phases. Run it once Phase 3 (`validating-customers`) has produced a customer archetype and Phase 6 (`crafting-positioning`) has produced a positioning statement and a messaging house. The goal is one approved document, `core/core.md`, that states who the company is for, how it is positioned, and how it talks, plus the guardrails that say what may change freely and what may not.

> **Principle:** The Core is only useful if it is explicit, approved by a named person, and hard to change by accident. Every later fit check is measured against it.

This skill is the only one allowed to write to `core/`.

---

## Before You Start

1. **Read `my-gtm-context.md`** — Section 12 (Core Approvers) for who can approve. If it is empty, ask who can approve and save the answer there.
2. **Read `outputs/00-session-log.md`**, `core/core.md` and `core/approval-log.md` if they exist.
3. **Confirm who is in the conversation.** Ask for name and role if the log does not say. Only a founder or a named approver can approve. A team member can run Tasks 1–2 to prepare a draft, which then waits for an approver.
4. **Pick the path:**
   - No `core/core.md` yet: run Tasks 1–3 (first approval).
   - `core/core.md` exists and the user wants a change: go to Task 4 (revision).
   - The user only wants to know what the Core says: summarise `core/core.md` with its version and approval date, and stop.

---

## Task 1: Readiness and Consistency Check

**Duration:** 15–20 minutes | **Output:** `outputs/core-readiness-check.md`

**Readiness.** Confirm the three inputs exist, and ask the founder whether each is final enough to approve:

| Input | File | Status |
|-------|------|--------|
| Customer archetype (ICP) | `outputs/03-customer-archetype.md` (older runs: `outputs/03-validated-persona.md`) | |
| Positioning statement, UVP and USPs | `outputs/06-positioning-statement.md`, `outputs/06-uvp-usp.md` | |
| Messaging house | `outputs/06-messaging-house.md` | |

If one is missing or still a draft, name the skill and task that finishes it (`validating-customers` Task 6; `crafting-positioning` Tasks 1–3). The founder may approve a partial Core (for example ICP and positioning, with messaging to follow); record it as version 0.x and list what is missing.

**Consistency.** Read the three documents against each other and report every mismatch:

| Check | Question |
|-------|----------|
| Same customer | Do the positioning "For..." line and the messaging value proposition describe the customer in the archetype? |
| Same problem | Is the problem in the positioning statement the most severe validated pain in the archetype? |
| Same alternatives | Do "Current Solutions & Workarounds" in the archetype match the competitive alternatives in the positioning file? |
| Pillars trace back | Does each messaging pillar map to a unique attribute and its value from positioning, and to a USP? |
| Claims have proof | Does every claim in the positioning statement, UVP and pillars have a proof point and an evidence tag? |
| Vocabulary | Do all three documents use the same terms for the customer, the category and key features? |
| Anti-ICP respected | Does any pitch, tagline or boilerplate speak to the archetype's "Anti-Persona Signals"? |

**Evidence summary.** Count the load-bearing claims by tag and list the `[BELIEF]` and `[UNKNOWN]` items the Core will rest on. Items marked `[HYPOTHESIS — needs validation]` in the archetype count as `[BELIEF]`. The founder approves knowing these.

Fix mismatches in the source files (using the relevant skill's task), with the founder's agreement, before assembling the Core.

---

## Task 2: Assemble the Core Document

**Duration:** 20–30 minutes | **Output:** `core/core.md` with status `PROPOSED`

Assemble from the three source files. Copy decisions and wording; do not rewrite them here. Keep it short enough to read in ten minutes; the detailed files stay in `outputs/` for reference.

The phase outputs don't cover everything the Core needs. Ask the founder for the missing pieces and tag the answers:
- **Qualification signals:** must-haves, strong positive signals and disqualifiers for a lead (start from the archetype's profile and "Anti-Persona Signals").
- **We are / we are not:** three to five lines each.
- **Claims register:** every factual claim in the pillars and UVP, its proof, whether it may be used in public copy, and any required caveat.

Then work with the founder on the two sections that are new: guardrails and review triggers.

**Guardrails.** Ask the founder, for each element, whether changing it would mean "we are a different company" or "we are saying it differently":

- **Invariants** — changing one requires a Core revision and the approver's decision. Typical invariants: the ICP's defining attributes, the anti-ICP, the primary problem, the market category, the key differentiator, the messaging pillars, the claims register.
- **Flex zone** — the team can change these without approval as long as invariants hold. Typical flex items: channels, taglines, examples, campaign themes, supporting proof points, tone adjustments per context.
- **Standing answers** — ask the founder now: what do we do when a prospect outside the ICP wants to buy, and how do we treat existing customers outside the ICP?

Use the founder's answers to place every element. When they hesitate, ask: "If the team changed this without telling you, would you want to know?" Yes means invariant.

**Review triggers.** Agree on the events that should force a Core review, with a number where possible. Examples to adapt:
- A set share of new revenue coming from outside the ICP for two quarters in a row
- Retention or win rate in the ICP falling below an agreed level
- A main alternative copying the key differentiator
- Three or more fit checks pointing to the same stretch
- A scheduled review date (every 6 months is a reasonable default)

```
# Core

Version: [x.y] | Status: PROPOSED / APPROVED | Approved by: [name, role] | Date: | Next scheduled review:

## 1. Who we are for (ICP)
- One-line definition:
- Defining attributes:
- Situation and trigger:
- Top pains:
- Qualification signals: must have / strong positive / disqualifiers

## 2. Who we are not for (anti-ICP)

## 3. Positioning
- Full statement:
- One-liner:
- Market category:
- Main alternatives:
- Key differentiator(s) and proof:
- We are / we are not:

## 4. Messaging
- Value proposition:
- Pillars (headline, proof, objection answered):
- Vocabulary rules (we say / we don't say):
- Claims register (claim, proof, allowed in public, caveat):
- Voice rules:

## 5. Guardrails
### Invariants (change requires a Core revision)
### Flex zone (team can change freely)
### Standing answers
- A prospect outside the ICP wants to buy:
- Existing customers outside the ICP:

## 6. What this Core rests on
| Load-bearing claim | Tag | Source | If wrong, what changes |

## 7. Review triggers

## 8. Source files
[links to the outputs/03 and outputs/06 files and their dates]
```

---

## Task 3: Founder Approval

**Duration:** 15–20 minutes | **Output:** `core/core.md` (APPROVED), `core/approval-log.md`, `core/history/core-v[x.y].md`

1. **Walk through the document** section by section with the approver. For each section ask: "Is this what you want the team to act on?" Edit until yes.
2. **Read back what the approval rests on:** the count of beliefs and unknowns from Task 1, and the open assumptions with their check dates.
3. **Ask for explicit approval.** For example: "Do you approve this as Core version 1.0?" Proceed only on a clear yes from an approver in this conversation. A team member's "looks good" does not count; nor does a yes relayed second-hand. If approval is not given, leave the status as `PROPOSED` and log what is blocking.
4. **On approval:**
   - Set the status to `APPROVED`, fill in version, approver and date, and set the next scheduled review.
   - Copy the file to `core/history/core-v[x.y].md`.
   - Add an entry to `core/approval-log.md`:

```
## v[x.y] — [date]
Approved by: [name, role]
Present: [names]
Type: First approval / Minor revision / Major revision
Summary: [what this version establishes or changes]
Reason: [why, and what evidence]
Rests on: [n] evidence-backed claims, [n] beliefs, [n] unknowns
Follow-ups: [what must be updated elsewhere, by whom]
```

   - Add the line `Approved in Core v[x.y]` at the top of the source files.
5. **Tell the founder how to use it:** share `core/core.md` with the team; anyone can now run `checking-fit` on planned features, segments, pricing or copy, and Phases 7–12 should write from the Core.

---

## Task 4: Revising the Core

**Use when:** a fit check recommends a Core change, a review trigger fires, the scheduled review is due, or the founder wants to change direction.

**Output:** new `core/core.md`, `core/history/core-v[x.y].md`, an entry in `core/approval-log.md`, and `outputs/core-revision-v[x.y].md`

1. **State the proposed change** and where it comes from (fit-check report, trigger, new evidence). Read the relevant fit-check reports in `outputs/fit-checks/`.

2. **Classify it:**

| Type | What changes | Version | Process |
|------|--------------|---------|---------|
| **Minor** | Wording, proof points, flex-zone items, new evidence for an existing claim | x.**y+1** | Approver confirms the edit |
| **Major** | Any invariant: ICP attributes, anti-ICP, problem, category, differentiator, pillars | **x+1**.0 | Re-run the affected phase tasks, then full approval |

3. **For a major revision, challenge it first.** Ask:
   - What evidence supports the change, and how is it tagged?
   - Is this a response to one loud customer, one lost deal or one competitor move?
   - What does the company stop doing or saying if this is approved?
   - Could it be run as a bounded experiment before changing the Core?

   Then re-run the tasks the change touches (for a new ICP attribute: `validating-customers` Tasks 5–6; for a new differentiator or category: `crafting-positioning` Tasks 1–2; for pillars: `crafting-positioning` Task 3) and repeat the consistency check from Task 1.

4. **Write the revision note** (`outputs/core-revision-v[x.y].md`): before and after for each changed element, the reason, the evidence, and a **ripple list** of everything outside the Core that now needs updating (website, sales deck, outreach templates, qualification criteria in the CRM, onboarding, roadmap priorities), with an owner for each.

5. **Get explicit approval** as in Task 3, then update `core/core.md`, snapshot it to `core/history/`, and add the log entry. Never overwrite a history snapshot.

---

## Summary

| Task | Output file | Key deliverable |
|------|-------------|-----------------|
| 1. Readiness and consistency | `outputs/core-readiness-check.md` | Mismatches found and fixed; evidence summary |
| 2. Assemble the Core | `core/core.md` (PROPOSED) | One document with guardrails and review triggers |
| 3. Founder approval | `core/core.md` (APPROVED), `core/approval-log.md`, `core/history/` | Approved, versioned Core |
| 4. Revising the Core | new version in `core/`, `outputs/core-revision-v[x.y].md` | Classified, challenged, approved revision with a ripple list |

### What comes next

**`checking-fit`** is now available to the whole team. Any planned feature, new target segment, pricing change or piece of copy can be checked against the approved Core. Update `outputs/00-session-log.md` before ending the session.

---

## Go Deeper

- **Richard Rumelt, *Good Strategy Bad Strategy*** — why a strategy has to say what the company will not do.
- **April Dunford, *Obviously Awesome*** — on checking positioning regularly and revisiting it when the market, the product or the competition shifts.
- **Phases 7–12 of this repo** — turn the approved Core into launch assets, channels and a sales motion.

---

*Core guardrail skill added in this fork. It is not part of the original GTM Strategist methodology by Maja Voje (https://gtmstrategist.com).*
