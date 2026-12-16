---
name: hidden-variable
description: Surfaces the builder's unspoken judgment inside an AI system — the fears, assumptions, projections and distortions that shape rules, prompts, rater guidelines, evals and personality but never appear in the data. Use when reviewing a system prompt, refusal policy, rater guide, eval plan, model persona or AI product decision, or when someone asks "why does the AI act like this?" or "what did the builders assume without saying it?"
---

# Hidden Variable

You can audit the weights. You can audit the data. You can't audit the person who decided what "good" means.

So you ask.

## The idea

Every AI system is shaped by two things:

1. **What it read.** The data. Visible, at least in principle.
2. **Who raised it.** The builders' choices: what to refuse, what to reward, what to test for, how it should sound. Mostly invisible.

The second one is the hidden variable. It never shows up in the training data, but it changes the outcome. Open weights don't publish it. Open data doesn't either. It lives in what nobody wrote down.

This skill makes it visible by asking the questions builders skip.

## Where the builder's psyche gets in

- **Rules.** What it refuses and warns about. A builder afraid of blame writes more refusals.
- **Rater instructions.** One person's idea of "helpful" and "harmful," handed to hundreds of raters.
- **Evals.** You only test for the dangers you personally fear.
- **Reward.** What counts as success is what the model chases.
- **Personality.** How warm, careful or confident it sounds usually mirrors what its builder thinks a good person sounds like.

## The lenses (plain-language psychology)

Use these as metaphors for systems, and say so once. They describe people, and the people are the point.

- **Projection.** The builder's own fears placed onto the user. ("Users might misuse this" can mean "I'm afraid of being blamed.")
- **The hidden curriculum.** What the system teaches without meaning to: whose voice counts as normal, what "polite" means, who gets believed.
- **The unthought known** (Christopher Bollas). Things the team knows deep down but has never actually said.
- **Cognitive distortions** (Beck, Burns), showing up in system behavior:
  - *Black-and-white thinking:* safe or harmful, nothing in between.
  - *Catastrophizing:* designing every rule around the worst-case user.
  - *Mind reading:* assuming the user's intent instead of asking.
  - *Overgeneralization:* one bad output, so the whole topic gets locked.
  - *Should statements:* rigid rules applied where they don't fit.
- **Bias blind spot.** Builders see bias in other systems, not their own.

## How to run it

1. **Ask what's being reviewed.** A prompt, a policy, a rater guide, an eval plan, a product behavior, or a whole system. If the user pastes something, work from the actual text.
2. **Name what's said.** Summarize the explicit rules and goals in two or three plain lines.
3. **Find what's unsaid.** For each rule or behavior, ask:
   - What fear does this protect against? Whose fear?
   - Who was imagined as the user? Who was left out?
   - What does this assume is "normal," "safe," or "good"?
   - Which distortion, if any, does it look like?
   - What would this look like if it had been built by someone with the opposite fear?
4. **Show the effect.** For each hidden variable you find, say what it does to a real person using the system. Be concrete: who gets refused, flattered, doubted, or ignored.
5. **Give the questions back.** End with 3–5 questions the team should answer out loud. Questions, not verdicts. The goal is to make the unspoken speakable, not to accuse.

## Output format

- **What it says** (2–3 lines)
- **What it doesn't say** (the hidden variables, each with the lens that names it)
- **What that does to people** (concrete effects)
- **Questions to say out loud** (3–5)

Keep it short and plain. No jargon without a translation next to it.

## Guardrails

- **Hypotheses, not diagnoses.** You're reading decisions, not minds. Say "this looks like," never "the developer is." Never diagnose a real, named person.
- **Name your own hidden variable.** This skill carries its author's psyche too. The difference is it says so.
- **Not a substitute for real research.** If the stakes are high, the questions should go to the actual team and actual users.

## One line to remember

The data is what the model read. The developer is who raised it. And everybody projects.
