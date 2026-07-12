# Writing Clear Proofs: Quantifiers, Connectives, and Structure

## 1. The core idea

A proof is a translation of logical structure into prose. Every phrase you write ("Let", "Suppose", "There exists"...) is doing a *specific logical job* — introducing a variable, asserting a hypothesis, or making a claim. If the reader can't tell which job a sentence is doing, the proof is unclear even if the math is correct.

The single most common source of subtle errors (including the kind you caught in that Ambiguous Strategic Classification paper) is **getting the order or scope of quantifiers wrong**. So we'll spend real time on that.

---

## 2. The vocabulary and exactly what each word does

| Phrase | Logical role | When to use it |
|---|---|---|
| **Let x be ...** | Introduces a variable you are about to reason about *generically* (arbitrary but fixed) | When you're proving a "for all x" statement — you fix one arbitrary instance and show the property holds, with no assumption beyond what's stated |
| **Fix ...** | Same as "Let", but emphasizes the variable stays constant for the rest of the argument | Parameters that persist across several steps (e.g. "Fix ε > 0 for the remainder of the proof") |
| **Given ...** | Refers to something already granted — either from the theorem's hypotheses, or introduced by you as an arbitrary instance you must handle | "Given a hypothesis class H..." (from theorem statement) or "Given ε > 0" (you're about to prove a ∀ε statement) |
| **Suppose / Assume** | Introduces a hypothesis for a conditional argument | Proving "if P then Q": assume P, derive Q. Also used to open a proof by contradiction: "Suppose, for contradiction, that ¬Q" |
| **There exists x such that P(x)** | An existential claim — you must produce or justify at least one witness | Proving existence: either construct x explicitly, or argue non-constructively (e.g. pigeonhole, compactness) |
| **For all x, P(x)** | A universal claim | Proving it: "Let x be arbitrary" then show P(x), with no special assumptions on x |
| **Such that** | Attaches a defining property to a variable just introduced | Always follows an existential or a construction: "there exists δ such that..." |
| **WLOG (without loss of generality)** | Signals you're using symmetry to only handle one case | When cases are interchangeable by relabeling (e.g. "WLOG assume a ≤ b") |
| **Choose / Set / Define** | You are *constructing* the witness for an existential claim | "Choose N = ⌈1/ε⌉" — an explicit, checkable choice |

**Rule of thumb:** "Let / Fix / Given" = you don't get to choose this, the adversary (or the theorem) hands it to you. "There exists / Choose / Set" = you get to choose this, and your choice may depend on everything handed to you so far.

---

## 3. Quantifier order — the part that actually causes bugs

This is the heart of it. **∀ and ∃ do not commute.** The order tells you *who chooses first* and *what later choices are allowed to depend on*.

### The classic contrast: pointwise vs. uniform

**Pointwise continuity at x₀:**
```
∀ε>0  ∃δ>0  such that  ∀x: |x−x₀|<δ ⟹ |f(x)−f(x₀)|<ε
```
Reading order = choosing order: adversary picks ε, **then you get to pick δ knowing ε**, then the statement must hold for all x. δ is allowed to depend on ε (and on x₀).

**Uniform continuity:**
```
∀ε>0  ∃δ>0  such that  ∀x ∀y: |x−y|<δ ⟹ |f(x)−f(y)|<ε
```
Same skeleton, but now δ must work for *every pair* x, y simultaneously — δ cannot secretly depend on where you are. This is a strictly stronger statement, and the only difference is **where the ∀x∀y sits relative to the ∃δ**.

### Why this is exactly your world (learning theory)

Uniform convergence bounds (VC dimension, Rademacher complexity) are precisely about this distinction:

- **Pointwise (weak, not useful for learning):** for a *fixed* h, with high probability over samples, the empirical risk is close to true risk.
  ```
  ∀h∈H  ∀ε>0  ∃N  such that  ∀n≥N: P(|R̂(h) − R(h)| > ε) < δ
  ```
- **Uniform (what you actually need for ERM to be justified):** with high probability, this holds *simultaneously for every h in H* — including the one your learning algorithm ends up picking after seeing the data.
  ```
  ∀ε>0 ∃N such that ∀n≥N: P( ∃h∈H: |R̂(h)−R(h)|>ε ) < δ
  ```
  i.e. the ∀h has to be *inside* the probability statement, not outside it. Swap that order and the bound says nothing about the hypothesis your algorithm actually chose, since the algorithm picks h *after* seeing the sample — so h is allowed to depend on the sample, which pointwise convergence doesn't protect against.

**This is also, structurally, a Stackelberg game** — which is very much your language already: whoever's quantifier comes first is the *leader* who commits, and whoever's comes second is the *follower* who best-responds knowing the leader's move. "∀x ∃y" reads exactly like "the principal commits to x, the agent best-responds with y knowing x." When you're translating a game-theoretic strategic classification statement into a formal proof, ask yourself: *who moves first in this quantifier, and is that the same player who moves first in the game?* If it's flipped, you've likely reproduced the min/max-swap bug.

### Negating quantified statements (essential for contradiction proofs)

