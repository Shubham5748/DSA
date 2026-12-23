# Prim's Algorithm (DAA Unit III — BCS503)

## Definition
Prim's algorithm finds a **Minimum Spanning Tree (MST)** of a connected, undirected, weighted graph: a set of `V - 1` edges that connects all vertices, contains no cycle, and has the smallest possible total weight. It is a **greedy** algorithm that grows one tree, starting from an arbitrary root, by repeatedly adding the cheapest edge that connects a vertex outside the tree to a vertex inside it.

## Key Properties
- **One growing tree:** unlike Kruskal's algorithm, which builds a forest and merges components, Prim's maintains a single tree `T` at every step (plus the set of vertices not yet in `T`).
- **Cut property (why greedy works):** for any cut `(S, V - S)` of the graph, a minimum-weight edge crossing that cut belongs to some MST. Prim's applies this with `S` = vertices already in the tree, so each edge it adds is safe.
- **`key[v]`:** the minimum weight of any edge connecting vertex `v` (outside the tree) to the tree; `key[v] = ∞` if no such edge is known yet. `parent[v]` records which tree vertex gives that minimum edge.
- **Relaxation:** when a vertex `u` joins the tree, every edge `(u, v)` with `v` outside is checked; if `w(u, v) < key[v]`, then `key[v]` and `parent[v]` are updated.
- **Graph requirements:** the graph must be undirected and connected for a spanning tree to exist. Negative edge weights are allowed (Prim's only compares edge weights, unlike Dijkstra's shortest-path algorithm). If the graph is disconnected, Prim's produces a minimum spanning forest, one tree per component.
- **Not unique:** if several edges share the same minimum weight, different tie-breaking choices can give different MSTs, all with the same total weight.

## Algorithm / Pseudocode
```
Prim(G, w, root):
    for each vertex v in G:
        key[v] = ∞
        parent[v] = NIL
        inTree[v] = false
    key[root] = 0
    Q = priority queue of all vertices, ordered by key

    while Q is not empty:
        u = Extract-Min(Q)          # cheapest vertex to connect next
        inTree[u] = true
        for each edge (u, v) in G:
            if not inTree[v] and w(u, v) < key[v]:
                key[v] = w(u, v)
                parent[v] = u
                Decrease-Key(Q, v, key[v])

    MST edges = { (parent[v], v) for all v != root }
    MST weight = sum of key[v] for all v != root
```

## Worked Example
Graph with vertices `A, B, C, D, E` and edges:
`A-B = 2`, `A-C = 3`, `B-C = 1`, `B-D = 4`, `C-D = 5`, `C-E = 6`, `D-E = 2`.

Start Prim's from root `A` (`key[A] = 0`, all others `∞`):

| Step | Extracted | Relaxation updates | Tree edges so far |
|---|---|---|---|
| 1 | `A` (key 0) | `key[B] = 2` via A, `key[C] = 3` via A | — |
| 2 | `B` (key 2) | `B-C = 1 < 3` → `key[C] = 1` via B; `key[D] = 4` via B | `A-B (2)` |
| 3 | `C` (key 1) | `C-D = 5` not < 4, no change; `key[E] = 6` via C | `A-B (2)`, `B-C (1)` |
| 4 | `D` (key 4) | `D-E = 2 < 6` → `key[E] = 2` via D | `A-B (2)`, `B-C (1)`, `B-D (4)` |
| 5 | `E` (key 2) | — | `A-B (2)`, `B-C (1)`, `B-D (4)`, `D-E (2)` |

MST total weight = `2 + 1 + 4 + 2 = 9`, using `V - 1 = 4` edges and connecting all 5 vertices with no cycle. ✓

Note step 3: edge `C-D (5)` is skipped because `D` is already reachable more cheaply through `B`; adding both `B-D` and `C-D` would also risk a cycle once `B` and `C` are in the tree.

## Complexity
| Implementation | Time | Reason |
|---|---|---|
| Adjacency matrix + simple array scan for min key | O(V²) | Each of the `V` extractions scans all vertices to find the minimum key; relaxation over a matrix row is also O(V) per extraction. Best choice for dense graphs. |
| Adjacency list + binary heap | O(E log V) | Each edge can cause one Decrease-Key (O(log V)) and there are `V` Extract-Min operations; since `E ≥ V - 1` in a connected graph, this simplifies to O(E log V). |
| Adjacency list + Fibonacci heap | O(E + V log V) | Decrease-Key is O(1) amortized, so only the `V` Extract-Min operations cost O(log V) each. |
| Auxiliary space | O(V) | Arrays for `key`, `parent`, `inTree`, plus the priority queue (excluding the graph itself). |

## PYQ-Style Note
A recurring AKTU pattern asks to *"find the MST using Prim's algorithm, showing the key and parent values at each step"* and, in the same question, to compare with Kruskal's algorithm. In the answer: (1) state the cut property as the correctness justification — do not just run the steps; (2) show the `key`/`parent` table after each Extract-Min, as above; (3) finish with the MST edge list and total weight, and sanity-check that the edge count is exactly `V - 1`. For the comparison: Prim's grows **one tree** and suits **dense** graphs (O(V²) with a matrix, no heap needed), while Kruskal's sorts all edges first (O(E log E)) and merges a **forest** using disjoint-set union, which suits **sparse** graphs. A common trap is running Prim's on a directed graph or confusing `key[v]` (cheapest single edge into the tree) with Dijkstra's `dist[v]` (cheapest whole path from the source) — the pseudocode looks similar, but the meaning of the key is different.
