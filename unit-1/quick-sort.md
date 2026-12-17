# Quick Sort — DAA Unit I (BCS503)

## Definition
Quick Sort is a **divide-and-conquer, in-place, comparison-based** sorting algorithm. It picks a **pivot** element, partitions the array so that all elements smaller than the pivot come before it and all elements greater come after it, then recursively sorts the two sub-arrays. Unlike Merge Sort, the real work happens in the *partition* step before the recursive calls; the combine step is trivial.

## Key Properties
- **In-place:** needs only O(log n) extra space on average for the recursion stack (no auxiliary array like Merge Sort).
- **Not stable:** equal elements may change their relative order during partitioning.
- **Pivot choice matters:** first / last / middle element, median-of-three, or a random element (randomized Quick Sort).
- After partitioning, the pivot is in its **final sorted position** and is never moved again.
- Cache-friendly: it scans the array sequentially, so it is fast in practice despite the O(n²) worst case.

## Algorithm (Lomuto Partition Scheme)
```
QUICKSORT(A, low, high)
    if low < high
        p = PARTITION(A, low, high)
        QUICKSORT(A, low, p - 1)
        QUICKSORT(A, p + 1, high)

PARTITION(A, low, high)
    pivot = A[high]
    i = low - 1                  // index of last element <= pivot
    for j = low to high - 1
        if A[j] <= pivot
            i = i + 1
            swap A[i] with A[j]
    swap A[i + 1] with A[high]   // place pivot in final position
    return i + 1
```
(Hoare's original scheme uses two pointers moving towards each other and does fewer swaps on average; Lomuto's is simpler to trace in exams.)

## Worked Example
Sort `A = [10, 7, 8, 9, 1, 5]`, pivot = last element = 5.

Partition scan (i starts at -1):
- j=0, A[0]=10 > 5 → skip
- j=1, A[1]=7 > 5 → skip
- j=2, A[2]=8 > 5 → skip
- j=3, A[3]=9 > 5 → skip
- j=4, A[4]=1 ≤ 5 → i=0, swap A[0]↔A[4] → `[1, 7, 8, 9, 10, 5]`
- Place pivot: swap A[1]↔A[5] → `[1, 5, 8, 9, 10, 7]`, pivot index p = 1.

Recurse left `[1]` (already sorted) and right `[8, 9, 10, 7]` with pivot 7:
- 8, 9, 10 all > 7 → no swaps during scan; place pivot → `[1, 5, 7, 9, 10, 8]`, p = 2.
- Recurse right `[9, 10, 8]`, pivot 8 → `[1, 5, 7, 8, 10, 9]`, p = 3.
- Recurse right `[10, 9]`, pivot 9 → `[1, 5, 7, 8, 9, 10]`. ✔ Sorted.

## Complexity
| Case | Time | When it happens |
|---|---|---|
| Best | Θ(n log n) | Pivot splits array into equal halves: T(n) = 2T(n/2) + Θ(n) |
| Average | Θ(n log n) | Random pivot positions; expected comparisons ≈ 1.39 n log₂ n |
| Worst | Θ(n²) | Pivot is always smallest/largest (e.g. already sorted array with last-element pivot): T(n) = T(n−1) + Θ(n) |
| Space | O(log n) avg, O(n) worst | Recursion stack only |

## PYQ-Style Note
A favourite AKTU question: *"Explain Quick Sort with an example and derive its best, average and worst case time complexity."* For the average case, derive the recurrence by assuming the pivot lands at position k with equal probability 1/n:
T(n) = Θ(n) + (1/n) Σₖ₌₁ⁿ [T(k−1) + T(n−k)], which solves to Θ(n log n).
Also be ready for: *why is Quick Sort preferred over Merge Sort in practice?* (in-place, cache locality, smaller constant factor) and *how does randomized Quick Sort avoid the worst case?* (random pivot makes the O(n²) case depend on random choices, not input order, so no input is always bad).
