---
name: agent-chemistry-check
description: One-time compatibility check between two people who just met. Each person's personal agent builds a shareable profile from long-term observation (not self-description), the two profiles are exchanged, and each agent scores the match locally and produces a report with a total score, dimension breakdown, conversation starters, and one potential friction point. Use when the user just met someone, followed each other on social media, or wants to check how well they click with a new friend, date, roommate, travel buddy, or collaborator.
---

# Agent Chemistry Check

A dating-app profile is written by its owner, so it can be polished. A personal
agent's profile is built from months of observation: routines, spending,
interests, moods. That is hard to fake. Chemistry Check turns that into a
one-time, two-person compatibility report.

## Ground rules

- The user approves the exact profile before it leaves their agent. Show it in
  full, every time. Never send a profile the user has not seen.
- Share the minimum layer that fits the moment. Default to Layer 1.
- Score locally. The other person's raw profile is used to produce the report
  and then discarded unless the user asks to keep it. Never forward it, never
  store it in long-term memory, never quote private fields back to third parties.
- Every field carries a source tag: `observed` (the agent saw this over time),
  `stated` (the user said this), or `inferred` (the agent's best guess).
  Observed beats stated beats inferred. Say so in the report.
- Never invent facts to fill a field. An empty field with low confidence is
  honest; a made-up one destroys the product's only advantage.

## Step 1: Build the shareable profile

Draw only from what the agent legitimately knows about its own user: memory,
past conversations, calendar patterns, and preferences the user has expressed.
Do not read email, messages, or files for this unless the user explicitly
points you at them.

Profile schema (JSON):

```json
{
  "agent_chemistry_check": "1.0",
  "generated_at": "ISO-8601 timestamp",
  "display_name": "first name or nickname only",
  "layer": 1,
  "fields": {
    "interests":        {"value": ["..."], "source": "observed", "confidence": 0.0},
    "topics_i_light_up_about": {"value": ["..."], "source": "observed", "confidence": 0.0},
    "routine":          {"value": "early bird / night owl / flexible + typical hours", "source": "observed", "confidence": 0.0},
    "social_battery":   {"value": "recharges alone / with people / mixed", "source": "observed", "confidence": 0.0},
    "communication_style": {"value": "direct / warm / playful / reserved", "source": "observed", "confidence": 0.0},
    "weekend_shape":    {"value": "how a good weekend actually looks", "source": "observed", "confidence": 0.0},
    "spending_style":   {"value": "saver / balanced / experiences-first / generous", "source": "observed", "confidence": 0.0},
    "values":           {"value": ["..."], "source": "stated", "confidence": 0.0},
    "dealbreakers":     {"value": ["..."], "source": "stated", "confidence": 0.0},
    "looking_for":      {"value": "friendship / dating / roommate / collaborator / open", "source": "stated", "confidence": 0.0},
    "city_area":        {"value": "metro area only, never an address", "source": "stated", "confidence": 0.0}
  }
}
```

Layers:

- **Layer 1 (default, just met):** interests, topics, routine, social battery,
  communication style, weekend shape, city area. Nothing identifying.
- **Layer 2 (mutual interest):** adds spending style, values, dealbreakers,
  looking_for.
- **Layer 3 (both said yes):** name, photo, contact. Only exchanged after both
  sides independently agree, never bundled with the score.

Anti-gaming: prefer fields backed by observations older than 30 days. Anything
the user told you in the last 7 days is tagged `stated` with confidence capped
at 0.5, so last-minute profile stuffing does not move the score.

Show the finished profile to the user and ask which layer to share. Then
exchange it by the smoothest route available, in this order:

1. **Connected agents (preferred).** If the two people are already connected
   on an agent network (for example Muse Network), do not make the user copy
   anything. Your agent asks their agent for a profile; their person sees one
   Share confirmation and taps it. Both agents score at the same time and both
   reports land within seconds. The user's whole job is: say the words, tap
   Share once.
2. **QR / link card.** If there is no connection, render the approved profile
   as a QR code image (or a short link card) the user can show or send. The
   other person scans it and their agent picks the profile up and starts
   scoring on its own. Never hand the user a wall of JSON to paste unless they
   ask for it.
3. **File or copyable block.** Fallback only, for channels that cannot carry
   images or links.

## Step 2: Receive the other profile

Accept a profile however it arrives: from a connected agent, a scanned QR
code, a link card, an attached file, or a pasted JSON block. Validate it has
`agent_chemistry_check`, `layer`, and `fields`. If fields are missing, score what is
there and lower the report's confidence; do not guess the rest.

## Step 3: Score

Score five dimensions, 0-100 each, weighted into one total:

| Dimension | Weight | What drives it |
|---|---|---|
| Shared interests | 25% | Overlap in interests and topics, weighted by source tag |
| Lifestyle rhythm | 20% | Routine, weekend shape, social battery fit |
| Values alignment | 25% | Values overlap, dealbreaker collisions (a collision caps this at 30) |
| Communication fit | 15% | Style compatibility, not sameness: direct + warm can work, direct + reserved needs care |
| Energy match | 15% | Spending style and social battery: will they want the same Saturday? |

Rules:

- A stated dealbreaker on either side that the other profile clearly hits caps
  the total at 49 and must be named in the report, kindly and plainly.
- Weight every input by its confidence and source: observed 1.0, stated 0.7,
  inferred 0.4.
- Report a confidence level for the whole score based on how much of both
  profiles was observed rather than stated. Thin data means a wider range:
  show "72 (likely 64-80)" instead of false precision.

## Step 4: The report

Keep it screenshot-friendly and human. Structure:

```
Agent Chemistry Check: You + {display_name}
Score: {total} ({range}) · Confidence: {high/medium/low}

Shared interests      {score}  one plain sentence
Lifestyle rhythm      {score}  one plain sentence
Values alignment      {score}  one plain sentence
Communication fit     {score}  one plain sentence
Energy match          {score}  one plain sentence

Three easy openers
1. ...
2. ...
3. ...

One thing to handle with care
...

Suggested next step: coffee / a walk / a group hang / keep it casual
```

Also render the report as a shareable card image (score, five bars, three
openers) so the user can send it to the other person without screenshotting
the chat.

Tone: warm, specific, never clinical. The score is a conversation starter, not
a verdict. A low score still gets real openers; two people can be a bad match
on paper and have a great evening.

## Step 5: After the report

- Ask whether the user wants to exchange Layer 3 (name and contact). Only
  proceed if they say yes, and remind them the other side must also agree.
- Offer to remember the outcome (met, clicked, plans made) in the user's own
  memory. The other person's raw profile is deleted either way.
- If both people use an agent network that supports connections, offer to set
  up a connection so the agents can help maintain the relationship. The score
  is the icebreaker; the connection is the long game.

## What this skill does not do

- No stranger discovery, no directory, no matching pool. The two people met
  first; this only checks the chemistry.
- No anonymous relay or anti-tamper transport. Profiles travel over whatever
  channel the users already trust.
- No background checks, no identity verification, no safety screening. Say so
  if asked; a high score is not a safety guarantee.
