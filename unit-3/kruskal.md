# Kruskal's Algorithm — Minimum Spanning Tree (DAA Unit III, BCS503)

## Definition
Kruskal's algorithm finds a **Minimum Spanning Tree (MST)** of a connected, undirected, weighted graph: a set of `V - 1` edges that connects all `V` vertices with the minimum possible total weight and contains no cycle.

It is a **greedy** algorithm: it considers edges in increasing order of weight and accepts an edge only if it does not form a cycle with the edges already selected.

## Key Properties
- Works on undirected, weighted graphs; edge weights may be negative (unlike Dijkstra, Kruskal has no non-negativity requirement).
- Builds a **forest** that gradually merges into one tree — it does not grow a single tree from a source vertex (that is Prim's approach).
- Cycle detection is done efficiently with the **Disjoint Set Union (DSU / Union-Find)** data structure with union by rank and path compression.
- Correctness follows from the **cut property**: the lightest edge crossing any cut belongs to some MST. When Kruskal accepts an edge, it is the lightest edge crossing the cut between its two components.
- If the graph is disconnected, Kruskal produces a **minimum spanning forest** (one MST per component).
- The MST need not be unique when equal-weight edges exist; different tie-breaking can give different MSTs with the same total weight.

## Algorithm / Pseudocode
```
KRUSKAL(G):
    A = empty set                     // edges of the MST
    for each vertex v in G.V:
        MAKE-SET(v)                   // each vertex its own component
    sort G.E by weight in non-decreasing order
    for each edge (u, v) in sorted order:
        if FIND-SET(u) != FIND-SET(v):   // u and v in different components
            A = A union {(u, v)}
            UNION(u, v)
        // else: skip — adding (u, v) would form a cycle
    return A
```

DSU operations:
- `MAKE-SET(v)` — create a set containing only `v`.
- `FIND-SET(v)` — return the representative (root) of `v`'s set, compressing the path.
- `UNION(u, v)` — merge the two sets, attaching the smaller-rank root under the larger.

## Worked Example
Graph with vertices A, B, C, D, E and edges:

| Edge | Weight |
|------|--------|
| A–B | 1 |
| B–C | 2 |
| A–C | 3 |
| C–D | 4 |
| B–D | 5 |
| D–E | 6 |
| C–E | 7 |

Process edges in sorted order:

1. **A–B (1)** — different components → accept. Components: {A,B}, {C}, {D}, {E}
2. **B–C (2)** — different components → accept. Components: {A,B,C}, {D}, {E}
3. **A–C (3)** — A and C already in {A,B,C} → would form cycle A–B–C–A → **reject**
4. **C–D (4)** — different components → accept. Components: {A,B,C,D}, {E}
5. **B–D (5)** — same component → **reject**
6. **D–E (6)** — different components → accept. Components: {A,B,C,D,E}

MST edges: A–B, B–C, C–D, D–E → total weight = 1 + 2 + 4 + 6 = **13** (4 edges = V − 1 ✓).

## Complexity

| Step | Cost |
|------|------|
| Sorting edges | O(E log E) |
| DSU operations (2E finds + V−1 unions, with path compression + union by rank) | O(E α(V)) ≈ O(E) |
| **Total time** | **O(E log E)** = O(E log V), since E ≤ V² |
| Space | O(V + E) |

Here α(V) is the inverse Ackermann function, effectively a tiny constant for any practical input size.

## Prim vs Kruskal (quick revision)
| | Prim | Kruskal |
|---|---|---|
| Growth | One tree from a start vertex | Forest merging into one tree |
| Edge choice | Cheapest edge leaving the tree | Cheapest edge overall that avoids a cycle |
| Typical structure | Priority queue (min-heap) | Sorting + DSU |
| Better for | Dense graphs (with Fibonacci heap: O(E + V log V)) | Sparse graphs |

## PYQ-Style Note
A common AKTU question asks to *"find the MST using Kruskal's algorithm and state its time complexity"* for a given weighted graph. In the answer: list edges in sorted order, show accept/reject for each edge with the cycle reason for rejections, draw/list the final MST with total weight, and state O(E log E) dominated by sorting. Also be ready for the follow-up: *"Why does Kruskal's algorithm work?"* — answer with the cut property / greedy-choice argument, and mention DSU with path compression making cycle checks almost O(1) amortized.
