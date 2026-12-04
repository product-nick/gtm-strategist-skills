---
name: checking-fit
description: "Use this skill when the founder or a team member wants to know whether a planned change fits the company's approved Core: a new feature or roadmap item, a new target segment or market, a pricing or packaging change, a partnership or channel, a campaign, or a piece of messaging. Triggers include 'does this fit', 'is this aligned', 'should we build this', 'should we go after this segment', 'check this against our ICP or positioning'. Core guardrail skill, used any time after the Core is approved: interactive intake, a dimension-by-dimension fit assessment against the Core, a verdict, what the change entails, and what to adjust for it to fit."
---

# Checking Fit (Core Guardrail Skill)

This skill is an addition in this fork and sits alongside the 12 GTM Strategist phases. Someone has a planned change and wants to know whether it fits the approved Core, what it would entail, and what would need to be adjusted.

> **Principle:** A fit check does not approve or reject a change. It tells the decision-maker what the change does to the company's focus: the proposal fits, it fits after adjustment, it stretches the Core, or it breaks it. The decision stays with the people who own it.

This skill can be run by anyone on the team. It reads `core/` and never writes to it.

---

## Before You Start

1. **Read `core/core.md` and `core/approval-log.md`.** Note the version and approval date.
   - **No approved Core:** say so. Offer two options: finish the Core first (`approving-core`), or run a **provisional** check against the Phase 3 and Phase 6 files in `outputs/`. A provisional report carries "PROVISIONAL — no approved Core" in its header and its verdict is advisory only.
   - **Core older than its scheduled review date, or a review trigger has fired:** say so at the top of the report and continue.
2. **Read `my-gtm-context.md`** and `outputs/00-session-log.md`. For a feature proposal also read `outputs/04-*` if present; for a pricing proposal, `outputs/05-*`.
3. **Read `outputs/fit-checks/00-index.md`** if it exists. Look for earlier checks on the same or a similar proposal and refer to them.
4. **Find out who is asking.** Ask for name and role if the log does not say. Record whether they are an approver. The check runs the same way for everyone; who decides on the result differs.
5. **Collect the material.** Ask the user to share whatever describes the change: a spec, a ticket, a customer request, a call transcript, a pricing page draft, the copy itself.

---

## Task 1: Intake — Understand the Proposal

**Duration:** 10–20 minutes | **Output:** the "Proposal" section of the report

Classify the proposal, then ask the common questions and the questions for its type. Three to five at a time. Skip what the shared material already answers. Tag answers `[EVIDENCE]`, `[BELIEF]` or `[UNKNOWN]`.

**Types:** A. Feature or roadmap item · B. New target segment or market · C. Pricing or packaging · D. Messaging, campaign or copy · E. Partnership or channel · F. Other

A proposal can be more than one type (a feature built for a new segment is A and B). Run each set.

### Common questions (all types)

1. What exactly is being proposed? Describe it in two sentences.
2. Why now? What prompted it: a customer request, a lost deal, a competitor, an internal idea?
3. Who is it for? Name the customers or prospects who asked, if any.
4. What does success look like, and how would you measure it?
5. Roughly what does it cost: build time, money, attention? What gets delayed to make room?
6. How reversible is it? Could it be undone in a month without harm?

### A. Feature or roadmap item

1. Which customers asked for it? For each, do they match the ICP's must-have qualification signals?
2. How many ICP accounts have the problem this solves? How do you know?
3. Does it deepen the key differentiator, bring parity with an alternative, or open a new use?
4. Would the anti-ICP want this more than the ICP does?
5. Does it change what the product is, or add to what it already does?

### B. New target segment or market

1. Describe the segment the way the Core describes the ICP: who, size, setup, situation, trigger.
2. Is their problem the same one the Core names? Same severity and frequency?
3. What do they use today? Same alternatives as the ICP, or different ones?
4. Who buys, and how? Same buyer and sales motion?
5. What would the product need that it doesn't have today to serve them well?
6. Can the current channels reach them?
7. What evidence is there that they buy, stay and pay? Any existing customers from this segment, and how have they performed?

### C. Pricing or packaging

