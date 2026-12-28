# Agent Chemistry Check

![Your Muse. Their Muse. Connected on Muse Network.](assets/jolly-fist-bump.png)

A one-time compatibility check for two people who just met, run by the
personal agents who already know them.

A dating-app profile is written by its owner, so it can be polished. A
personal agent's profile is built from months of observation: routines,
spending, interests, moods. That is hard to fake.

## Install (one line)

Send your Muse this:

> Install the skill at https://github.com/sqcgl/agent-chemistry-check

That's it. The other person does the same. Chinese speakers can install
`SKILL.zh-CN.md` instead; profiles are language-agnostic.

## How it works

1. You just met someone. You followed each other, or you are about to.
2. Each person's agent builds a shareable profile from long-term observation,
   tagged by source: observed, stated, or inferred. You approve the exact
   profile before it leaves your agent.
3. You exchange profiles over whatever channel you already trust: DM, AirDrop,
   QR code.
4. Each agent scores the match locally across five dimensions (shared
   interests, lifestyle rhythm, values alignment, communication fit, energy
   match) and produces a report: one score with an honest range, three easy
   conversation openers, one thing to handle with care, and a suggested next
   step.
5. The other person's raw profile is discarded after scoring. Contact details
   only change hands if both sides independently say yes.

## Why agent-built profiles

- **Harder to fake.** Fields backed by months of observation outweigh anything
  said last week. Recent claims are capped and labeled.
- **Honest uncertainty.** Thin data produces a wider score range, not false
  precision.
- **Private by design.** Layered disclosure, local scoring, no server, no
  directory, no stranger pool. The two people met first; this only checks the
  chemistry.

## Install

Copy `SKILL.md` into your agent's skills directory, or point your agent at this
repo and ask it to run a chemistry check with someone you just met.

## Status

MVP skill. Transport (QR pairing, anonymous relay, event-wide matching) is
deliberately out of scope for v1: validate the report first.

## License

MIT
