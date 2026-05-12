# brain — a Claude Code skill for deliberate decisions

A manually invoked skill that walks Claude through a structured, five-lens analysis before committing to a path:

- **B**enefits — what do we gain if this works?
- **R**isks — what could go wrong?
- **A**lternatives — what else could we do? (force at least three)
- **I**ntuition — what does the gut say? (both the model's and the user's)
- **N**othing — what happens if we don't act?

Useful when you want Claude to slow a decision down instead of defaulting to action — irreversible changes, fork-in-the-road choices, anything where the answer isn't obvious.

## Origin

BRAIN is a decision-making framework used in obstetric and midwifery care: patients use it to weigh whether to accept a proposed medical intervention. This skill adapts it for software and product decisions, with one notable addition — explicit guidance on how an LLM should treat its own intuition (pattern-matches it would flag but couldn't fully defend in a code review).

## Install

Clone into your user-level skills directory:

```bash
git clone https://github.com/parsaghaffari/brain-skill ~/.claude/skills/brain
```

Or add it to a project:

```bash
git clone https://github.com/parsaghaffari/brain-skill .claude/skills/brain
```

## Use

Invoke explicitly when you want Claude to deliberate:

```
/brain should we rewrite the auth module?
```

Claude works through all five lenses in order, asks for your intuition during the **I** step, then commits to a recommendation with a confidence level and the specific conditions that would change the call.

See [SKILL.md](./SKILL.md) for the full framework, the red-flags-you're-skipping checklist, and a worked example.

## When *not* to use

Trivial choices, well-understood routine decisions, or cases where the answer is genuinely obvious. The value of BRAIN is friction — don't apply it where friction has no payoff.

## License

MIT — see [LICENSE](./LICENSE).