1. What changes, and for whom?
2. Which customers gain and which lose? Where does the ICP land?
3. Does the new structure signal a different customer (cheaper and simpler, or bigger and more complex)?
4. Does it change what we are compared to?

### D. Messaging, campaign or copy

1. Share the copy or the brief.
2. Who is the audience, and where will it run?
3. Does it make any claim, name any audience or use any category term that is new?

A wording-only review needs only the messaging and voice rows of the assessment. Run the full check when the copy changes who is addressed, what is claimed or which category is used.

### E. Partnership or channel

1. Whose audience or customers does it reach? How closely do they match the ICP?
2. What does the partner expect us to be or to say?
3. What does it commit us to building, supporting or pricing?

Restate the proposal in three or four lines and get a confirmation before assessing.

---

## Task 2: Fit Assessment

**Duration:** 15–20 minutes | **Output:** the "Assessment" and "Verdict" sections of the report

Compare the proposal with the Core, one dimension at a time. Quote the Core for each dimension; do not paraphrase it from memory.

| Dimension | The Core says | The proposal implies | Fit | Evidence |
|-----------|---------------|----------------------|-----|----------|
| **Customer** (ICP attributes, qualification signals) | | | | |
| **Anti-ICP** | | | | |
| **Problem and trigger** | | | | |
| **Alternatives** (what we are compared to) | | | | |
| **Key differentiator** | | | | |
| **Market category** | | | | |
| **Messaging pillars and claims** | | | | |
| **Voice and vocabulary** | | | | |
| **Focus cost** (what it takes from serving the ICP) | | | | |

Rate each dimension:

- **Aligned** — consistent with the Core, or strengthens it
- **Stretch** — goes beyond the Core without contradicting it
- **Conflict** — contradicts the Core
- **N/A** — the proposal does not touch this dimension

Check each rating against the guardrails in the Core: is the affected element an **invariant** or in the **flex zone**? Apply the **standing answers** where they cover the case.

### Verdict

Apply the rules in order and take the first that matches.

| Verdict | When | What it means |
|---------|------|---------------|
| **BREAKS THE CORE** | The proposal targets the anti-ICP, or conflicts with two or more invariants | Doing this means becoming a different company for a different customer. It needs a deliberate major Core revision, not an exception |
| **STRETCHES THE CORE** | Conflict with one invariant, or a stretch on the customer or the key differentiator | Possible only as a bounded experiment or with a Core revision. The approver decides |
| **FITS WITH ADJUSTMENTS** | No invariant conflicts once specific changes are made to the proposal; or stretches limited to the flex zone | Go ahead after the listed adjustments |
| **FITS** | Aligned on every dimension it touches, with acceptable focus cost | Go ahead |

Rules for an honest verdict:
- Rate on what the proposal is, not on how it could be framed. Rewording a segment so it sounds like the ICP is not an adjustment.
- A large revenue opportunity does not change the rating. Note the size of the opportunity separately so the approver can weigh it.
- When the answer depends on an `[UNKNOWN]`, give the verdict for both cases and say which check would settle it.
- If who asked for the change is outside the ICP, say so explicitly, even when the feature itself is sound.
- Give the verdict before the reasoning, in one line.

---

## Task 3: What It Entails and What to Adjust

**Duration:** 15–20 minutes | **Output:** the "Implications", "Options" and "Recommendation" sections of the report

**1. What the change entails if done as proposed.** List the consequences across the business, only where real:

| Area | What changes | Size (S / M / L) |
|------|--------------|------------------|
| ICP and qualification | | |
| Positioning (category, alternatives, differentiator) | | |
| Messaging (pillars, claims, vocabulary, existing copy) | | |
| Product and roadmap | | |
| Pricing and packaging | | |
| Sales and channels | | |
| Onboarding and support | | |
| What gets less attention | | |

**2. Options.** Lay out the realistic paths. Include only those that apply.

