# Tries (DAA Unit II)

> AKTU BCS503, Semester V — Advanced Data Structures

## Definition

A **trie** (pronounced "try", from re**trie**val), also called a prefix tree,
is a tree used to store a set of strings so that strings sharing a common
prefix share the same path from the root. Each edge is labelled with a
character, each node represents the prefix spelled by the path from the root
to that node, and a node is marked **end-of-word** when some stored string
ends exactly there.

Unlike a hash table or a balanced BST, a trie never compares whole keys:
the cost of an operation depends on the length of the key, not on how many
keys are stored.

## Key Properties

1. The root represents the empty string `""`.
2. Each node has up to `Σ` children, where `Σ` is the alphabet size
   (e.g. 26 for lowercase English letters).
3. All descendants of a node share the prefix represented by that node —
   this is what makes prefix queries (autocomplete) natural.
4. A stored word is identified by the path of characters plus the
   end-of-word flag; a node can be both an end-of-word and have children
   (e.g. `car` and `cart`).
5. Height of the trie = length of the longest stored string, independent
   of the number of strings `n`.
6. Space can be large: in the worst case `O(n · L)` nodes for `n` words of
   average length `L`, and each node holding an array of `Σ` child pointers
   is mostly empty. Compressed variants (radix/Patricia trie) merge chains
   of single-child nodes into one edge labelled with a whole substring.

## Operations

### Insert

Walk down following the characters of the word, creating a child node
whenever the needed edge is missing, then mark the final node.

```text
TRIE-INSERT(root, word):
    node = root
    for ch in word:
        if node.child[ch] is NIL:
            node.child[ch] = new node
        node = node.child[ch]
    node.isEnd = true
```

### Search (exact word) and prefix search

Both walk the same path; they differ only in the final check.

```text
TRIE-SEARCH(root, word):          // exact word present?
    node = root
    for ch in word:
        if node.child[ch] is NIL:
            return false
        node = node.child[ch]
    return node.isEnd             // "car" is not found just because "cart" is

TRIE-STARTS-WITH(root, prefix):   // any word with this prefix?
    node = root
    for ch in prefix:
        if node.child[ch] is NIL:
            return false
        node = node.child[ch]
    return true                   // no isEnd check needed
```

### Delete

Unmark `isEnd` for the word, then prune nodes on the way back up that are
no longer needed: a node can be removed only if it is not an end-of-word
for another word and has no children left. Deleting `car` must not disturb
`cart`; deleting `cart` prunes only the `t` node.

## Worked Example

Insert `car`, `cart`, `care`, `dog`:

```text
            (root)
           /      \
          c        d
          |        |
          a        o
          |        |
          r*       g*
         / \
        t*  e*
```

(`*` = end-of-word.) The three `ca...` words share the path `c → a`, and
`car` is a prefix of both `cart` and `care`, so the `r` node is marked
end-of-word and still has children.

- `SEARCH("car")` → path `c-a-r` exists and `r.isEnd` is true → **found**.
- `SEARCH("ca")` → path exists but `a.isEnd` is false → **not found**.
- `STARTS-WITH("ca")` → path exists → **true**; autocomplete from node `a`
  enumerates `car`, `cart`, `care` by a DFS of its subtree.
- `SEARCH("cat")` → edge `t` missing under `a` → **not found**, after
  examining only 3 characters.

## Complexity

Here `L` = length of the key/prefix, `n` = number of stored words,
`Σ` = alphabet size.

| Operation      | Time      | Extra space        |
| -------------- | --------- | ------------------ |
| Insert         | `O(L)`    | `O(L)` worst case  |
| Search         | `O(L)`    | `O(1)`             |
| Prefix search  | `O(L)`    | `O(1)`             |
| Delete         | `O(L)`    | `O(1)` (iterative) |
| Autocomplete   | `O(L + k)`| `k` = total length of matches returned |
| Whole structure| —         | `O(n · L)` nodes worst case; × `Σ` pointers per node with array children |

Using a hash map instead of an array for children trades the `Σ` factor for
hashing overhead; a sorted list of children suits small alphabets in use.

## Trie vs Hash Table vs Balanced BST

- **Hash table:** average `O(L)` lookup too (hashing reads the whole key),
  but no prefix queries and no ordered enumeration.
- **Balanced BST:** `O(L · log n)` comparisons, supports ordering, but
  prefix search needs a range scan.
- **Trie:** `O(L)` regardless of `n`, native prefix/autocomplete support,
  at the cost of memory.

## Applications

Autocomplete and spell-checkers, IP routing (longest-prefix match, usually
with a binary/Patricia trie), dictionary and word games, and text indexing.

## PYQ-Style Note

A common exam framing: *"What is a trie? Insert the words ... and show the
resulting trie. Compare its search complexity with a binary search tree."*
Answer with the shared-prefix drawing, mark end-of-word nodes explicitly
(the most common mark-losing omission), and state the key contrast:
trie search is `O(L)` — it depends on key length only — whereas BST search
is `O(L · log n)` because each of the `O(log n)` comparisons may scan the
key. Also mention the space drawback and the Patricia/radix compression
as the standard remedy.
