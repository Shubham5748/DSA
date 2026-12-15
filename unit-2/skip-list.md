# Skip List (DAA Unit II)

> AKTU BCS503, Semester V — Advanced Data Structures

## Definition

A **skip list** is a probabilistic data structure for storing a sorted set
of keys. It is built from several layers of sorted linked lists: the bottom
layer contains every key, and each higher layer contains a randomly chosen
subset of the keys below it, acting as an "express lane" that lets a search
skip over many elements at once.

It was proposed by William Pugh (1990) as a simpler alternative to balanced
search trees such as red-black trees: instead of rotations and rebalancing
rules, balance is achieved **in expectation** by randomisation.

## Key Properties

1. Every key appears in the bottom level (level 1). A key that appears at
   level `k` also appears at every level below `k`.
2. Each level is a sorted singly linked list, with a special `HEAD` node
   (key = -∞) at the start and `NIL` at the end.
3. The height (level) of a node is chosen randomly when it is inserted and
   never changes afterwards. With promotion probability `p` (commonly
   `p = 1/2` or `p = 1/4`), a node is promoted to the next level with
   probability `p`, independently each time — like flipping a coin until
   it comes up tails.
4. So the probability that a node reaches at least level `k` is
   `p^(k-1)`, and the expected number of nodes at level `k` is
   `n · p^(k-1)`. Each level is expected to be about `p` times the size
   of the level below it.
5. The expected number of levels is `O(log_{1/p} n)`, and the expected
   total number of pointers is `n / (1 - p)` — for `p = 1/2`, about `2n`,
   i.e. `O(n)` expected space.
6. No rotations or restructuring are ever needed: insert and delete only
   splice pointers in the levels the node participates in.

## Operations

All operations start at the top level of `HEAD`, move right while the next
key is smaller than the target, then drop down one level and repeat.

### Search

```text
SKIP-SEARCH(head, key):
    node = head
    for level = top level down to 1:
        while node.forward[level] is not NIL
              and node.forward[level].key < key:
            node = node.forward[level]
    node = node.forward[1]        // candidate, if it exists
    if node is not NIL and node.key == key:
        return node
    return NIL                     // key not present
```

### Insert

Search first, remembering in an `update[]` array the last node visited at
each level (the predecessor where the new node must be spliced in). Then
choose a random level for the new node and link it in at every level up
to that height.

```text
RANDOM-LEVEL(p, maxLevel):
    level = 1
    while random() < p and level < maxLevel:
        level = level + 1
    return level

SKIP-INSERT(head, key):
    node = head
    for level = top level down to 1:
        while node.forward[level] is not NIL
              and node.forward[level].key < key:
            node = node.forward[level]
        update[level] = node       // predecessor at this level
    if node.forward[1] exists and node.forward[1].key == key:
        return                     // already present (set semantics)
    newLevel = RANDOM-LEVEL(p, maxLevel)
    if newLevel > current top level:
        for level = current top level + 1 to newLevel:
            update[level] = head   // new levels start from HEAD
        raise top level to newLevel
    newNode = make node with key and newLevel forward pointers
    for level = 1 to newLevel:
        newNode.forward[level] = update[level].forward[level]
        update[level].forward[level] = newNode
```

### Delete

Search while recording `update[]` as in insert. If the key is found, unlink
the node at every level it appears in; afterwards, lower the top level
while the top level of `HEAD` points to `NIL`.

```text
SKIP-DELETE(head, key):
    node = head
    for level = top level down to 1:
        while node.forward[level] is not NIL
              and node.forward[level].key < key:
            node = node.forward[level]
        update[level] = node
    node = node.forward[1]
    if node is NIL or node.key != key:
        return                     // key not present
    for level = 1 to top level:
        if update[level].forward[level] != node:
            break                  // node does not reach this level
        update[level].forward[level] = node.forward[level]
    while top level > 1 and head.forward[top level] is NIL:
        lower top level by 1
```

## Worked Example

Keys `3, 6, 9, 12, 17, 19, 25`, with heights (levels occupied) chosen by
the coin flips: 3→1, 6→2, 9→1, 12→3, 17→1, 19→2, 25→1.

```text
Level 3:  HEAD ----------------> 12 ----------------------> NIL
Level 2:  HEAD ------> 6 ------> 12 ----------> 19 ------> NIL
Level 1:  HEAD -> 3 -> 6 -> 9 -> 12 -> 17 -> 19 -> 25 -> NIL
```

**Search for 19:**

1. Level 3: from `HEAD`, next key `12 < 19`, so move to `12`. Next is
   `NIL`, so drop to level 2.
2. Level 2: at `12`, next key is `19`, which is not `< 19`, so drop to
   level 1 without moving.
3. Level 1: at `12`, next key `17 < 19`, move to `17`; next key `19` is
   not `< 19`, stop. The candidate `forward[1]` of `17` is `19` — found.

Only a handful of steps were needed, because the upper levels skipped
over `3, 6, 9` entirely. In a plain linked list the same search would
visit `3, 6, 9, 12, 17` one by one.

**Insert 15:** the search records predecessors `update[3] = 12`,
`update[2] = 12`, `update[1] = 12` (since `12 < 15 < 17`). If the coin
flips give 15 a height of 2, it is spliced after `12` at levels 1 and 2,
and level 3 is unchanged.

## Complexity

Here `n` = number of keys, `p` = promotion probability.

| Operation | Expected time | Worst-case time | Extra space |
| --------- | ------------- | --------------- | ----------- |
| Search    | `O(log n)`    | `O(n)`          | `O(1)`      |
| Insert    | `O(log n)`    | `O(n)`          | `O(1)` expected pointers for the new node |
| Delete    | `O(log n)`    | `O(n)`          | `O(1)`      |
| Whole structure | —       | —               | `O(n)` expected (`n/(1-p)` pointers); `O(n log n)` worst case |

The expected search cost is `O(log n)` because at each level the search
moves right only a constant expected number of steps (about `1/p`)
before dropping down, and there are expected `O(log_{1/p} n)` levels.
The worst case `O(n)` happens only if the coin flips are extremely
unlucky (e.g. no node is ever promoted, leaving a plain linked list);
its probability is negligible for large `n`, but unlike a red-black tree
there is no worst-case guarantee.

## Skip List vs Balanced BST

- **Red-black / AVL tree:** guaranteed `O(log n)` worst case, but insert
  and delete need rotations and case analysis.
- **Skip list:** expected `O(log n)`, much simpler to implement, and the
  ordered bottom level makes range scans and iteration trivial.
- This simplicity (and easier concurrent implementations, since updates
  are local pointer splices) is why skip lists are used in systems such
  as Redis sorted sets and LevelDB/RocksDB memtables.

## PYQ-Style Note

A common exam framing: *"What is a skip list? Explain search and insertion
with an example, and analyse the expected time complexity."* Answer with
the layered-list drawing, show the search path dropping level by level,
and state clearly that the `O(log n)` bound is **expected**, driven by
the random level choice with probability `p` — not a worst-case
guarantee as in a red-black tree. Mention the `update[]` predecessor
array for insert/delete; it is the detail most often asked about.
