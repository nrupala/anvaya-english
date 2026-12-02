# Demo — the Gettysburg Address, mapped

Anvaya English run end to end, in the open, on prose instead of code:
Abraham Lincoln's Gettysburg Address (the Bliss copy, 1863 — public
domain), turned into a queryable graph by the shipped tooling and
nothing else.

## Files

- `source.txt` — the text, exactly as fed to the tool.
- `address.snapshot.json` — the snapshot the ingest companion emitted
  (`profile_id: "english"`, claims-class).
- `map.svg` — the map, drawn by Codetopo's own renderer (see the
  layout note below).
- `map.png` — the same map rasterised at 2× (CairoSVG) for previews.

## How it was made

Tooling, all shipped: the ingest companion in
[nrupala/codetopo](https://github.com/nrupala/codetopo)
(`tools/english-ingest`) and the Codetopo CLI built from the same
repo at `e16e00a485f13044051b35028bfec461e79ce051` (`codetopo 0.10.0`).
The parser is the pinned one — spaCy 3.8.18 / en_core_web_md 3.8.0 —
and the companion verified both versions at run time, as it is built
to do.

The map was re-rendered on 2026-12-02 with the CLI built from
codetopo main at `d7e01651b11e689b26947fffb6c17043d904247f`, after
the store profile-stamp fix landed (PR #177 — see the layout note
below). The ingest, restore, stats and rank outputs are unchanged
from the 2026-12-01 run: same snapshot, same graph, same numbers.

```sh
cargo build --release -p codetopo-cli
cd tools/english-ingest
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
.venv/bin/python -m spacy download en_core_web_md
.venv/bin/python english_ingest.py source.txt --out address.snapshot.json

codetopo restore --snapshot address.snapshot.json --db demo.db --allow-unverified
codetopo stats --db demo.db
codetopo rank --db demo.db --by fan-in --limit 10
codetopo render --db demo.db --scope structure --svg map.svg
```

## What the tools returned

The companion's own line on this text:

> 122 nodes {document: 1, sentence: 10, predicate: 43, entity: 68},
> 216 grammar edges, 0 claim edges

The snapshot's edge kinds: `contains` 121 · `subject-of` 31 ·
`object-of` 26 · `clause-of` 21 · `modifier-of` 9 ·
`coordinated-with` 7 · `complement-of` 1.

Restore reported 122 nodes / 216 edges. One honesty note on that
step: this snapshot carries no proof certificate, so the restore ran
on audit-chain verification alone — the CLI printed exactly that
warning, and it is recorded here rather than smoothed over.

`stats` on the restored graph: **nodes: 122 · edges: 216** (its
per-kind listing shows the containment kind, `contains: 121`; the
full kind breakdown above is the snapshot's own).

`rank --by fan-in` ranked 55 symbols. Its method, in the tool's own
words: *fan-in (Henry & Kafura 1981): the number of incoming
dependency edges*. The top of the table:

| fan-in | node | kind | label |
|---|---|---|---|
| 5 | s10:v63 | predicate | have |
| 4 | s1:v8 | predicate | brought |
| 4 | s6:v15 | predicate | consecrate (negated) |
| 3 | s10:e17 | entity | that government |
| 3 | s10:v1 | predicate | is |
| 3 | s10:v32 | predicate | gave |
| 3 | s2:v3 | predicate | engaged |
| 3 | s7:v13 | predicate | consecrated |
| 3 | s9:v1 | predicate | is |
| 2 | s10:v23 | predicate | take |

Read plainly: the closing sentence (S10 — "It is rather for us to be
here dedicated to the great task remaining before us…") carries the
graph's centre of weight. Five of the top ten nodes are its, and the
single most-connected node in the Address is its predicate **have** —
*shall have a new birth of freedom*.

## Reading the map

The document sits at the top. Below it, one column per sentence —
the clustered containment layout: each sentence's entities (green)
and predicates (amber) are banded in that sentence's own column,
in reading order down the column. The columns stand in node-id
order (S1, S10, S2 … S9). One column runs far longer than the
rest: S10, the closing sentence, holds 34 of the graph's 122 nodes
(12 predicates, 22 entities) — the same centre of weight the
fan-in table above reports, now visible as a column of boxes
running down the page.

## The layout note — the named limit, fixed

The english profile's preferred drawing is the clustered containment
layout (each sentence's words banded under their sentence), and it
is what `map.svg` now is. It was not reachable when this demo first
shipped on 2026-12-01: every render route loads graphs through
`codetopo-store`, whose `load_graph` then stamped every restored
graph with the code profile (`crates/codetopo-store/src/lib.rs`),
so the structure scope returned 0 nodes for an english graph and
the December map had to be the force layout instead. That was the
store profile-stamp limit, named open since the profile shipped
(PR #171).

The fix landed as synthesis-loop cycle 3 — codetopo PR #177,
merged 2026-12-02: the store now persists the graph's profile
stamp (profile id, version, graph class) and restores it, and a
stamp it cannot resolve is refused loudly rather than silently
replaced. Restored through the store at the commit above, this
snapshot renders in the structure scope at the full 122 nodes /
216 edges (layout spec: width 10, height 36 — the document, ten
sentence columns, and their words beneath them).

No repair was made to this drawing file: the layered renderer
emits a well-formed four-value `viewBox` (`0 0 2148 2022`),
checked on the shipped file. The three-value `viewBox` defect
recorded in the 2026-12-01 version of this page belonged to the
force renderer; this map does not use it.

## Honesty block

- This graph is **claims-class**, like every Anvaya English graph.
- Its grammar edges are **inference**: a pinned statistical parser's
  reading, each edge stamped with the parser's identity in `method`
  and the spaCy dependency relation in `dep`. They are measurements
  with an error rate, not extracted truths.
- The companion emitted **0 claim edges**. No cross-sentence reading
  — no pronoun resolution, no thesis claim — is in this graph at
  all. That floor is added by a reading agent, labelled, or it is
  not there.
- The product's published accuracy — **86.9%** (119/137 relations) —
  belongs to the audited fixture paragraph in
  [docs/english-accuracy.md](https://github.com/nrupala/codetopo/blob/main/docs/english-accuracy.md).
  It is **not** a measurement of this text. Nobody has audited the
  Address graph relation by relation; this page is a demonstration
  of the pipeline on famous prose, not a score for it.

## State

Release gate: NOT RUN. Guardian Mesh: NOT RUN. This demo is a public
demonstration of the built profile — Anvaya English is not yet a
certified release, and nothing here is a sales claim.
