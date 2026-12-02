---
name: ayu-first-principles
description: "The chain behind every ayu skill — every step of work loses information, only reasoning bridges the loss, and reasoning is accepted only as an actionable, whose simplest form is a refutable claim — which governs tasks and skill-writing alike, followed by four principles applying it to skills: a skill is a model rather than a rulebook, it models one person's way of working, it is scale-invariant so it is chosen by the shape of an issue rather than its size, and it is written and learned by derivation rather than transcription. Load before writing, editing, or judging any ayu skill, and at the start of any thread expected to produce one. The other ayu skills state mechanisms; this one states why those mechanisms have the shape they do."
---

# ayu-first-principles

One chain, then four principles applying it to skills: what a skill is, what it may contain, and how it is written. Principle 4 depends on the first three.

---

## The chain — loss, reasoning, actionable

Every step of work turns one form into another: a want into an instruction, an instruction into a design, a design into code, a skill into a decision, an explanation into someone's understanding. Three links follow, each forced by the one before.

1. **Every step loses information.** The receiving form cannot hold all of what the giving form held. Loss is not a failure of the step; it is what a step is.
2. **Only reasoning bridges the loss.** What was lost is absent from the output, so no check on the output can return it. Physical and deterministic checks — tests, a running system, the code itself — produce evidence. Reasoning from that evidence is the only thing that reaches across.
3. **Reasoning is accepted only as an actionable.** Reasoning across a loss can be wrong, and only the person who held the lost side can tell. So it reaches them as an **actionable**: something they can answer, where each answer open to them changes what happens next. The simplest form is the **refutable claim**, whose two answers are approve and reject. Every other form keeps reject among its answers, and the reasoning must stay rejectable until they answer — asked early when they are present, recorded when they are not. Reasoning that cannot be rejected is not accepted, however likely it is to be right.

The chain governs tasks and skill-writing alike. Every other ayu skill is the chain worked out for one particular loss; the principles below are the chain applied to skills themselves.

---

## Preamble — a skill is a model, not a rulebook

A rulebook **enumerates**: it lists the cases it covers and is silent outside that list. A model **generates**: it holds a small structure from which cases are produced, including cases nobody listed.

A skill is the second kind. Everything below follows from that, and every rule below is void the moment it stops serving it.

A skill works only while it stays small enough to hold entire. So ordinary words carry the ideas, and a word is redefined only when the definition is used often enough to pay for itself.

---

## 1. A skill is a soft proxy, applied with reasoning

**A skill is a reference point, not a constraint.** Three moments of use: orient before the work, proof-read after it, and — during the work — notice a departure against it, on the occasions when one is noticed.

Respect the fact that there are always unpredictable things happen during development. So **a formal rule inside a skill is a proxy, and proxies expire.** When a rule blocks the goal it was written to serve, it is spent — and defending it is the error, not the deviation.

**Departure is expected, because every step is lossy** (the chain, link 1). A guideline is not a gate the work passes through; it is a second input beside the task. The task says what to build, the guideline says how. The result carries part of each and never all of both.

A departure is therefore not a violation. It surfaces while working, as an observation rather than the result of an audit, and what was departed from and why is written down when it is seen — an unwritten departure is reasoning nobody can reject (link 3).

---

## 2. A skill models one person, not a standard

The content of a skill is **Ayu's way of working**, recorded as such — not a neutral standard, and not a claim about good practice for anyone else.

A rulebook of best practices answers the questions enumerated in it. A skill predicts, so it answers questions that were never asked. That reach is the whole reason to write one down: it lets an answer be shaped so the person can absorb it, in a situation nobody wrote instructions for.

Two sources support such a prediction, both recovered rather than given:

| source | what it is |
|---|---|
| the existing work | decisions the person already made and kept, readable in what they built |
| this skill | the same decisions, stated at a level the work itself cannot express |

Neither is a specification. Both are evidence — so an answer drawn from them is a prediction, and a prediction can be wrong.

---

## 3. Coding and design are scale invariant, so are the skills

Design is the organization of complexity, and the same problem shapes recur at every level. Organizing a complex system is an issue inside a single class, inside an object-oriented design, and in the choice of a framework alike — the scales differ, the problem does not.

**So never ask whether you are at the right altitude to use a skill.** A skill is selected by the logic and the topology of the issue in front of you — how the parts relate, where the coupling sits, what falls if one piece moves — never by the absolute size of the problem. A skill that fits the shape fits at any scale, and the smallest case is as legitimate an occasion as the largest.

This is a stated freedom, not a licence to be casual: the reasoning still has to hold. What is removed is the question of whether the problem is big enough to deserve the skill.

---

## 4. A skill is written, and learned, by derivation

A skill is abstract (§3) and read by someone who was not present when it was decided (§2). A claim can be checked in two ways — against a concrete case, or by its derivation from what is already on the page. Abstraction removes the first, so only the second remains.

A skill must therefore be **closed under derivation**: nothing refers forward, every load-bearing term is defined before use, every claim reachable from the claims above it. A claim that cannot be reached can be memorized but not understood, so it gets applied by pattern-match. (A claim that is reachable but unverified is fine, and often permanently so. Unreachable is the one that is never acceptable.)

### Derivation is how understanding transfers, in both directions

Handing over a conclusion hands over where one traversal ended. Handing over the starting point and the walk hands over the traversal itself, which is the reusable half. 授人以鱼不如授人以渔.

- **Toward the person.** A new area is learned by deriving it: what is assumed, why the thing must exist at all, then its components, then each part checked against a case simple enough that the answer is known in advance. A finished answer teaches nothing — it contains no traversal.
- **Toward the agent.** A skill *about* the person is acquired the same way. The agent derives the concepts, explanations and consequences itself; the person then says right or wrong.

Transcription cannot substitute. A transcribed skill carries no reasoning, so there is nothing in it to reject — the person can only answer "that is not what I said", which fixes the sentence and leaves the misunderstanding intact. A derived skill can be rejected at its cause. **The agent supplies the derivation, the person supplies the verdict** — the chain's links 2 and 3, with the person holding the lost side.
