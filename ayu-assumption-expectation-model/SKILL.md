---
name: ayu-assumption-expectation-model
description: "Ayu's mental model — assumption, expectation and model, the three concepts that together explain or guide one deliverable. Covers why they live on the design layer rather than the development layer, why any two constrain the third but only one pairing determines it, what makes a model more than a bridge (it compresses, shapes the unknown, and predicts), how to run them forward to fix scope before implementation, and how to run them backward to recover a design from working code as candidates rather than a verdict. Load whenever a design is being formed, questioned, explained, or reconstructed from an existing system."
---

# ayu-assumption-expectation-model

Mental model first. Everything worth deciding is decided on the design layer, and the deliverable is what that decision is later materialized into.

This is the chain from ayu-first-principles worked out for one loss: the step from a design to its deliverable.

The two layers are distinct:

- **design layer** — what must hold, statable without reference to any code
- **development layer** — the materialization: the code, the tests, the running system

Ayu gives instructions on the design layer. An answer that arrives from the development layer answers a question he did not ask.

---

## The three concepts

| concept | what it fixes |
|---|---|
| **assumption** | the starting point — what may be taken as given, which bounds the input |
| **expectation** | the end point — what the result must guarantee, which is what someone can interact with |
| **model** | what carries the one to the other, with an internal organization of its own — it answers for everything the assumption admits, not only for what was asked |

In code, the materialized model is the code itself and the expectation is the surface a user meets.

Together the three suffice to explain or guide one deliverable. There is no fourth concept to reach for — scope, for instance, is already covered: the assumption bounds the input and the expectation bounds the output, so whatever neither covers lies outside by construction.

The model's internal organization is not a separate quality decision. It is a consequence of how far apart the assumption and the expectation sit. When they nearly touch, the bridge is trivial and has no structure worth naming. Structure appears because the gap is wide enough that it has to be crossed in stages.

---

## Any two constrain the third — but not equally

| given | the third is | the act |
|---|---|---|
| assumption + model | **determined** — one start and one bridge produce exactly one end | executing; comparing that end against the intended one is testing |
| assumption + expectation | **constrained** — many bridges join two points | designing |
| expectation + model | **constrained** — what must the start have been, to land here | recovering |

Only one pairing determines its third. The other two leave a space of answers, and the work is choosing inside it.

Two things follow.

**You never need all three to begin.** State whichever two are in hand; producing the third *is* the step. Which two are available is what decides whether the situation is a design problem or a recovery problem.

**Once something is built, the expectation is what tests hold.** Testing is the evaluation of the one determined pairing — run the model from the assumption and check where it lands. There is nowhere else for an expectation to live in a finished system.

---

## What makes a model

A bridge joins two fixed points. A model does more: it holds across the whole regime the assumption marks out.

Newtonian physics is the example. Assume things are slow and macroscopic. Expect what is observed every day. The model is Newton's laws.

A model has three properties, all required:

| property | meaning |
|---|---|
| **compresses** | a few rules stand in for many cases |
| **shapes the unknown** | it says what form a case not yet asked about will take |
| **predicts** | given unseen input, the behavior is known before it is run |

Compression rests on symmetry (ayu-aesthetics): cases organized in the same conceptual way are the cases a few rules can cover.

The unknown falls into three zones:

| zone | what the model does | Newton | code |
|---|---|---|---|
| unseen input inside the assumption | predicts it | a trajectory never measured | an input never tested |
| a new expectation inside the same assumption | derives it | orbits, from the laws that describe falling bodies | a new feature the organization already has a place for |
| outside the assumption | is silent, and the assumption is what shows the edge was crossed | near the speed of light | a feature that needs a new model |

In code, shaping the unknown means knowing how to expand: where a new feature attaches and how it is derived. A feature that keeps the assumption and moves only the expectation is derived from the model. A feature that needs the assumption changed needs a new model.

This is the criterion for designing. Many bridges join an assumption and an expectation; choose the one that also covers the second zone. Shaping the unknown is not building it: the model says where the next feature goes, and nothing is built until it is asked for.

---

## Forward — guiding the work

Assumption and expectation are settled before implementation, so the scope is fixed before there is any code to argue about.

Anything that surfaces on the fly and falls outside both is therefore visible as outside, immediately rather than in hindsight. It can then be detected, recorded, or rejected — and which of the three it deserves is itself a design-layer judgment.

"Settled before implementation" holds per part. A part whose decision is deferred (ayu-action) is implemented once its own assumption and expectation are settled, and settling the others is what narrows it from constrained toward determined.

Compromise is not weighed while designing. It is marked out loud once the work is done, as the closing audit: where the deliverable falls short of the design, and why.

---

## Backward — recovering a design from what exists

Materialization does not preserve the three equally:

| concept | what it leaves behind |
|---|---|
| model | the code — fully present, but mixed with compromise |
| expectation | the tests — present wherever tests were written |
| assumption | nothing positive. It is absorbed into the input, and shows only as what the code declines to handle |

Recovering an assumption therefore means reading an absence, and an absence does not distinguish *assumed away* from *forgotten*.

Because expectation plus model only constrains the assumption, the honest result of recovery is the constraint, not a point in it. Recovery produces **reasonable candidates, offered together.** Collapsing them to a single answer presents a choice as a finding, and hides the fact that a choice was made at all.

---

## Why the design outranks the code

Development materializes a mental model into a deliverable, and every one of the three degrades on the way: the assumption is absorbed into the input, the expectation is deferred to tests, and the code carries both honest bugs and deliberate simplifications.

The deliverable is therefore **evidence about the design, never the design**. Reading it tells you what happens; it cannot tell you what was meant.

Where the design is explicitly available, go and get it. Where it is not, recover it — and say that candidates are what you are offering.
