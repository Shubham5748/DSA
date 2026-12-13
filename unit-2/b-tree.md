# B-Tree (DAA Unit II)

> AKTU BCS503, Semester V — Advanced Data Structures

## Definition

A **B-tree** is a self-balancing, multi-way search tree designed for systems
that read and write large blocks of data (disks, databases, file systems).
Unlike a binary search tree, each node can hold many keys and many children,
so the tree stays very shallow and the number of disk accesses per operation
stays small.

## Key Properties

For a B-tree of **minimum degree `t`** (`t >= 2`):

1. Every node stores its keys in sorted order. A node with `k` keys has
   `k + 1` children (if it is not a leaf).
2. Every node except the root has at least `t - 1` keys and at most
   `2t - 1` keys. Equivalently, every internal node except the root has
   between `t` and `2t` children.
3. The root has at least 1 key (if the tree is non-empty) and at most
   `2t - 1` keys.
4. All leaves are at the **same depth** — the tree is perfectly height-balanced.
5. Search-tree property: for a node with keys `k1 < k2 < ... < km`, all keys in
   the child subtree before `ki` are `< ki`, and all keys in the child subtree
   after `ki` are `> ki`.
6. Height bound: for `n` keys, `h <= log_t((n + 1) / 2)`. With large `t`
   (hundreds of keys per node on disk), even millions of keys need only
   3–4 levels.

## Search

Search generalises binary search tree search: scan the keys in the current
node, then descend into the one child whose range contains the target.

```text
B-TREE-SEARCH(x, k):
    i = 1
    while i <= x.n and k > x.key[i]:
        i = i + 1
    if i <= x.n and k == x.key[i]:
        return (x, i)              // found
    if x is a leaf:
        return NIL                 // not present
    else:
        DISK-READ(x.child[i])
        return B-TREE-SEARCH(x.child[i], k)
```

## Insertion

Insertion always happens at a leaf, but a full node (`2t - 1` keys) is
**split before descending into it**, so the tree never needs to backtrack:

1. If the root is full, split it first — the median key moves up into a new
   root. This is the only way the height grows (upward, keeping leaves level).
2. Descend toward the correct leaf. Whenever the child you are about to enter
   is full, split it: the median key moves up into the parent, the smaller
   half stays in the old node, the larger half goes to a new sibling.
3. Insert the new key into the (now non-full) leaf in sorted order.

```text
B-TREE-SPLIT-CHILD(x, i):        // x.child[i] is full (2t - 1 keys)
    y = x.child[i]
    z = new node
    z.keys = y.keys[t+1 .. 2t-1]     // upper half moves to z
    z.children = y.children[t+1 .. 2t] (if y is internal)
    y.keys = y.keys[1 .. t-1]        // lower half stays in y
    insert y.key[t] into x at position i   // median moves up
    insert z into x.children at position i+1
```

## Deletion (idea)

Deletion is the mirror image: never descend into a node with only `t - 1`
keys. Before going down, make sure the child has at least `t` keys by either

- **borrowing** a key from a sibling through the parent (rotation), or
- **merging** the child with a sibling and the separating parent key.

If the key to delete is in an internal node, replace it with its predecessor
or successor from a child subtree that has at least `t` keys, then delete
that predecessor/successor recursively. If both children have exactly
`t - 1` keys, merge them with the key and delete from the merged node.
The height shrinks only when the root becomes empty after a merge.

## Worked Example (t = 2, so 1–3 keys per node)

Insert `10, 20, 5, 6, 12, 30, 7, 17` one by one:

```text
Insert 10, 20, 5:        [5 | 10 | 20]                (root full)

Insert 6: root is full -> split, median 10 moves up
                         [10]
                        /    \
                     [5]      [20]
    then 6 goes left:    [5 | 6]

Insert 12, 30:           [10]
                        /    \
                   [5 | 6]    [12 | 20 | 30]        (right child full)

Insert 7:                [10]
                        /    \
                [5 | 6 | 7]   [12 | 20 | 30]

Insert 17: right child is full -> split it, median 20 moves up
                         [10 | 20]
                        /    |     \
                [5 | 6 | 7] [12]   [30]
    then 17 goes middle: [12 | 17]

Final tree:
                         [10 | 20]
                        /    |     \
                [5 | 6 | 7] [12 | 17] [30]
```

Check: every leaf is at depth 1, keys are in order, and no node exceeds
`2t - 1 = 3` keys. Searching for 17 visits root `[10 | 20]`, descends to the
middle child `[12 | 17]`, and finds it — 2 node visits.

## Complexity

| Operation | Time (CPU)     | Disk accesses |
|-----------|----------------|---------------|
| Search    | O(t · log_t n) | O(log_t n)    |
| Insert    | O(t · log_t n) | O(log_t n)    |
| Delete    | O(t · log_t n) | O(log_t n)    |

The `log_t n` height is the whole point: choosing `t` so one node fills a
disk block minimises the number of blocks touched per operation.

## PYQ-Style Note

A favourite AKTU pattern: *"Insert the following keys into an initially empty
B-tree with minimum degree t = 2 (or order m = 4) and draw the tree after each
insertion"* — plus short notes comparing B-trees with binary search trees, and
the height bound `h <= log_t((n+1)/2)`. Remember the two conventions: some
books define **order m** = maximum children, so `t = ceil(m/2)`; state which
convention you are using in the answer. Also remember *why* B-trees exist:
minimising disk accesses, not CPU comparisons — that one line usually carries
the "applications" part of the question (databases, file systems).
