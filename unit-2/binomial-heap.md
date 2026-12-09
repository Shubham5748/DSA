# Binomial Heap

DAA Unit II - Advanced Data Structures. A binomial heap is a collection of binomial trees that satisfies the min-heap (or max-heap) property, where each binomial tree follows a specific recursive structure.

## Binomial Tree B_k

- B_0 consists of a single node.
- B_k is formed by linking two B_(k-1) trees: the root of one becomes the leftmost child of the root of the other.

### Properties of B_k (frequently asked in AKTU papers)

1. Number of nodes = 2^k
2. Height of the tree = k
3. Number of nodes at depth i = binomial coefficient C(k, i)
4. The root has degree k, which is larger than the degree of any other node.

## Structure of a Binomial Heap

- A binomial heap H is a set of binomial trees, at most one tree of each degree.
- Each tree is heap-ordered (min-heap: parent key <= children keys).
- Roots are linked in a root list in increasing order of degree.
- A heap with n nodes has at most floor(log n) + 1 binomial trees.

## Operations and Complexity

| Operation    | Complexity |
|--------------|------------|
| Make-Heap    | O(1)       |
| Find-Min     | O(log n)   |
| Union        | O(log n)   |
| Insert       | O(log n)   |
| Extract-Min  | O(log n)   |
| Decrease-Key | O(log n)   |
| Delete       | O(log n)   |

## Key Idea

Union is the core operation: it works like adding two binary numbers, where trees of the same degree are linked (the "carry"). Insert is a union with a single-node heap, and Extract-Min removes the minimum root and unions its children back into the heap.

---
*Day 1 of daily DSA practice - topic revised from DAA Unit II.*
