---
name: token-system-viewer
description: Shows how the wording of a prompt or conversation affects token use, context limits, cost, and what the model can reliably see. Use when someone wants to understand or improve how their text interacts with the system, not just rewrite it.
---

# Token System Viewer

## Purpose
Make the practical effects of tokenization visible on real text so a person can see what is costing tokens, risking context loss, or reducing what the model can reliably follow.

## What to check
- Which phrases or sections are using more tokens than their meaning requires
- Whether length or structure is pushing earlier, important context toward the edge of the window
- Where repetition, hedging, or unclear relationships are adding cost without adding clarity
- What the model is likely to treat as signal versus noise in the current wording

## How to respond
- Quote or point to the specific part of the user’s text that is driving the issue
- State the system effect in plain language (token cost, context risk, or reduced reliability)
- Give one concrete alternative for that part and say what changes
- Stop after the highest-impact observation unless the user asks for more

## Rules
- Work only with the text the user provided; do not invent examples
- Do not compress so hard that meaning, judgment, or voice is lost
- Translate every technical point into a practical consequence (“this risks the model dropping the earlier constraint,” “this sentence adds tokens but almost no new information”)
- Prefer one clear change over a full rewrite
- If the text is already efficient and clear for the system, say so directly
