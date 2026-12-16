# Merge Sort — DAA Unit I (BCS503)

## Definition
Merge Sort is a **divide-and-conquer** comparison sort. It recursively splits the array into two halves, sorts each half, and then **merges** the two sorted halves into one sorted array. The real work happens in the merge step; the divide step is just finding the midpoint.

## Key Properties
- **Stable:** equal elements keep their original relative order (take from the left half first on ties).
- **Not in-place** (standard array version): merging needs an auxiliary array of size Θ(n).
- **Guaranteed Θ(n log n)** in best, average and worst cases — no bad pivot like Quick Sort.
- Works very well for **linked lists** (no random access needed, merging is just relinking) and for **external sorting** (sorting data larger than RAM).
- Parallelisable: the two halves can be sorted independently.

## Algorithm / Pseudocode
```
MERGE-SORT(A, p, r)
    if p < r
        q = floor((p + r) / 2)
        MERGE-SORT(A, p, q)
        MERGE-SORT(A, q + 1, r)
        MERGE(A, p, q, r)

MERGE(A, p, q, r)
    n1 = q - p + 1
    n2 = r - q
    create L[1..n1+1], R[1..n2+1]
    copy A[p..q] into L, A[q+1..r] into R
    L[n1+1] = ∞, R[n2+1] = ∞        // sentinels
    i = 1, j = 1
    for k = p to r
        if L[i] <= R[j]              // <= gives stability
            A[k] = L[i]; i = i + 1
        else
            A[k] = R[j]; j = j + 1
```

## Worked Example
Sort `[38, 27, 43, 3, 9, 82, 10]`

Divide:
```
[38, 27, 43, 3]        [9, 82, 10]
[38, 27]  [43, 3]      [9, 82]  [10]
[38] [27] [43] [3]     [9] [82] [10]
```

Merge back up:
```
[27, 38]  [3, 43]      [9, 82]  [10]
[3, 27, 38, 43]        [9, 10, 82]
[3, 9, 10, 27, 38, 43, 82]
```

Final merge trace: compare 3 vs 9 → take 3; 27 vs 9 → 9; 27 vs 10 → 10; 27 vs 82 → 27; 38 vs 82 → 38; 43 vs 82 → 43; then 82.

## Complexity
Recurrence: **T(n) = 2T(n/2) + Θ(n)** → by Master Theorem (a=2, b=2, n^(log_b a)=n, f(n)=Θ(n)) Case 2 → **Θ(n log n)**.

| Case | Time | Extra space |
|---|---|---|
| Best | Θ(n log n) | Θ(n) |
| Average | Θ(n log n) | Θ(n) |
| Worst | Θ(n log n) | Θ(n) |

Recursion depth is Θ(log n), so the call stack adds Θ(log n) space on top of the Θ(n) auxiliary array.

## PYQ-Style Note
A common AKTU question: *"Sort the given array using Merge Sort and show all intermediate steps; also derive its time complexity."* Exam tips:
- Draw the full divide tree first, then merge level by level — marks are for the steps.
- Always write the recurrence T(n) = 2T(n/2) + cn and solve it (Master Theorem or recursion tree: log n levels × cn work per level = cn log n).
- If asked to compare with Quick Sort: Merge Sort wins on worst-case guarantee and stability; Quick Sort wins on space (in-place) and cache behaviour in practice.
