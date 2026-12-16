# Visual patterns

Six archetypes. Each one is matched to a kind of argument, not a kind of content. Pick by asking *what am I trying to make them feel is true* — then build.

The rule that governs all of them: **one idea per frame, and the labels carry the argument.** If someone screenshots the frame with no caption and no speaker, it should still say something. A diagram that only works with narration is a diagram that failed.

## Contents

- [Choosing](#choosing)
- [1. The Split](#1-the-split)
- [2. The Narrowing](#2-the-narrowing)
- [3. The Card](#3-the-card)
- [4. The Dial](#4-the-dial)
- [5. The Before / After](#5-the-before--after)
- [6. The Signature Line](#6-the-signature-line)
- [Deck arc](#deck-arc)
- [Design system](#design-system)
- [Craft notes](#craft-notes)

---

## Choosing

| The argument you're making | Pattern |
|---|---|
| Two things people collapse together are actually different | **The Split** |
| Freedom gets converted into permission through named stages | **The Narrowing** |
| This abstract term is just a concrete object with facts and relationships | **The Card** |
| The right answer is a position on a spectrum, not a yes or no | **The Dial** |
| The change is worth it, and here's the same situation twice | **The Before / After** |
| A human being is accountable at a specific point | **The Signature Line** |

If two seem to fit, you probably have two ideas and need two frames.

---

## 1. The Split

**Use for:** Intention vs Action. Language vs operational truth. What it can say vs what it can do. The Authority Gap itself.

**Structure:** Two columns, hard vertical rule between them. Left column visually loose — soft edges, generous space, no borders, text that runs on. Right column visually tight — a bounded box with a finite enumerated list, each item in its own cell.

The asymmetry *is* the argument. Left should feel like it could go on forever. Right should feel like it ends.

```
  WHAT IT CAN SAY              │   WHAT IT CAN DO
                               │
  anything                     │   ┌──────────────────────┐
  in any tone                  │   │ Approve claim        │
  with total confidence        │   ├──────────────────────┤
  about things that            │   │ Request documents    │
  do not exist                 │   ├──────────────────────┤
  …                            │   │ Escalate to adjuster │
                               │   └──────────────────────┘
                               │
                               │   That's the list.
```

**Headline sits above both.** Something like "Fluency is not authority."

**Do not** give the two columns equal visual weight. If they look balanced, you've drawn a comparison instead of an argument.

**Variation — the receding list:** fade the left column's last few lines toward the background color so it reads as continuing off-frame. Costs nothing, does a lot.

---

## 2. The Narrowing

**Use for:** How a request becomes a permitted change. The full path from intent to audit log. Anything where the point is that freedom gets progressively constrained.

**Structure:** Horizontal, left to right. Five or six stages, each visibly narrower than the last. Every stage is *named* — the names are the content. Below each stage, one short line for what it removes.

```
 INTENT      PARAMETERS     VALIDATION   SUBMISSION    EDIT      AUDIT
                                          CRITERIA
 ▓▓▓▓▓▓▓  →   ▓▓▓▓▓▓   →     ▓▓▓▓▓   →    ▓▓▓▓   →    ▓▓▓   →   ▓▓

 anything    typed          allowed      who, on      the      who,
 at all      inputs         values       what,        change   why,
                            only         how much     lands    when
```

**Why it works:** People arrive believing AI safety is a wall — one gate that either holds or doesn't. This shows it as a sequence of narrowings, which is both accurate and more reassuring than a wall, because no single stage has to be perfect.

**Do not** use arrows that look like a happy-path flowchart. The visual weight should be in the shrinking, not the arrows.

---

## 3. The Card

**Use for:** Making Ontology concrete. Object types, properties, link types. Any moment someone's eyes glaze at an abstract noun.

**Structure:** A literal index card. Title bar with the object type name. Body listing four to six properties as label/value pairs. Then a divider, and below it the links out — arrows to two or three other cards, each arrow *labeled with the relationship*.

```
┌─────────────────────────────┐
│  PUMP-4417                  │        ┌──────────────┐
│  Object type: Asset         │───────▶│ PLANT-12     │
├─────────────────────────────┤ located│              │
│  Status      Operational    │    at  └──────────────┘
│  Installed   2019-03        │
│  Last svc    2026-04-11     │        ┌──────────────┐
│  Criticality High           │───────▶│ WO-8823      │
└─────────────────────────────┘  open  │ Work order   │
                                  work  └──────────────┘
```

**The point is the arrows, not the card.** Label every one. Unlabeled arrows are the single most common failure in enterprise diagrams — they turn a relationship into a decoration.

**Use real-feeling specifics.** PUMP-4417 lands; "Object A" does not. Pick a domain the audience actually lives in — claims, patients, aircraft, shipments — and use its real nouns.

**Extension:** put a small button row along the card's bottom edge showing the Actions available on that object. It shows the semantic and the kinetic in one frame, which is exactly how Palantir describes the Ontology.

---

## 4. The Dial

**Use for:** Calibrated reliance. Any spectrum where both ends are failures and the middle is earned.

**Structure:** Horizontal axis, three zones. Label the two ends with what they cost, not what they are — the cost is the argument.

```
    UNDER-RELIANCE          CALIBRATED           OVER-RELIANCE
  ◀──────────────────────────────┼──────────────────────────────▶
    you built it                 ▲                  you approved
    and ignored it               │                  what you
                                 │                  didn't read
    cost: the spend        earned by evals    cost: your signature
                                              on someone else's
                                              judgment
```

**The marker in the middle needs a reason under it.** "Earned by evals" or "set by evidence." Without it the frame reads as a plea for moderation, which is not the point. The point is that the position is *derived*.

**Do not** make the middle zone a wide comfortable band. Keep it narrow. Calibration is a position, not a region.

---

## 5. The Before / After

**Use for:** Justifying the work. Showing what changes on the ground for a specific team.

**Structure:** Split frame, same scenario twice. Same actor, same decision, same moment. Only the architecture differs. Left is desaturated; right is in accent color.

Both sides must be *specific and concrete*. The failure mode here is straw-manning the left side — if "before" is obviously stupid, the frame reads as marketing and the room stops believing you.

```
BEFORE                          │  AFTER
                                │
Adjuster asks the AI about      │  Adjuster asks the AI about
claim 8823.                     │  claim 8823.
                                │
It answers from a document      │  It reads the claim object,
it retrieved. Confident.        │  the policy it links to, the
Unverifiable.                   │  three prior claims.
                                │
She acts on it. Nothing         │  It proposes one of three
records why.                    │  permitted actions. She picks.
                                │  She types why. It's logged.
```

**The tell of a good Before/After:** the "before" is recognizable enough that someone in the room winces.

---

## 6. The Signature Line

**Use for:** Human oversight. Checkpoints. Staged edits. Accountability. Anywhere the argument is that a person is answerable at a specific moment.

**Structure:** Deliberately spare. A process line — machine steps rendered small and gray — interrupted by one large element: a name, a signature line, a justification field with actual typed text in it.

The visual hierarchy is the whole message. The machine parts should be almost too small to read. The human moment should be the only thing your eye can land on.

```
  ┌─ ai proposes ─ validates ─ stages ──┐
                                        │
                                        ▼

              ┌───────────────────────────────────────┐
              │  Why are you approving this?          │
              │                                       │
              │  Prior claim history checked. Policy  │
              │  limit confirmed with underwriting.   │
              │                                       │
              │                       — D. Reyes      │
              └───────────────────────────────────────┘

                                        │
  ┌─────────────────────────────────────┘
  └─ edit lands ─ audit log ─ notification ─
```

**Put real handwriting-scale text in the field.** An empty box is a UI mockup. A filled one is a person taking responsibility, and that's a different feeling entirely.

**This is usually the closing frame of a deck.** It's the answer to the question everyone actually came with: *who is responsible when it's wrong?*

---

## Deck arc

Five to eight frames. The default sequence:

1. **The problem** — The Split. Fluency is not authority.
2. **The claim** — one sentence, huge type, no diagram. Let it breathe.
3. **What exists** — The Card. Ontology made concrete.
4. **What's permitted** — The Narrowing. Intent becomes a logged change.
5. **How much to trust it** — The Dial. Evals set the position.
6. **Who's responsible** — The Signature Line.
7. *(optional)* **What it means here** — Before/After, in the audience's own domain.

Frame 2 matters more than people expect. A deck of six diagrams is exhausting. One frame that's just a sentence resets the room's attention and gives the argument a spine.

**Cut before you add.** If a frame doesn't change what someone believes, it's a handout, not a slide.

---

## Design system

Restraint reads as authority. These frames should look like they came from someone with a point of view, not a template.

**Palette** — ink on paper, one accent. The accent appears no more than twice per frame; it marks the thing that matters, and it stops working the moment it's everywhere.

```css
--ink:        #16181d;  /* primary text, structure */
--ink-soft:   #5a6068;  /* secondary text, machine steps */
--paper:      #faf8f4;  /* background — warm, not white */
--rule:       #d8d3ca;  /* dividers, card borders */
--accent:     #b8452f;  /* the one thing that matters */
--accent-dim: #e8d5cf;  /* accent fills, wash */
```

Dark variant: `--ink #f2efe9`, `--paper #16181d`, `--rule #383c44`, `--accent #e0705a`.

**Type** — one family, weight does the work. A stack that resolves well nearly everywhere:

```css
font-family: "Söhne", "Inter", -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
```

For anything that should read as a record — logged values, justification text, object IDs — switch to mono. It signals *this is a fact, not a claim*:

```css
font-family: "Berkeley Mono", "SF Mono", ui-monospace, "Menlo", monospace;
```

**Scale** — big gaps, few steps. Headline `clamp(2rem, 5vw, 3.5rem)` at weight 600, letter-spacing `-0.02em`. Body 1.0625rem, line-height 1.55. Labels 0.75rem, uppercase, letter-spacing `0.12em`, in `--ink-soft`. Nothing between headline and body — the middle sizes are where decks go to look generic.

**Space** — the most common failure is not enough. Frame padding at least 4rem. If a frame feels crowded, delete an element; do not shrink the type.

**Lines over boxes.** A single hairline rule separates as well as a border and weighs a tenth as much. Reserve full boxes for things that are genuinely bounded — the enumerated Action list, the justification field.

**No gradients, no drop shadows, no rounded-corner cards floating on gray.** That vocabulary says SaaS marketing. This should say document.

---

## Craft notes

**Build it as one self-contained HTML file.** Inline the CSS, inline any SVG, no external requests. It renders anywhere, it survives being emailed, it can go on a website unchanged. Start from `assets/explainer.html`.

**Draw with HTML and CSS, not an image library.** Grid, flexbox, borders, and inline SVG for arrows and curves. It stays crisp at any size, the text stays selectable and searchable, and it's editable later without regenerating anything.

**Responsive matters more than it seems.** These get opened on phones. Use `clamp()` for type and let two-column layouts stack — but when The Split stacks, keep the asymmetry by preserving the loose/tight contrast vertically, or the argument dies.

**Print-safe.** Someone will PDF this for a board packet. `@media print` with fixed backgrounds and no clipped overflow costs three lines.

**Write the headline before you build the frame.** If the headline is weak, no amount of layout saves it — and if the headline is strong, the layout often becomes obvious.
