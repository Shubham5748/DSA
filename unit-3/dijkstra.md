# Dijkstra's Algorithm — DAA Unit III (BCS503)

## Definition
Dijkstra's algorithm solves the **single-source shortest path** problem on a weighted graph with **non-negative edge weights**. Starting from a source vertex `s`, it finds the shortest distance from `s` to every other vertex. It is a **greedy** algorithm: at each step it finalises the unsettled vertex with the smallest tentative distance.

## Key Properties
- Works only when all edge weights are **≥ 0**. With a negative edge, a vertex already finalised might later get a shorter path, so the greedy choice fails — use Bellman-Ford instead.
- Maintains `dist[v]` (best known distance from source) and a predecessor `pred[v]` to reconstruct paths.
- Uses a **min-priority queue** keyed by `dist`.
- Once a vertex is extracted with the minimum `dist`, that distance is final (optimal substructure + cut property).
- Works for directed and undirected graphs.

## Algorithm / Pseudocode
```
DIJKSTRA(G, w, s):
    for each vertex v in G.V:
        dist[v] = ∞
        pred[v] = NIL
    dist[s] = 0
    Q = min-priority queue containing all vertices keyed by dist
    S = ∅                      // finalised vertices
    while Q is not empty:
        u = EXTRACT-MIN(Q)
        S = S ∪ {u}
        for each vertex v in G.Adj[u]:
            RELAX(u, v, w)

RELAX(u, v, w):
    if dist[v] > dist[u] + w(u, v):
        dist[v] = dist[u] + w(u, v)
        pred[v] = u
        DECREASE-KEY(Q, v, dist[v])
```

## Worked Example
Undirected graph, source `A`:
Edges: A–B (4), A–C (2), C–B (1), B–D (5), C–D (8), C–E (10), D–E (2), D–F (6), E–F (3)

| Step | Extracted | Relaxations that improve dist | dist (A,B,C,D,E,F) |
|------|-----------|-------------------------------|--------------------|
| init | — | dist[A]=0 | 0, ∞, ∞, ∞, ∞, ∞ |
| 1 | A (0) | B=4, C=2 | 0, 4, 2, ∞, ∞, ∞ |
| 2 | C (2) | B=2+1=3, D=10, E=12 | 0, 3, 2, 10, 12, ∞ |
| 3 | B (3) | D=3+5=8 | 0, 3, 2, 8, 12, ∞ |
| 4 | D (8) | E=8+2=10, F=14 | 0, 3, 2, 8, 10, 14 |
| 5 | E (10) | F=10+3=13 | 0, 3, 2, 8, 10, 13 |
| 6 | F (13) | — | 0, 3, 2, 8, 10, 13 |

Shortest distances from A: B=3 (A→C→B), C=2, D=8 (A→C→B→D), E=10 (…→D→E), F=13 (…→E→F).

## Complexity

| Implementation | Time | Space |
|----------------|------|-------|
| Adjacency matrix + array (no heap) | O(V²) | O(V) |
| Adjacency list + binary heap | O((V + E) log V) | O(V + E) |
| Adjacency list + Fibonacci heap | O(E + V log V) | O(V + E) |

Each vertex is extracted once (V extracts) and each edge is relaxed once (E relaxations / decrease-keys).

## PYQ-Style Note
AKTU PYQs commonly ask: *"Apply Dijkstra's algorithm to find shortest paths from source S in the given graph, showing dist and predecessor at each step"* (often 7–10 marks), or *"Why does Dijkstra fail with negative weights? Compare with Bellman-Ford."* In the exam, present a step table like the one above — extracted vertex, updated distances — and state the final paths using predecessors. Remember: Dijkstra is greedy and needs non-negative weights; Bellman-Ford is DP-based, handles negative edges (no negative cycle reachable), and runs in O(V·E).
