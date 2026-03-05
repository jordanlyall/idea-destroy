# idea-destroy

A Claude Code skill for adversarial pressure-testing ideas before you commit to them.

Not a wrecking ball on everything. A wrecking ball on weak ideas, surgical precision on strong ones.

## What it does

Drop an idea into Claude Code and it runs a structured attack:

1. **Surface Scan** — what's working (if anything), then the top problems
2. **Deep Attack** — assumption hunt, worst-case path, competition check, resource reality, second-order effects
3. **Socratic Pressure** — 3 questions you can't comfortably answer right now
4. **Verdict** — COLLAPSE / WOUNDED / PROMISING / BATTLE-READY

The attack intensity calibrates to the idea's quality. Weak ideas get all five angles. Strong ideas get precision strikes on specific vulnerabilities only.

## Why use it

Most idea feedback is either too soft (friends being kind) or too generic ("have you thought about competition?"). This skill applies structured, calibrated pressure before you sink time and money into something.

Use it before a pitch, before building a PoC, or any time an idea feels suspiciously clean.

> Distinct from pre-mortem: Pre-mortem asks "how does this fail after we commit?" Idea destroy asks "should we commit at all?"

## Installation

1. Copy `SKILL.md` into your Claude Code skills directory:

```bash
mkdir -p ~/.claude/skills/idea-destroy
cp SKILL.md ~/.claude/skills/idea-destroy/SKILL.md
```

2. In Claude Code, trigger it with:

```
destroy this idea: [your idea]
```

Or: "stress test this", "poke holes in", "what am I missing about X"

## Defense Protocol

Push back with evidence and the verdict updates. Push back with ego and it holds position. The skill tracks what's been successfully defended so it doesn't re-attack resolved points.
