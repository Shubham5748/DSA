# Fractional Knapsack (Greedy)

**DAA (AKTU BCS503) — Unit III**

## Definition

Given `n` items, each with weight `w_i` and profit/value `p_i`, and a knapsack
of capacity `W`, choose fractions `x_i` (where `0 <= x_i <= 1`) of items to
maximise total profit subject to the capacity constraint:

```text
maximise    sum(p_i * x_i)
subject to  sum(w_i * x_i) <= W,   0 <= x_i <= 1
```

Unlike the 0/1 knapsack, an item may be broken and only a fraction of it
taken — this is what makes the greedy strategy optimal here.

## Key Properties

- **Greedy choice:** always take as much as possible of the item with the
  highest profit-per-unit-weight ratio `p_i / w_i` first.
- **Optimal substructure:** after filling part of the knapsack with the
  best-ratio item, the remaining capacity is again a fractional knapsack
  problem on the remaining items.
- At most **one item is taken fractionally** in the greedy solution; every
  other selected item is taken whole (or not at all).
- Greedy by highest profit alone, or by lowest weight alone, is **not**
  optimal — the ratio is the correct criterion.
- The same greedy rule fails for 0/1 knapsack, because a fraction cannot be
  taken there; 0/1 knapsack needs dynamic programming instead.

## Algorithm / Pseudocode

```text
FRACTIONAL-KNAPSACK(items, W):
    for each item: ratio[i] = p_i / w_i
    sort items by ratio in decreasing order
    totalProfit = 0
    remaining = W
    for each item in sorted order:
        if w_i <= remaining:
            take item fully          // x_i = 1
            totalProfit += p_i
            remaining   -= w_i
        else:
            take fraction remaining / w_i of the item
            totalProfit += p_i * (remaining / w_i)
            remaining = 0
            break
    return totalProfit
```

## Worked Example

Capacity `W = 50`.

| Item | Profit | Weight | Ratio p/w |
|------|--------|--------|-----------|
| A    | 60     | 10     | 6         |
| B    | 100    | 20     | 5         |
| C    | 120    | 30     | 4         |

Items are already in decreasing ratio order (A, B, C).

1. Take A fully: weight used 10, profit 60, remaining capacity 40.
2. Take B fully: weight used 30, profit 160, remaining capacity 20.
3. C weighs 30 but only 20 capacity remains, so take `20/30 = 2/3` of C:
   profit added = `120 * 2/3 = 80`.

**Total profit = 60 + 100 + 80 = 240**, using the full capacity of 50.

For comparison, the best 0/1 choice (B + C) gives only 220, which shows why
allowing fractions changes the answer.

## Complexity

| Step | Time |
|------|------|
| Computing ratios | O(n) |
| Sorting by ratio | O(n log n) |
| Scanning items once | O(n) |
| **Total** | **O(n log n)** |

Space: O(1) extra beyond storing the items (O(n) if the sorted order/fractions
are stored separately). Sorting dominates; with a linear-time selection
(median-of-medians style) the bound can be improved to O(n), but the sorted
version is the standard exam answer.

## PYQ-Style Note

A common AKTU question: *"Solve the fractional knapsack problem using the
greedy method and prove that the greedy choice is optimal."* Structure the
answer as: (1) state the greedy choice — highest `p_i/w_i` first; (2) prove
it by an exchange argument — if an optimal solution takes less of the
best-ratio item and some of a lower-ratio item instead, swapping equal weight
towards the best-ratio item never decreases profit, so there is an optimal
solution that agrees with the greedy choice; (3) note optimal substructure
for the remaining capacity; (4) finish with the O(n log n) complexity and a
numerical example. Also be ready to state why this proof breaks for 0/1
knapsack: the exchange may require taking a fraction of an item, which is
not allowed there.
