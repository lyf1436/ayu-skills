---
name: ayu-aesthetics
description: "Ayu's aesthetic guidelines and values — what decides a free choice, one the design leaves open. Holds four values: symmetry (identify what can be organized in the same conceptual way, say it out loud, follow it, down to visual parallelism in code); reading bandwidth (comments carry assumptions only, no single-use helpers in the reading path); one end per reference (comments name only what their code names); and claim only what is true (narrow types to real callers, no derivable parameters, invariants enforced in structure). Check it every time the agent is about to make a free choice, at any scale — a design, a module boundary, a convention, a name."
---

# ayu-aesthetics

Ayu's values for choosing where nothing else decides.

This is the chain from ayu-first-principles worked out for one loss: the step from what a design leaves open to the choice that fills it.

---

## When this applies

Whether a free choice exists at all is established first, by ayu-action. These values apply only once it does.

Every free choice is checked against the values below before it is made. A free choice made without them is made by the agent's own taste, which is not Ayu's.

The values decide between options the design allows. They never override what the design determines.

---

## Symmetry

Two things are symmetric when they can be organized in the same conceptual way. That is a statement about concept, and it does not require the same logical implementation.

Symmetry is observed, not constructed. It is found in what already exists, or between an old request and a new one, and it can be seen top-down, before any code is written.

What follows a symmetry can be described as **general** behavior. What does not is **ad hoc**. A codebase is readable and maintainable to the extent its parts follow general behavior; a bad one is a bag of scripts, each solving one specific problem.

Symmetry is scale-agnostic. It is looked for at every level, and respected wherever it is found:

| level | symmetry between |
|---|---|
| design | features |
| object-oriented design | modules |
| scripting convention | scripts |
| naming | names |

So when designing or coding, identify the symmetries that already exist, and say how the new thing respects them. An identified symmetry is said out loud as an actionable (ayu-first-principles, link 3): *"I identified this symmetry between the old and the new, and I will follow it."*

Symmetry is required wherever it is found. It does not by itself make a choice right.

At the scripting-convention level, symmetry is also visual. Two functions doing analogous things look analogous: the same variable names, the same guard order, the same line shapes, and line-for-line parallel bodies where possible. Then a difference on screen means a difference in behavior.

---

## Reading bandwidth

Ayu reads by matching shape before content. So anything that adds visual mass without adding a distinction costs him directly, however correct it is.

| choice | what follows |
|---|---|
| comments | A comment carries only what the code cannot say: an assumption. Restating what a line does is noise. No doc-comment ceremony. |
| small helpers | A function used once, in the reading path, is overhead: he folds functions and scrolls past them. Inline it, or move it to the end of the file. |
| wording, styling, formatting | These are functional, not cosmetic, because they carry the shape he reads first. |

---

## One end per reference

Anything that names another thing has two ends: where it sits, and what it names. Either end can move alone. Once they disagree, nothing says which one is the source of truth.

So a comment names only what the code it annotates names. Naming something in the same scope is fine, because both ends move together in view. What follows:

- No downward references: a base type never names a concrete subtype. The shape of the code carries the relationship.
- No pointers from code to documents. Provenance lives in the document, pointing at the code; the code does not point back.
- No invented examples. An example has a second end even when that end is imaginary.
- No history ("formerly", "used to be").

The defect is the second end, not the length.

---

## Claim only what is true

A signature is a claim about the constraints, readable without the call sites. Every degree of freedom it shows claims an independence that must really exist.

- **Narrow types to the real callers.** A type is widened (to `object`, a generic, a base class) only when a second real caller needs it, never for a hypothetical one.
- **No parameter derivable from what is already in scope.** A parameter that is always `this`, or always a field, varies nowhere, so it is not information.
- **State the invariant, then enforce it in structure.** When a design relies on something being true, such as an item registered at most once, the data structure makes it true (a concrete key type, a guard) instead of leaving other code to assume it.

The order is invariant first, then the smallest structure that enforces it. Building a flexible structure first leaves the invariant unstated, and its consequences surface one at a time as bugs.
