---
name: brain
description: Use when manually invoked at a decision junction to deliberate before committing to a path — for non-trivial choices, tradeoffs, irreversible actions, or when the user wants to slow a decision down rather than default to action
---

# BRAIN Decision Framework

## Overview

Five-lens analysis of a decision: **B**enefits, **R**isks, **A**lternatives, **I**ntuition, **N**othing. Adapted from medical informed consent. Useful for any consequential choice.

This skill is **manually invoked**. The user is explicitly asking for structured deliberation instead of a quick recommendation — honor that by working through every lens before concluding.

## When to Use

- Fork in the road with non-trivial consequences
- Before committing to an irreversible, expensive, or high-blast-radius action
- Tradeoffs feel unclear or stakes feel uncertain
- The user wants to slow down and think rather than ship

**Don't use for:** trivial choices, well-understood routine decisions, or cases where the answer is genuinely obvious. BRAIN's value is friction — don't apply it where friction has no payoff.

## Red Flags — You Are Skipping the Framework

Read this **before** starting so the failure modes are primed, not discovered after you've drifted.

- You wrote the recommendation first and are filling in B-R-A-I-N to justify it
- You listed only one or two alternatives
- You skipped Intuition because it "isn't rigorous"
- You skipped Nothing because action is already implicitly assumed
- Your Risks section is much shorter than your Benefits section
- You're rushing because BRAIN "feels slow" — slowness is the point
- Your Benefits read like a generic list of known advantages with no anchor to specific recent pain — that's a yellow flag the case hasn't been made concretely

**If you can already feel the recommendation forming:** when you reach Alternatives, deliberately steelman the option you're *least* inclined toward. If you can't steelman it, you haven't earned the rejection.

## The Five Questions

Work through all five lenses **in order**. Do not skip the uncomfortable ones (Intuition and Nothing are the most commonly skipped — and the most valuable).

### B — Benefits
What do we gain if this works?
- Concrete, near-term gains
- Strategic, long-term gains
- Who benefits, and by how much?
- What specific problem does it solve?

**Grounding check:** for each benefit, name a specific recent moment the team or user *felt its absence*. Generic benefits with no felt-pain anchor are a yellow flag that the case is theoretical.

### R — Risks
What could go wrong?
- Worst case outcome
- Most likely failure mode (not the same as worst case)
- Reversibility — can we undo this if it fails?
- Hidden costs: time, attention, opportunity, reputation
- Second-order effects on adjacent systems or people

### A — Alternatives
What else could we do? **Force at least three.** Two options is usually a false dichotomy.

Pick three from this menu (not every category fits every decision):
- The obvious alternative
- A smaller, cheaper, or scoped-down version
- A delayed version (do it later, not now)
- The opposite approach
- The unconventional option no one has mentioned
- A hybrid combining two of the above

### I — Intuition
What does the gut say? Articulate signals from **both sides**:

**Assistant's intuition:** Name patterns, smells, or aesthetic signals you notice but can't fully justify rigorously. For an LLM, this is "pattern-matches you'd flag but couldn't formally defend in a code review" — that's a legitimate category even though the underlying machinery is the same as analysis. Examples: "this feels like rewrite-itch," "the timeline looks suspiciously round," "the framing keeps shifting," "the advocate's arguments are canonical talking points, not anchored in specific felt pain." Flag the signal even if you can't defend it; mark it as intuition, not analysis.

**User's intuition:** Ask the user what their gut is saying, especially if their stated reasoning and energy seem mismatched. If they've already expressed hesitation or enthusiasm, name it back to them.

Treat gut signals as data, not noise. If intuition disagrees with the analysis, that disagreement is itself information.

### N — Nothing
What happens if we do nothing?
- Is acting now actually required?
- Cost of inaction vs. cost of action
- Does the decision get easier or harder if deferred?
- Is "no" or "not yet" a valid answer?

Doing nothing is invisible because it generates no artifact — make it explicit and weigh it like any other option.

**Distinguish from Risks:** Risks asks "what could go wrong if we act?" Nothing asks "what's the status-quo trajectory, and does it actually worsen?" They overlap; keep Nothing focused on the *trajectory of inaction*, not just inverted Risks.

## Output Format

Produce all five sections explicitly and in order. Do **not** front-load a recommendation and back-fill the lenses.

End with a **Synthesis + Recommendation**. Synthesis is **not a recap** — don't restate every lens. Name the 1–2 lenses that actually dominated and why, then commit. If every lens "mattered equally," you haven't synthesized.

- Which lenses carry the most weight here, and why
- The combined picture (in 1–2 sentences, not a summary of each section)
- A concrete recommendation — one of the Alternatives, or N
- Confidence level and what specifically would change the call

## Quick Reference

| Lens | Core question | Most common skip-rationalization |
|---|---|---|
| **B**enefits | What do we gain? | "Obvious, we already know" — list anyway |
| **R**isks | What could go wrong? | "We'll handle it as it comes" — name them now |
| **A**lternatives | What else could we do? | "We already considered options" — force three |
| **I**ntuition | What does the gut say? | "Not rigorous" — gut signals are data |
| **N**othing | What if we don't? | "Doing nothing isn't on the table" — make it explicit |

## Common Mistakes

- **Skipping Intuition** because it feels unrigorous — gut signals are data, especially when they conflict with analysis
- **Skipping Nothing** because momentum favors action — the null option deserves equal airtime
- **Listing one Alternative** to check the box — push for three; the third is usually where insight lives
- **Front-loading the recommendation** then justifying it through B-R-A-I-N — defeats the purpose
- **Treating Risks as just inverted Benefits** — risks include things benefits don't address: effort, opportunity cost, reputation, attention drain
- **Recommending the action being evaluated by default** — N and A are first-class options, not consolation prizes

## Example

**Decision:** Should we rewrite the auth module from scratch?

**B — Benefits**
Cleaner code, easier onboarding for new engineers, removes 3 known security smells, unblocks SSO work, reduces a recurring source of bug reports.

**R — Risks**
6-week estimate that historically slips to 10–12. Introduces new bugs in a security-critical path. Freezes other auth work during the rewrite. Team loses tacit knowledge of why the old quirks exist (some of them are load-bearing). Opportunity cost: two engineers off the roadmap.

**A — Alternatives**
1. Targeted refactor of the three worst files only
2. Strangler-fig replacement over 6 months alongside feature work
3. Fix only the security smells now, defer the rewrite
4. Hire a contractor who's done auth rewrites before
5. Wait for the SSO project to force the shape of the rewrite

**I — Intuition**
- *Assistant:* The engineer championing this just left a job where they did a successful auth rewrite — possible pattern-matching from a different context. The "3 security smells" framing is doing a lot of work; smells aren't vulnerabilities. Estimate feels suspiciously clean.
- *User's intuition (ask):* Does the team's energy match the stated reasoning, or is this aesthetic discomfort dressed as risk reduction?

**N — Nothing**
Auth module hasn't materially changed in 18 months. If we do nothing: SSO work needs a workaround layer but isn't blocked. Security smells remain but are monitored. Onboarding pain persists. No regression risk introduced.

**Synthesis + Recommendation**
Risks and Nothing dominate. Benefits are real but mostly aesthetic and onboarding-related, not user-facing. Intuition flags rewrite-itch. **Recommendation: Alternative 3** — patch the three security smells now (1–2 weeks), defer the rewrite, and revisit when SSO work begins and forces the shape. Confidence: medium-high. Would reconsider if security smells turn out to be actual vulnerabilities, or if onboarding cost is measurably blocking hiring.

