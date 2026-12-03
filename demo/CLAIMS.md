# The claim layer — `address.claims.snapshot.json`

The same Gettysburg Address graph as `address.snapshot.json` — the
same 122 nodes and the same 216 grammar edges, byte-identical — plus
**37 claim edges**: the cross-sentence layer the parser cannot emit.
Restore it the same way (`codetopo restore --allow-unverified`); the
store stamps it `english`, claims-bearing, provenance
`{inference: 216, declared_claim: 37}`.

## What a claim is

A claim edge is a reading agent's **declared interpretation**, in one
of the english profile's four claim kinds:

- `same-entity` — two mentions are the same entity (coreference).
- `frames` — a sentence frames the problem another sentence answers.
- `supports` — a sentence is evidence or elaboration for another.
- `states-thesis-of` — a sentence states the thesis of the whole.

Every claim edge carries two required attributes:

- **claimant** — the agent that declares the claim, by name.
- **basis** — the written grounds, checkable against the text.

A claim edge without a claimant or a basis is refused wherever edges
are admitted. A claim is not a measurement and not a fact: it is a
labelled reading that a reader can inspect, dispute, and trace to its
author. That labelling is the product's integrity — nothing in this
file presents a claim as a truth.

## How this layer was made (synthesis loop, cycle E1)

Two model lanes worked the loop under a certifying seat:

1. **Forecast first.** Before any claim was added, the proposing
   lane (DeepSeek) wrote numbered predictions of the layer's effects
   (below), scored afterwards against the measured after-state.
2. **Proposal.** DeepSeek proposed 36 claim edges over the grammar
   graph (32 of them survive, 4 as direction-corrected — see the
   cycle record).
3. **Adversarial review.** Gemini challenged every claim against the
   text: it killed a non-identity (a cause is not a devotion), two
   kind violations, and the proposed thesis sentence; it added five
   claims the proposer had missed (the `we` of S8, "those" and "who"
   of S4, the "who" of S9, and its own thesis claim).
4. **Counter-review.** DeepSeek conceded all three kills, supplied
   four of the five direction corrections, killed one of Gemini's
   additions by the same standard Gemini had applied to it (the
   devotion identity), and contested the thesis — recorded below.
5. **Certification.** The seat applied the surviving set, measured
   before/after through the store, and settled the one open dispute
   by the text.

Surviving claims by kind: 27 `same-entity` · 6 `supports` ·
3 `frames` · 1 `states-thesis-of`. By claimant: DeepSeek 32 ·
Gemini 5.

## What the layer changes in the map's answers

Before the claims, **no path existed between any two mentions in
different sentences** — the grammar graph connects a sentence's words
to each other and to nothing else. After:

| Path query | Before | After |
|---|---|---|
| "that nation" (S2) → "this nation" (S10) | no path | 1 hop, same-entity |
| "that nation" (S4) → "that nation" (S2) | no path | 1 hop, same-entity |
| "The brave men" (S7) → "these dead" (S10) | no path | 1 hop, same-entity |
| "a great battle-field" (S3) → "this ground" (S6) | no path | 2 hops, same-entity |
| "a great civil war" (S2) → "that war" (S3) | no path | 1 hop, same-entity |
| "they" (S9) → "The brave men" (S7) | no path | 1 hop, same-entity |

And the ranking turns over. By fan-in, the grammar-only map is
headed by predicates ("have" 5, "brought" 4). With the claim layer,
the two referent chains the Address is built on take the top:
**"we" (S2) at 12** and **"The brave men" (S7) at 8** — the speakers
and the fallen, ahead of every verb. Codetopo's own diff of the two
snapshots reads: +37 edges, 0 removed, 0 nodes changed.

## Forecast vs actual (the proposing lane's predictions, scored)

- **Paths: 7/7.** Every predicted path exists, at the predicted hop
  count, over same-entity edges.
- **Fan-in: 25/34 predicted values exact.** Of the 9 misses, 5 trace
  to the review itself (direction fixes and additions changed the
  applied set after the forecast was written) and 4 were the
  forecast's own internal errors — it undercounted its own `we`
  chain (predicted 6 incoming, proposed 11, applied 12) and
  predicted 42 claims against the 36 it actually filed.
- **Totals: missed.** Predicted 42 claims / 258 edges; applied
  37 claims / 253 edges.

## The thesis dispute (disclosed, not hidden)

The single `states-thesis-of` edge — S10 → doc — is Gemini's claim,
and it was contested. DeepSeek held that S1 states the thesis (the
proposition of equality the speech vindicates) and S10 is its
conclusion. The certifying seat settled it for S10 by the text: S1
is past-tense narration of the fathers' act — the proposition is a
premise the speech inherits — while what the speech itself asserts
stands in S10: "that this nation, under God, shall have a new birth
of freedom — and that government of the people, by the people, for
the people, shall not perish from the earth." The minority reading
is on record in the cycle log; the claim in the graph names its
claimant either way, which is what the discipline is for.

## The honesty block

- This graph is **claims-class**. Its grammar edges are inference
  from a pinned statistical parser (spaCy 3.8.18 /
  en_core_web_md 3.8.0); its claim edges are declared claims by the
  two named model agents, adversarially reviewed as above.
- The published accuracy figure (86.9%) belongs to the audited
  fixture paragraph in the engine's `docs/english-accuracy.md` —
  **not** to this text. This page is a demonstration of the claim
  layer and its discipline, not a measurement of this text.
- One direction correction and one basis citation were repaired at
  certification and are disclosed in the cycle record
  (`SYNTHESIS-LOOP-2026-12-02`, cycle E1); no claim was silently
  altered.
