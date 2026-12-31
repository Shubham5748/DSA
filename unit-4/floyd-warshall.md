# Floyd-Warshall Algorithm (DAA Unit IV)

## Definition
Floyd-Warshall is a dynamic-programming algorithm that finds the **shortest paths between every pair of vertices** (all-pairs shortest paths) in a weighted directed graph. It works with negative edge weights, provided there is **no negative-weight cycle**.

## Key Properties
- **Paradigm:** Dynamic programming — build the answer by allowing more and more intermediate vertices.
- **Optimal substructure:** A shortest path from *i* to *j* either does not pass through vertex *k*, or it goes *i → k → j*; whichever is shorter wins.
- **Recurrence:** `D^k[i][j] = min(D^{k-1}[i][j], D^{k-1}[i][k] + D^{k-1}[k][j])`, where `D^k` allows intermediate vertices from `{1..k}`.
- **Negative edges:** Allowed. A negative value on the diagonal `D[i][i] < 0` after the algorithm signals a negative-weight cycle.
- **In-place update:** A single matrix can be updated in place because `D[i][k]` and `D[k][j]` do not improve during iteration *k* (assuming no negative cycle).

## Algorithm / Pseudocode
```
FLOYD-WARSHALL(W):            // W = weight matrix, W[i][i] = 0, ∞ if no edge
    D = W
    for k = 1 to n:           // intermediate vertex
        for i = 1 to n:
            for j = 1 to n:
                if D[i][k] + D[k][j] < D[i][j]:
                    D[i][j] = D[i][k] + D[k][j]
    return D
```
**Loop order matters:** `k` must be the outermost loop. Putting `k` innermost gives a different (incorrect) recurrence.

## Worked Example
Graph with vertices 1–4 and edges: 1→2 (3), 1→4 (7), 2→1 (8), 2→3 (2), 3→1 (5), 3→4 (1), 4→1 (2).

Initial matrix D⁰:
```
      1    2    3    4
1  [  0    3    ∞    7 ]
2  [  8    0    2    ∞ ]
3  [  5    ∞    0    1 ]
4  [  2    ∞    ∞    0 ]
```
- **k = 1:** paths via 1 improve: 2→4 = 8+7 = 15, 3→2 = 5+3 = 8, 4→2 = 2+3 = 5, 4→4 stays 0 (2+7=9 > 0).
- **k = 2:** via 2: 1→3 = 3+2 = 5, 4→3 = 5+2 = 7, 4→1 stays 2 (5+8 > 2).
- **k = 3:** via 3: 1→4 = 5+1 = 6 (better than 7), 2→4 = 2+1 = 3, 2→1 = 2+5 = 7 (better than 8).
- **k = 4:** via 4: 3→1 = 1+2 = 3 (better than 5), 3→2 = 1+5 = 6, 2→1 stays 7 (3+2 = 5? wait — 2→4 is now 3, so 2→4→1 = 3+2 = 5, better than 7).

Final matrix D:
```
      1    2    3    4
1  [  0    3    5    6 ]
2  [  5    0    2    3 ]
3  [  3    6    0    1 ]
4  [  2    5    7    0 ]
```
Check one entry: 2→1 shortest is 2→3→4→1 = 2+1+2 = 5 ✓. 4→3 shortest is 4→1→2→3 = 2+3+2 = 7 ✓.

## Complexity
| Aspect | Complexity |
|---|---|
| Time | Θ(n³) — three nested loops |
| Space | Θ(n²) — one distance matrix (Θ(n²) more if a predecessor matrix is kept for path reconstruction) |
| Negative edges | Yes (no negative cycle) |
| Graph type | Directed (undirected = two directed edges) |

## PYQ-Style Note
AKTU PYQs commonly ask: *"Apply Floyd-Warshall on the given graph and show the distance matrix after each iteration"* and *"Compare Floyd-Warshall with Dijkstra and Bellman-Ford."* Key comparison points: Dijkstra = single source, non-negative weights, O((V+E) log V); Bellman-Ford = single source, negative weights allowed, O(VE); Floyd-Warshall = all pairs, negative weights allowed, Θ(V³). In the exam, write the matrix after **each k** (not just the final one) — step marks are given for intermediate matrices. Also remember the transitive-closure variant: replace `min/+` with `OR/AND` to check reachability in Θ(n³).