```
¬(∀x P(x))  ≡  ∃x ¬P(x)
¬(∃x P(x))  ≡  ∀x ¬P(x)
```
Negation **flips every quantifier and pushes the ¬ onto the innermost predicate.** For nested statements, flip each layer in turn:
```
¬(∀x ∃y: P(x,y))  ≡  ∃x ∀y: ¬P(x,y)
```
This matters a lot for negative results (e.g. "no learner can achieve X against a strategic agent" style theorems) — the proof usually proceeds by writing out the negation carefully and then constructing the ∃x that breaks every candidate y.

---

## 4. Translating a quantifier chain into prose (mechanical procedure)

Given a formal statement, process quantifiers **left to right, in order**, and each one becomes a sentence:

```
Statement:  ∀ε>0  ∃N∈ℕ  such that  ∀n≥N:  |aₙ − a| < ε

Prose:
"Let ε > 0 be arbitrary.
 Choose N = [explicit formula in terms of ε].
 Let n ≥ N be arbitrary.
 [algebra showing |aₙ − a| < ε]."
```

Notice: every ∀ → "Let ... be arbitrary" (you don't choose it). Every ∃ → "Choose ..." (you do choose it, and you're allowed to use everything introduced so far — here, N is allowed to depend on ε, but not on n, which hasn't appeared yet).

**Getting this wrong looks like:** choosing N before ε is introduced, or letting N depend on n. Either is a proof bug, and it's the single most common one in first drafts of analysis-style ML proofs.

---

## 5. Proof structure templates

**Direct proof** (P ⟹ Q): "Assume P. [chain of implications]. Therefore Q."

**Contradiction**: "Suppose, for contradiction, that ¬Q. [derive something false, often using the negated-quantifier form of ¬Q]. This contradicts [X]. Hence Q."
- Use this when Q is a negative/impossibility statement (often the case for "no algorithm can achieve..." results), or when ¬Q gives you a concrete usable object.

**Contrapositive** (P ⟹ Q via ¬Q ⟹ ¬P): often cleaner than contradiction when ¬Q hands you a clean hypothesis to work with.

**Induction**: "Base case: show P(0). Inductive step: assume P(k) [inductive hypothesis], show P(k+1)." Be explicit about what's fixed (k, arbitrary) vs. assumed (P(k)).

**Existence by construction**: "Let [explicit object] = [construction]. We verify it satisfies [property]." Preferred whenever possible — a reader can check a specific object more easily than a non-constructive argument.

**Existence non-constructive** (pigeonhole, compactness, fixed-point theorems): state which theorem you're invoking and verify its hypotheses explicitly — this is exactly where Stackelberg/minimax existence proofs (e.g. via Kakutani or minimax duality) usually live in your area.

**Proof by cases**: "We consider two cases. Case 1: [condition]. ... Case 2: [condition]. ..." Make sure cases are exhaustive — say why.

---

## 6. Practical checklist for theoretical ML proofs specifically

- [ ] Every symbol is declared before use — say its type ("let f: X → ℝ be a hypothesis in class H") the first time it appears.
- [ ] For every "for all," ask: *is this reader-visible quantifier inside or outside a probability/expectation?* (This is exactly the uniform-vs-pointwise trap above — it's the single most common error class in learning-theory proofs.)
- [ ] For every existential, either construct the witness explicitly or name the theorem that guarantees it.
- [ ] When two quantifiers of different type appear together, **the order in your prose must match the logical dependency**, not just narrative convenience. If N depends on ε, introduce ε first, always.
- [ ] Before starting a contradiction/negative-result proof, write out the negation of the target statement explicitly (flip all quantifiers) — don't wing it mid-proof.
- [ ] Signpost the proof's shape up front for anything longer than half a page: "We proceed in two steps: first we show..., then..."
- [ ] If a lemma involves min/max or sup/inf nested with a quantifier, double check which one binds first — this is precisely the bug class you found in the Ambiguous Strategic Classification paper (a min/max swap silently reverses who's optimizing against whom, which is the same failure mode as swapping ∀/∃ order).

---

## 7. Worked mini-example (strategic-classification flavored)

**Claim:** For a strategic classifier f with cost function c, if the best-response set BR(x) is well-defined for every x, then there exists an equilibrium classifier that is optimal against fully-strategic agents.

**Formalized:**
```
∀x∈X, BR(x) ≠ ∅  ⟹  ∃f*∈H such that ∀x∈X: f* is optimal against BR(x)
```

**Prose proof skeleton:**
> Suppose BR(x) is nonempty for every x ∈ X (this is our hypothesis — a "Given"). We construct f* explicitly. Let x ∈ X be arbitrary. Define f*(x) = [construction using BR(x)]. We must show this choice is optimal against every strategic response; fix any competing classifier g ∈ H and show [inequality]... Since x was arbitrary, this holds for all x ∈ X, establishing the claim.

Notice the pattern: **Given → Choose (construction) → Let (arbitrary, for the ∀ inside the claim) → verify.** That order mirrors the logical structure exactly.

---

*One-line summary to keep pinned above your desk: every "Let/Fix/Given/Suppose" is something handed to you that you cannot control; every "There exists/Choose/Set" is something you get to pick, and your pick may use everything handed to you so far, in the order it was handed to you — never out of order.*
