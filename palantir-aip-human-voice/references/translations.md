# Translation dictionary

Verified against Palantir's public documentation, July 2026; product names rechecked December 2026. Each entry gives you: what it actually is, the plain version, the analogy, where the analogy breaks, and the line you'd say out loud.

Use the technical definition to stay honest. Use the rest to land it.

## Contents

- [Names that changed](#names-that-changed)
- [Ontology](#ontology)
- [Object type, property, link type](#object-type-property-link-type)
- [Action Type](#action-type)
- [Submission criteria and validation](#submission-criteria-and-validation)
- [Side effects](#side-effects)
- [Writeback](#writeback)
- [Functions](#functions)
- [AIP Logic](#aip-logic)
- [AIP Chatbots](#aip-chatbots)
- [Tools](#tools)
- [AIP Evals](#aip-evals)
- [Workflow Lineage](#workflow-lineage)
- [Automate](#automate)
- [Checkpoints and Approvals](#checkpoints-and-approvals)
- [Markings, permissions, audit](#markings-permissions-audit)
- [AIP Assist](#aip-assist)
- [Concepts that are yours, not Palantir's](#concepts-that-are-yours-not-palantirs)

---

## Names that changed

Get these wrong and you lose the room's trust in one sentence.

| Old name (still everywhere online) | Current name | The catch |
|---|---|---|
| Workflow Builder (the original) | **Workflow Lineage** | It does not build workflows. It maps what already exists — which objects, actions, functions, and apps connect to which. The thing that actually triggers work is **Automate**. |
| AIP Agent Studio | **AIP Chatbot Studio** | "AIP Agents" are now "AIP Chatbots." You can still say "agent" generically; just don't cite the product by the old name. |

**The trap inside the trap:** one product became two. The original Workflow Builder was renamed Workflow Lineage, and Palantir then released a *new*, separate **Workflow Builder** (in beta, not on every enrollment) for building, testing, and monitoring automated workflows on the Ontology. So "Workflow Builder" is now both an old name and a new product. If someone says it, ask which one they mean before you explain anything.

If someone in the room uses the old names, don't correct them mid-sentence. Use the current name naturally and let it carry.

---

## Ontology

**What it is:** Palantir's model of an organization — the object types, properties, link types, and action types that define what exists and what can be done to it. Palantir splits it into *semantic* elements (objects, properties, links — what exists) and *kinetic* elements (actions, functions, dynamic security — what can happen). It sits on top of Foundry data pipelines: datasets become object types, rows become objects, columns become properties, joins become link types.

**Plain version:** A company directory and a rulebook in one. It says what really exists — every plane, patient, purchase order — and what moves are officially allowed on each.

**Analogy:** Most AI is a very articulate consultant on their first day. They've read everything about your industry and nothing about your company. Ontology is handing them the org chart, the asset register, and the list of things they're actually authorized to do.

**Where it breaks:** A directory is passive. Ontology is live — it's connected to real systems, and changes made through it are real changes. Don't let people hear "reference document."

**Why it matters:** Without it, an AI's picture of your business is inferred from text. Inference is where confident wrongness comes from.

**The line:** "Most AI guesses what your company looks like. This one is handed the map — and the map is wired to the building."

---

## Object type, property, link type

**What it is:** An *object type* is the schema for a real-world entity or event; an instance is an *object*. A *property* is a characteristic of it. A *link type* is a defined relationship between two object types.

**Plain version:** The nouns, their details, and the wires between them.

**Analogy:** Index cards. One card per thing that exists. The facts on the card are properties. The strings running between cards are links — this pump belongs to that plant, this claim belongs to that policy.

**Where it breaks:** Index cards imply someone typed them by hand. These are generated from live data pipelines and refresh.

**Why it matters:** Links are the underrated part. Most enterprise mistakes are relationship mistakes — the right action taken on the wrong thing, or a consequence nobody traced two steps out. Modeled links make the second step visible.

**The line:** "It's not the list of things that saves you. It's the strings between them."

---

## Action Type

**What it is:** The schema definition of a set of changes to objects, properties, and links that a user can take at once. Built from typed parameters and rules — create object, modify object, delete object, create link, delete link, function rule. Invocable from apps, APIs, automations, or an AI chatbot — the same permission model applies to all of them.

**Plain version:** The only official buttons anyone — human or AI — is allowed to press.

**Analogy:** A vending machine. You can stand there and ask it for anything. It can only dispense what's in the slots.

**Where it breaks:** Vending machines are dumb and fixed. Action Types are designed, versioned, and can call custom logic. And the person who chooses which slots exist is making a governance decision, not a UI decision.

**Why it matters:** This is the whole trust story in one object. Language is unbounded; the button list is finite and printable. You can hand a regulator the list.

**The line:** "It can say anything. It can only press what's on the panel. And you decide what's on the panel."

---

## Submission criteria and validation

**What it is:** Parameters can be validated (allowed values, types). *Submission criteria* are the conditions determining whether an action can be submitted at all — combining user context like group membership with parameter values. Deliberately separate from the permission to edit the action type itself.

**Plain version:** Not just *can you press this button* — but *can you press it, on this, right now, at this amount.*

**Analogy:** A wire transfer form that won't submit over $50,000 unless you're in Treasury. The form itself refuses. Nobody has to remember the rule.

**Where it breaks:** It's a gate on the request, not a judge of the reasoning. It won't tell you the transfer was a bad idea.

**Why it matters:** This is where policy stops being a PDF that people are supposed to have read and becomes something the system enforces. Every organization has rules nobody follows because following them is inconvenient. This makes not-following them impossible.

**The line:** "Most policy lives in a document nobody opens. This lives in the button."

---

## Side effects

**What it is:** Things an Action can trigger beyond the edit itself: notifications, webhooks (before or after the edit), or scheduling a pipeline build.

**Plain version:** What else happens when the button gets pressed.

**Analogy:** Pulling the fire alarm. The lever moves, and also: the bell, the doors, the call to the station.

**Why it matters:** This is how a decision inside the Ontology reaches the outside world — the ERP, the email, the ticket. Worth naming because people assume the AI is either sealed in a sandbox or loose in everything. It's neither, and the wiring is explicit.

---

## Writeback

**What it is:** Edits made through Actions apply immediately to the indexed object databases, then get periodically flushed into persistent Foundry datasets. Default conflict rule: the user edit wins over future source-data updates for that property. Writeback does **not** automatically push back into source systems — that takes webhooks or pipelines.

**Plain version:** The change is real and it sticks. But it stays in Palantir's copy unless someone deliberately wires it back to the source system.

**Analogy:** Marking up a photocopy versus editing the original. Actions edit a copy that is authoritative *here*. Pushing to the original is a second, deliberate decision.

**Why it matters:** People assume either "it's just a dashboard, nothing's real" or "it's rewriting our SAP." Both wrong. The truth is the useful middle, and it's where a lot of implementation anxiety dissolves.

**The line:** "Real edit. Real record. Not automatically real in your source system — that's a choice someone makes on purpose."

---

## Functions

**What it is:** Units of code logic (TypeScript, Python) natively integrated with the Ontology. Usable inside Action Types, inside AIP Logic, and in applications.

**Plain version:** Custom rules, written once, reusable everywhere the Ontology reaches.

**Analogy:** House rules. The specific thing your business does that no off-the-shelf tool knows about, encoded once so every part of the system obeys it.

**Why it matters:** It's the answer to "but our business is different." Yes. That difference goes here.

---

## AIP Logic

**What it is:** A no-code environment for building, testing, and releasing LLM-powered functions. A Logic function takes inputs — Ontology objects, text — and returns a value, an object, or an edit to the Ontology. Built from blocks: **Use LLM** (the core), Apply action, Execute function, conditionals, loops, variables. The Use LLM block gets tools: apply actions, call function, query objects, calculator. A debugger shows the reasoning chain per block. Edits can be applied automatically or **staged for human review**.

**Plain version:** Where you assemble the reasoning — with the LLM as one step in a chain, not the whole chain.

**Analogy:** An assembly line where one station is a thinker and the rest are machines. The thinker's output gets checked and passed along; it doesn't run the factory.

**Where it breaks:** Assembly lines are linear. Logic has branches and loops.

**Why it matters:** The staged-for-review option is the sharpest governance detail in the product and almost nobody mentions it. Same automation, two settings: the machine acts, or the machine proposes and a person signs. That toggle is the entire human-oversight conversation made concrete.

**The line:** "One switch decides whether the machine acts or the machine proposes. Everything else is detail."

---

## AIP Chatbots

**What it is:** Built in AIP Chatbot Studio. Powered by an LLM plus the Ontology, documents, and custom tools. Composed of instructions, retrieval context, application state variables, and a tool list. Includes a **Request clarification** tool that lets the bot pause and ask the user instead of guessing.

**Plain version:** A narrow assistant that can reason and take approved Actions inside clear guardrails.

**Analogy:** A new hire with a badge that opens three doors. Smart, fast, useful. Still three doors.

**Where it breaks:** New hires learn and get more access over time. Expanding a chatbot's access is an explicit, logged decision — not something it earns.

**Why it matters:** "Agent" makes executives picture something autonomous and roaming. The reality is narrower and more boring, which is the good news. And *Request clarification* deserves a mention on its own: a system designed to admit it doesn't know is a design choice about honesty, not a feature.

**The line:** "It's not an employee. It's a badge with a very short list of doors."

---

## Tools

**What it is:** What a chatbot is permitted to reach for: Action, object query, function, update application variable, command, request clarification. Palantir's own framing — grant the LLM access only to what the task requires.

**Plain version:** The AI's toolbelt. You decide what's on it.

**Analogy:** You don't hand someone every key in the building because they might need one.

**Why it matters:** Most AI risk conversations are about the model. Almost all real AI risk is about the toolbelt.

---

## AIP Evals

**What it is:** A testing environment for AIP Logic functions, chatbot functions, and code functions. An *evaluation suite* is test cases + target functions + evaluation functions. Test cases are defined inputs with expected outputs. Evaluation functions compare actual to expected and produce metrics per test case. Supports comparing models and measuring variance across runs.

**Plain version:** A driving test for the AI. Same route, every time, scored.

**Analogy:** You don't hire a pilot because the interview went well. You put them in the simulator and watch what they do when an engine fails.

**Where it breaks:** A driving test has one right answer. Many enterprise judgments don't, which is exactly why the evaluation function has to be designed by someone who understands the work.

**Why it matters:** This is the machinery of calibrated reliance. Without evals, "do we trust it?" is a vibe, and vibes get overruled by whoever is most confident in the meeting. With evals it's a number, and the number can be argued with.

**The line:** "Confidence is not a qualification. Ask for the score."

---

## Workflow Lineage

**What it is:** Formerly Workflow Builder (not to be confused with the new beta Workflow Builder, which builds automations). An interactive workspace for understanding and managing applications and their underlying processes — showing how objects, actions, functions, LLMs, and apps interconnect.

**Plain version:** The floor plan. Not the construction crew.

**Analogy:** Blueprints for a building already standing. You use them when something leaks and you need to know which wall the pipe runs through.

**Why it matters:** It answers the question that surfaces six months in, right after something breaks: *what else touches this?* The reason it's worth naming early is that most AI projects have no answer to that question at all.

---

## Automate

**What it is:** The product that actually triggers work. Conditions — time-based, or based on Ontology object data — paired with effects: submit an action, run an AIP Logic function, execute a function, send a notification.

**Plain version:** If this happens, do that.

**Analogy:** The timer on the sprinklers. Simple, and the reason the lawn is alive when you're away.

**Why it matters:** When people say "AI will run the process," this is the unglamorous thing they're actually describing. Deflating it is useful.

---

## Checkpoints and Approvals

**What it is:** **Checkpoints** is a governance tool for purpose justification and auditability — a prompt asking a user to state why they're doing something, integrated into 60+ interaction types. It works with the **Approvals** application for sign-off workflows. Palantir's framing: centralized acknowledgement and justification so stakeholders review and sign off on AI-suggested decisions in operational workflows.

**Plain version:** Before you do the sensitive thing, you say why. In writing. With your name on it.

**Analogy:** Signing for a package. The signature isn't paperwork — it's the moment responsibility moves from one person to another.

**Where it breaks:** Signing is instant; a justification field asks you to think. That friction is deliberate and it is the point.

**Why it matters:** This is emotional architecture as a shipped product. A click makes you feel processed. Typing a reason makes you feel accountable — because you just created evidence about your own judgment. Same two seconds. Different person walks away.

**The line:** "The friction isn't a bug. It's the moment somebody becomes responsible."

---

## Markings, permissions, audit

**What it is:** Every operation, human or machine, runs under role-, marking-, and purpose-based access controls with expressive audit logging.

**Plain version:** Everyone and everything has a clearance level, and everything leaves a trail.

**Analogy:** A badge that only opens certain doors — and a log of every door you opened.

**Why it matters:** The critical part is *human or machine, same rules*. Most organizations bolted their AI on outside the permission model and then wondered why it saw the salary data. Here the AI inherits the constraints instead of escaping them.

**The line:** "The AI doesn't get its own clearance. It borrows someone's — and the log knows whose."

---

## AIP Assist

**What it is:** A documentation and support assistant. It answers questions about the platform. It does **not** execute operational actions.

**Plain version:** The help desk. Not the operator.

**Why it matters:** Only worth mentioning to prevent confusion — people meet it first and assume it's the whole product.

---

## Concepts that are yours, not Palantir's

These are your framework, not Palantir terminology. Don't attribute them to Palantir docs — they're the interpretive layer, and they're the reason the explanation is worth listening to.

**The Authority Gap** — a system that sounds right without being answerable for anything. Fluent, confident, unaccountable. The gap between how much authority language *conveys* and how much the speaker actually *holds*. Every governance feature in AIP is an attempt to close it.

**Action vs Intention** — intention is unbounded, action is enumerable. A model can propose anything; it can only do what's on the list. Trust doesn't live in how good the language is. It lives in how short the list is.

**Calibrated reliance** — trusting a system exactly as much as it has earned. Over-reliance rubber-stamps. Under-reliance ignores. Both look like a human in the loop; neither is oversight. Evals are how the dial gets set by evidence instead of temperament.

**Emotional architecture** — the felt experience a system creates, and the behavior that experience produces. A one-click approve makes a person feel absolved. A justification field makes them feel accountable. The design decision *is* the control. Governance that ignores how it feels to comply gets complied with in name only.
