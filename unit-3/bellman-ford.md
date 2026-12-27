# Bellman-Ford Algorithm (DAA Unit III — BCS503)

## Definition

The Bellman-Ford algorithm solves the **single-source shortest path** problem on a
weighted directed graph `G = (V, E)` with weight function `w : E → R`. Unlike
Dijkstra's algorithm, edge weights **may be negative**. Given a source `s`, it
computes the shortest-path distance `δ(s, v)` for every vertex `v`, provided no
negative-weight cycle is reachable from `s`. If such a cycle exists, the algorithm
**detects and reports it** instead of returning distances.

It is based on repeated **edge relaxation**: after `i` full passes over all edges,
every shortest path using at most `i` edges has been found.

## Key Properties

- Handles **negative edge weights** (Dijkstra does not).
- Detects **negative-weight cycles** reachable from the source.
- A shortest simple path has at most `|V| − 1` edges, so `|V| − 1` relaxation
  passes are enough; one extra pass is used only for cycle detection.
- Maintains a predecessor `π[v]` so an actual shortest path (not just its length)
  can be reconstructed.
- Applied to directed graphs: an undirected edge `(u, v)` modelled as two arcs
  makes a single negative undirected edge a negative cycle of length 2.
- Not greedy: no vertex is ever finalised early, which is exactly why negative
  edges cannot break it the way they break Dijkstra.

## Algorithm (CLRS-style pseudocode)

```
BELLMAN-FORD(G, w, s)
1  INITIALIZE-SINGLE-SOURCE(G, s)     // d[s] = 0, d[v] = ∞, π[v] = NIL
2  for i = 1 to |V| − 1
3      for each edge (u, v) ∈ E
4          RELAX(u, v, w)            // if d[v] > d[u] + w(u,v): update d[v], π[v]
5  for each edge (u, v) ∈ E
6      if d[v] > d[u] + w(u, v)
7          return FALSE              // negative-weight cycle reachable from s
8  return TRUE
```

`RELAX(u, v, w)`: if `d[v] > d[u] + w(u, v)`, set `d[v] = d[u] + w(u, v)` and
`π[v] = u`.

**Why it works (proof sketch for exams):** Let `p = ⟨v0 = s, v1, …, vk = v⟩` be a
shortest path with `k ≤ |V| − 1` edges. After the 1st pass, `d[v1] = δ(s, v1)`;
after the 2nd, `d[v2] = δ(s, v2)`, and so on — each pass extends correct distances
by at least one more edge (path-relaxation property). After `|V| − 1` passes all
`d[v] = δ(s, v)`. If an edge can still be relaxed afterwards, some path keeps
getting shorter, which is only possible around a negative cycle.

## Worked Example

Vertices `s, a, b, c, d` (note the negative edges `a → b` and `c → d`):

| Edge | Weight |
|------|--------|
| s → a | 4 |
| s → b | 5 |
| s → d | 10 |
| a → b | −3 |
| a → c | 2 |
| b → c | 3 |
| b → d | 4 |
| c → d | −2 |

Relax the edges in the order `c→d, b→c, b→d, a→b, a→c, s→a, s→b, s→d`
(intermediate values depend on edge order; final distances do not).
`|V| − 1 = 4` passes:

| Pass | d[s] | d[a] | d[b] | d[c] | d[d] | What improved |
|------|------|------|------|------|------|---------------|
| init | 0 | ∞ | ∞ | ∞ | ∞ | — |
| 1 | 0 | 4 | 5 | ∞ | 10 | direct edges from `s` |
| 2 | 0 | 4 | 1 | 6 | 9 | `b` via `a` (4−3), `c` via `a`, `d` via old `b` |
| 3 | 0 | 4 | 1 | 4 | 4 | `c` via `b` (1+3), `d` via old `c` (6−2) |
| 4 | 0 | 4 | 1 | 4 | 2 | `d` via `c` (4−2) |

Detection pass: no edge can be relaxed further, so there is **no negative cycle**
and the distances are final:

| Vertex | Shortest distance from s | Shortest path |
|--------|--------------------------|---------------|
| s | 0 | s |
| a | 4 | s → a |
| b | 1 | s → a → b (4 − 3) |
| c | 4 | s → a → b → c (4 − 3 + 3) |
| d | 2 | s → a → b → c → d (4 − 3 + 3 − 2) |

Note how the negative edges make the long path to `d` (weight 2) beat the direct
edge `s → d` (weight 10) — the situation Dijkstra would mishandle, because it
would finalise `b` at distance 5 before discovering the cheaper route through `a`.

**Negative-cycle check:** if an edge such as `d → b` with weight `−4` were added,
the cycle `b → c → d → b` would total `3 + (−2) + (−4) = −3 < 0`; distances
around it would keep dropping every pass, the detection pass would still find a
relaxable edge, and the algorithm would return FALSE.

## Complexity

| Measure | Complexity | Reason |
|---------|------------|--------|
| Time | `O(V · E)` | `|V| − 1` passes × `|E|` relaxations, each `O(1)` |
| Time (dense graph) | `O(V³)` | `E = Θ(V²)` |
| Space | `O(V)` | distance + predecessor arrays (beyond storing the graph) |

Comparison: Dijkstra with a binary heap is `O(E log V)` but requires
non-negative weights; Bellman-Ford is slower yet general, and is the standard
choice when negative edges or negative-cycle detection matter (e.g. currency
arbitrage detection, distance-vector routing such as RIP).

## PYQ-Style Note

AKTU PYQs repeatedly ask: *"Explain Bellman-Ford algorithm with example. How does
it detect negative-weight cycles? Compare with Dijkstra's algorithm."* Answer
structure that scores: (1) state the problem and that negative weights are allowed,
(2) write the relaxation-based pseudocode, (3) run a small example pass-by-pass in
a table (state your edge order, since intermediate values depend on it), (4) prove
`|V| − 1` passes suffice via the at-most-`|V| − 1`-edges argument, (5) explain the
extra detection pass, and (6) finish with `O(VE)` vs Dijkstra's `O(E log V)` and
when each is applicable. A common follow-up: *"Can Bellman-Ford be used on
undirected graphs with negative edges?"* — No, a single negative undirected edge
forms a negative cycle of length 2.
