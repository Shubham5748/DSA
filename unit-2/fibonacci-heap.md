# Fibonacci Heap — DAA Unit II (AKTU BCS503)

## Definition

A **Fibonacci heap** is a collection of min-heap-ordered trees (a *forest*) that
supports mergeable-heap operations with very cheap **amortized** costs. Unlike a
binomial heap, its trees are not forced into a fixed shape: operations are done
lazily and the expensive cleanup (consolidation) is deferred until
`EXTRACT-MIN`. It is named after the Fibonacci numbers, which bound the size of
a subtree of a node of a given degree.

Each node stores: `key`, `degree` (number of children), `parent`, `child`
(one child pointer), `left`/`right` siblings (children form a circular doubly
linked list), and a boolean `mark`. The heap keeps a pointer `min` to the
minimum root and `n`, the number of nodes. Roots also form a circular doubly
linked list (the *root list*).

## Key properties

1. **Min-heap order:** every parent's key ≤ its children's keys, so the minimum
   is always one of the roots.
2. **Lazy structure:** `INSERT` and `UNION` just splice nodes into the root
   list — no restructuring at all.
3. **Mark bit:** a node is marked when it has lost one child since it was last
   made a child of another node. Losing a second child triggers a cut
   (cascading cut). This keeps trees shallow enough for the analysis.
4. **Degree bound:** the maximum degree of any node is `O(log n)`. Precisely, a
   node of degree `k` has a subtree of size at least `F_{k+2}` (the
   `(k+2)`-th Fibonacci number), so `k ≤ log_φ n` where `φ ≈ 1.618`.
5. **Consolidation:** after `EXTRACT-MIN`, roots of equal degree are linked
   until every root has a distinct degree, so the number of roots becomes
   `O(log n)`.

## Operations (pseudocode)

```text
INSERT(H, x)
    x.degree = 0; x.parent = NIL; x.child = NIL; x.mark = FALSE
    add x to the root list of H
    if H.min == NIL or x.key < H.min.key: H.min = x
    H.n = H.n + 1

UNION(H1, H2)
    concatenate the root lists of H1 and H2
    H.min = the smaller of H1.min and H2.min
    H.n = H1.n + H2.n

EXTRACT-MIN(H)
    z = H.min
    if z != NIL:
        add all children of z to the root list (their parent = NIL)
        remove z from the root list
        if z was the only root: H.min = NIL
        else: H.min = z.right; CONSOLIDATE(H)
        H.n = H.n - 1
    return z

CONSOLIDATE(H)                     // make root degrees distinct
    A[0..D(n)] = NIL               // D(n) = max degree = O(log n)
    for each root w in the root list:
        x = w; d = x.degree
        while A[d] != NIL:
            y = A[d]
            if x.key > y.key: swap x and y     // x keeps the smaller key
            LINK(H, y, x)                      // y becomes child of x
            A[d] = NIL; d = d + 1
        A[d] = x
    rebuild the root list from A; set H.min to the smallest root

DECREASE-KEY(H, x, k)              // assumes k <= x.key
    x.key = k
    y = x.parent
    if y != NIL and x.key < y.key:
        CUT(H, x, y)               // move x to the root list, x.mark = FALSE
        CASCADING-CUT(H, y)
    if x.key < H.min.key: H.min = x

CASCADING-CUT(H, y)
    z = y.parent
    if z != NIL:
        if y.mark == FALSE: y.mark = TRUE      // first child lost: just mark
        else: CUT(H, y, z); CASCADING-CUT(H, z) // second loss: cut and recurse
```

`DELETE(H, x)` is done as `DECREASE-KEY(H, x, -∞)` followed by
`EXTRACT-MIN(H)`.

## Worked example

Insert keys `7, 3, 18, 5, 12` one by one. Each insert just adds a root, so the
root list is `7 — 3 — 18 — 5 — 12` (circular) and `min` points to `3`. All
roots have degree 0; no linking has happened yet.

Now `EXTRACT-MIN` removes `3`. Remaining roots: `7, 18, 5, 12`, all degree 0.
Consolidation links equal-degree roots (smaller key becomes parent):

- `7` and `18` (both degree 0) → `7` parent of `18`; `7` now degree 1.
- `5` and `12` (both degree 0) → `5` parent of `12`; `5` now degree 1.
- `7` and `5` (both degree 1) → `5` parent of `7`; `5` now degree 2,
  children `12` and `7` (and `7` still has child `18`).

Result: one tree rooted at `5` (the new `min`), degree 2, with children `12`
and `7`; `7` has child `18`. Heap order holds: `5 ≤ 12`, `5 ≤ 7 ≤ 18`. ✔

Next, `DECREASE-KEY` on `18 → 4`: `4 < 7` (its parent), so `18` is cut to the
root list and `7` gets marked. Since `4 < 5`, `min` now points to `4`. The
root list is `5 — 4`. If `7` later loses its other child situation (a second
cut below it), `7` itself would be cut to the root list by cascading cut.

## Complexity (amortized)

| Operation        | Fibonacci heap | Binomial heap | Binary heap |
|------------------|---------------:|--------------:|------------:|
| INSERT           | O(1)           | O(log n)      | O(log n)    |
| MINIMUM          | O(1)           | O(log n)      | O(1)        |
| UNION (merge)    | O(1)           | O(log n)      | O(n)        |
| EXTRACT-MIN      | O(log n)       | O(log n)      | O(log n)    |
| DECREASE-KEY     | O(1)           | O(log n)      | O(log n)    |
| DELETE           | O(log n)       | O(log n)      | O(log n)    |

The O(1) amortized `DECREASE-KEY` is the big win: it improves Dijkstra's
algorithm to `O(E + V log V)` and Prim's MST algorithm to `O(E + V log V)`,
versus `O(E log V)` with a binary heap.

## PYQ-style note

> **Q:** Explain Fibonacci heap with its operations and amortized complexities.
> Why is it called "Fibonacci"? *(AKTU-style, Unit II)*
>
> **Answer skeleton:** define the forest of min-heap-ordered trees with root
> list, `min` pointer and mark bits → explain lazy insert/union → extract-min
> with consolidation (link equal-degree roots) → decrease-key with cut and
> cascading cut → state the degree bound: subtree of a degree-`k` node has
> size ≥ `F_{k+2}`, hence max degree `O(log n)` — this Fibonacci-number bound
> is where the name comes from → give the amortized table above and mention
> the Dijkstra/Prim improvement. Common trap: complexities are **amortized**,
> not worst-case per operation; a single `EXTRACT-MIN` can cost O(n) if many
> roots have piled up.
