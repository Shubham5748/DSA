# Red-Black Tree (DAA Unit II — Advanced Data Structures)

> AKTU BCS503 / KCS503, Sem V. A self-balancing binary search tree that
> guarantees O(log n) height by colouring every node red or black.

## Definition

A **red-black tree** is a binary search tree (BST) in which every node
carries one extra bit of information: its colour, **red** or **black**.
By constraining how nodes on any root-to-leaf path can be coloured, the
tree stays approximately balanced, so search, insert and delete all run
in O(log n) worst-case time. The empty leaves are represented by a
single shared sentinel node `NIL`, which is always black.

## Key properties (the five red-black properties)

1. Every node is either red or black.
2. The root is black.
3. Every leaf (`NIL`) is black.
4. If a node is red, both its children are black — so **no two red
   nodes are ever adjacent** (a red node cannot have a red parent).
5. For each node, **all simple paths from the node down to descendant
   leaves contain the same number of black nodes**. This number is the
   node's **black-height**, written `bh(x)`.

### Why the height is O(log n)

- A subtree rooted at `x` contains at least `2^bh(x) − 1` internal nodes
  (induction on height: each child has black-height at least `bh(x) − 1`).
- By property 4, at least half the nodes on any root-to-leaf path are
  black, so for a tree of height `h`, `bh(root) ≥ h/2`.
- Therefore `n ≥ 2^(h/2) − 1`, which gives the classic bound:

  **h ≤ 2·log₂(n + 1)**

So the longest root-to-leaf path is at most twice the shortest one —
the tree can never degenerate into a chain like a plain BST.

## Rotations (the rebalancing tool)

Rotations change the local structure in O(1) time while preserving the
BST (inorder) ordering:

```text
LEFT-ROTATE(T, x)              RIGHT-ROTATE(T, y)
    y = x.right                     x = y.left
    x.right = y.left                y.left = x.right
    if y.left ≠ T.nil:              if x.right ≠ T.nil:
        y.left.p = x                    x.right.p = y
    y.p = x.p                       x.p = y.p
    # link y to x's parent          # link x to y's parent
    y.left = x                      x.right = y
    x.p = y                         y.p = x
```

## Insertion

1. Insert the new node `z` as in an ordinary BST, colour it **red**,
   and give it `NIL` children. (Red is chosen because it cannot violate
   property 5; it can only violate property 4 if its parent is red,
   or property 2 if it becomes the root.)
2. Run `RB-INSERT-FIXUP` while `z`'s parent is red. Let `y` be `z`'s
   **uncle** (the parent's sibling). Three cases (shown for the parent
   being a left child; mirror them if it is a right child):

   | Case | Situation | Fix |
   |------|-----------|-----|
   | 1 | Uncle `y` is **red** | Recolour parent and uncle black, grandparent red; move `z` up to the grandparent and repeat |
   | 2 | Uncle black, `z` is a **right** child ("triangle") | Left-rotate on the parent, turning it into Case 3 |
   | 3 | Uncle black, `z` is a **left** child ("line") | Recolour parent black, grandparent red; right-rotate on the grandparent |

3. Colour the root black at the end.

At most **two rotations** are ever needed for insertion; Case 1 only
recolours and moves up, so the loop runs O(log n) times.

## Deletion (summary)

Delete as in a BST (using the successor when the node has two
children). Removing a **red** node breaks nothing. Removing a **black**
node breaks property 5 on that path, creating a "double black" node
that `RB-DELETE-FIXUP` pushes up using four cases based on the
sibling's colour and the colours of the sibling's children
(recolouring and at most three rotations). Total cost stays O(log n).

## Worked example — insert 10, 20, 30, then 15

1. **Insert 10** → root, recoloured black. `10(B)`
2. **Insert 20** → red right child of 10. Parent is black, done.
   `10(B) → right 20(R)`
3. **Insert 30** → red right child of 20. Parent 20 is red, uncle is
   `NIL` (black), and 30 is a right child of a right child → **Case 3
   (mirror)**: left-rotate at 10, recolour 20 black and 10 red.

   ```text
          20(B)
         /     \
      10(R)   30(R)
   ```

4. **Insert 15** → BST position is the right child of 10, coloured red.
   Parent 10 is red and uncle 30 is red → **Case 1**: recolour 10 and
   30 black, 20 red, then force the root black again.

   ```text
          20(B)
         /     \
      10(B)   30(B)
         \
         15(R)
   ```

   Check: every root-to-leaf path has exactly 2 black internal nodes
   (20 plus 10 or 30), and no red node has a red parent. ✔

## Complexity

| Operation | Worst-case time | Notes |
|-----------|-----------------|-------|
| Search | O(log n) | height ≤ 2·log₂(n+1) |
| Insert | O(log n) | ≤ 2 rotations |
| Delete | O(log n) | ≤ 3 rotations |
| Minimum / Maximum | O(log n) | follow leftmost / rightmost path |
| Successor / Predecessor | O(log n) | |
| Space | O(n) | one colour bit per node |

## PYQ-style note

AKTU papers repeatedly ask: *"Define a red-black tree. Prove that a
red-black tree with n internal nodes has height at most 2·log₂(n+1)"*
and *"Insert the following keys into an initially empty red-black tree
and show the tree after each insertion"* (often 7–10 marks, Unit II).
For the proof, state the two lemmas above (subtree size ≥ 2^bh − 1 and
bh(root) ≥ h/2) — that is the whole argument. For insertion questions,
always name the case (uncle red / triangle / line) at each fixup step;
examiners award marks per correctly labelled case, and remember to
recolour the root black at the end. A common 2-mark follow-up is
**red-black vs AVL**: AVL trees are more strictly balanced (faster
search) but need more rotations on insert/delete, while red-black
trees rebalance with fewer rotations — which is why libraries (Java
`TreeMap`, C++ `std::map`, Linux kernel) use red-black trees.