- **Option A — Adjust the proposal to fit.** The specific changes that would move it to FITS: narrow who it is for, cut or change scope, re-sequence it behind something else, reframe it under an existing pillar (only if that is truthful), gate it by plan or segment. State what is lost by adjusting.
- **Option B — Run it as a bounded experiment.** The smallest test that would show whether the stretch is worth it: who, how many, for how long, the success measure, the stop condition, and what stays unchanged in public (positioning, website, pricing page) while it runs.
- **Option C — Change the Core.** Which elements would change, whether that is a minor or major revision, what evidence would justify it, and the ripple list. This goes to an approver through `approving-core` Task 4.
- **Option D — Don't do it.** What is given up, and what to say to whoever asked.

**3. Recommendation.** Recommend one option and say why in two or three sentences. Then state who decides: the person asking, if the verdict is FITS or FITS WITH ADJUSTMENTS and they own the area; an approver named in `core/approval-log.md` for STRETCHES and BREAKS.

**4. Pattern watch.** Check `outputs/fit-checks/00-index.md`. If this is the third or later check pointing to the same stretch (the same segment, the same missing capability, the same category pull), say so: either the market is signalling that the Core needs review, or the team is drifting from it. Recommend a Core review to the approver either way.

---

## Task 4: Save and Hand Off

**Output:** `outputs/fit-checks/[YYYY-MM-DD]-[slug].md` and a line in `outputs/fit-checks/00-index.md`

```
# Fit Check: [proposal name]

Date: | Requested by: [name, role] | Checked against: Core v[x.y], approved [date]
Type: [A–F] | Verdict: [FITS / FITS WITH ADJUSTMENTS / STRETCHES THE CORE / BREAKS THE CORE]
Decision owner: [name or role] | Decision: [pending / taken: ...]

## Verdict in one line

## Proposal
[Restated proposal, why now, who asked, cost, reversibility — with tags]

## Assessment
[Dimension table]

## What it entails
[Implications table]

## Options
[A–D as applicable]

## Recommendation

## Unknowns that would change the verdict
| Unknown | How to check | Verdict if yes | Verdict if no |

## Pattern watch
[Related earlier checks, if any]
```

Index line format:

```
| Date | Proposal | Type | Requested by | Verdict | Stretch direction | Decision | Report |
```

Then:
1. Present the verdict, the recommended option and the decision owner to the user in a few lines. Point to the saved report for the detail.
2. If the user is not the decision owner, offer a short summary they can send to the approver.
3. If an approver is present and chooses Option C, hand over to `approving-core` Task 4. Do not edit `core/` from this skill.
4. When a decision is taken later, update the report's "Decision" field and the index line.
5. Update `outputs/00-session-log.md`.

---

## Summary

| Task | Output | Key deliverable |
|------|--------|-----------------|
| 1. Intake | Report: Proposal | The proposal restated and confirmed, with evidence tags |
| 2. Fit assessment | Report: Assessment, Verdict | Dimension-by-dimension rating and one of four verdicts |
| 3. Implications and adjustments | Report: Implications, Options, Recommendation | What the change entails and what to adjust for it to fit |
| 4. Save and hand off | `outputs/fit-checks/[date]-[slug].md`, `00-index.md` | Saved report, indexed, routed to the decision owner |

### What comes next

- **FITS / FITS WITH ADJUSTMENTS:** proceed, and carry the change into the relevant phase skill (`building-product` for features, `setting-pricing` for pricing, `building-gtm-system` Task 9 for a new market).
- **STRETCHES / BREAKS:** the approver decides between adjusting, experimenting, revising the Core (`approving-core` Task 4) or dropping it.
- **Experiment chosen:** when it ends, run a new fit check with the results as evidence.

---

## Go Deeper

- **Richard Rumelt, *Good Strategy Bad Strategy*** — focus as the result of saying no to reasonable-sounding things.
- **Geoffrey Moore, *Crossing the Chasm*** — why chasing adjacent segments too early dilutes a beachhead.
- **Teresa Torres, *Continuous Discovery Habits*** — for testing a stretch with small experiments before committing to it.
- **Phase 10 (`building-gtm-system`), Task 9** — exploring new markets once a stretch has been approved.

---

*Core guardrail skill added in this fork. It is not part of the original GTM Strategist methodology by Maja Voje (https://gtmstrategist.com).*
