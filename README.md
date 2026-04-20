# The Daily Reflection Tree

A deterministic end-of-day reflection tool. No LLM at runtime. Built for the DeepThought Fellowship Assignment.

## Structure

```
/tree/
  reflection-tree.json     ← The complete tree (40 nodes)
  tree-diagram.md          ← Visual diagram (Mermaid flowchart)
write-up.md                ← Design rationale (2 pages)
README.md                  ← This file
```

## How to Read the Tree

The tree is a JSON file containing an array of nodes. Each node has:

| Field | Purpose |
|---|---|
| `id` | Unique identifier |
| `parentId` | Parent node (builds tree hierarchy) |
| `type` | Node behavior: start, question, decision, reflection, bridge, summary, end |
| `text` | What the employee sees. `{nodeId.answer}` gets replaced with earlier answers |
| `options` | For questions: pipe-separated choices. For decisions: routing rules |
| `target` | Hard jump to a specific node (used on bridge nodes) |
| `signal` | What this node records in state (e.g., `axis1:internal`) |

## Node Types

| Type | Interaction | What it does |
|---|---|---|
| `start` | None — auto-advances | Opens session |
| `question` | Employee picks one option | Core interaction |
| `decision` | None — invisible routing | Branches based on prior answers or signal tallies |
| `reflection` | Employee reads, clicks Continue | Shows insight based on path |
| `bridge` | None — auto-advances | Transitions between axes |
| `summary` | Employee reads | End-of-session synthesis |
| `end` | None | Closes session |

## How Decisions Work

Decision nodes use two types of routing rules in the `options` field:

**Answer-based routing:**
```
answer=Sunny — things mostly went my way|Cloudy — mixed bag:A1_Q1_HIGH
```
Reads: "If the previous answer was X or Y, go to node Z."

**Signal-based routing:**
```
signal=axis1.internal>=2:A1_R_INTERNAL
```
Reads: "If axis1.internal signal count is 2 or more, go to A1_R_INTERNAL."

## State / Signals

As the employee answers, the tree accumulates state:
- `axis1.internal` / `axis1.external` — tallied by question signals
- `axis2.contribution` / `axis2.entitlement`
- `axis3.altrocentric` / `axis3.self`
- Every answer stored by node ID for interpolation

## The Three Axes

| Axis | Spectrum | Psychology |
|---|---|---|
| 1 — Locus | Victim ↔ Victor | Rotter (1954), Dweck (2006) |
| 2 — Orientation | Entitlement ↔ Contribution | Campbell et al. (2004), Organ (1988) |
| 3 — Radius | Self-centric ↔ Altrocentric | Maslow (1969), Batson (2011) |

## Tree Stats

- **40 total nodes**
- **15 question nodes** (5 per axis)
- **11 decision nodes**
- **9 reflection nodes** (3 per axis)
- **2 bridge nodes**
- **Up to 27 distinct summary combinations**
