# Heap Sort (DAA Unit I — BCS503)

## Definition
Heap Sort is a comparison-based sorting algorithm that first arranges the array as a **max-heap** (a complete binary tree where every parent is greater than or equal to its children), then repeatedly moves the maximum element (the root) to the end of the array and restores the heap property on the remaining prefix. It sorts **in place** and always runs in O(n log n) time.

## Key Properties
- **Heap as an array:** for a 0-based array, node `i` has left child `2i + 1`, right child `2i + 2`, and parent `(i - 1) // 2`. No extra tree nodes are stored.
- **Max-heap property:** `A[parent(i)] >= A[i]` for every node except the root, so `A[0]` is always the maximum of the heap part.
- **Two phases:** (1) *Build-Max-Heap* converts the whole array into a max-heap in O(n) time; (2) *extraction* swaps the root with the last heap element, shrinks the heap by one, and calls `Max-Heapify` to push the new root down to its correct level.
- **In-place:** only O(1) auxiliary space is needed (iterative heapify).
- **Not stable:** equal elements can change relative order because of the long-distance swaps between root and last element.
- **Not adaptive:** running time does not improve on nearly sorted input, unlike insertion sort.

## Algorithm / Pseudocode
```
Max-Heapify(A, i, heap_size):
    largest = i
    l = 2i + 1
    r = 2i + 2
    if l < heap_size and A[l] > A[largest]: largest = l
    if r < heap_size and A[r] > A[largest]: largest = r
    if largest != i:
        swap A[i], A[largest]
        Max-Heapify(A, largest, heap_size)

Build-Max-Heap(A):
    for i = floor(n/2) - 1 down to 0:
        Max-Heapify(A, i, n)

Heap-Sort(A):
    Build-Max-Heap(A)
    for end = n - 1 down to 1:
        swap A[0], A[end]          # largest element goes to its final place
        Max-Heapify(A, 0, end)     # heap now occupies A[0..end-1]
```

## Worked Example
Sort `A = [4, 10, 3, 5, 1]`.

**Build-Max-Heap:** start from `i = 1` (last non-leaf).
- `i = 1` (value 10): children 5 and 1 — already largest, no swap.
- `i = 0` (value 4): children 10 and 3 → swap 4 and 10 → `[10, 4, 3, 5, 1]`; heapify at `i = 1`: children 5 and 1 → swap 4 and 5 → `[10, 5, 3, 4, 1]`. Max-heap built.

**Extraction:**
- Swap root 10 with last 1 → `[1, 5, 3, 4 | 10]`; heapify root: 1 sinks past 5, then past 4 → `[5, 4, 3, 1 | 10]`.
- Swap root 5 with 1 → `[1, 4, 3 | 5, 10]`; heapify: 1 sinks past 4 → `[4, 1, 3 | 5, 10]`.
- Swap root 4 with 3 → `[3, 1 | 4, 5, 10]`; heapify: 3 stays (child 1 is smaller).
- Swap root 3 with 1 → `[1 | 3, 4, 5, 10]`.

Sorted: `[1, 3, 4, 5, 10]`. ✓

## Complexity
| Case | Time | Reason |
|---|---|---|
| Build-Max-Heap | Θ(n) | Most nodes are near the leaves and sink only a few levels; the sum Σ (n/2^(h+1))·h converges to O(n), not O(n log n). |
| Each extraction | O(log n) | One `Max-Heapify` down a tree of height ⌊log₂ n⌋. |
| Best / Average / Worst (total) | Θ(n log n) | n extractions × O(log n); no input order avoids this. |
| Auxiliary space | O(1) | Sorting happens inside the same array. |

## PYQ-Style Note
A favourite AKTU question: *"Prove that Build-Max-Heap runs in linear time"* or *"Sort the given array using Heap Sort, showing the heap after each extraction."* For the proof, count nodes by height: at most ⌈n / 2^(h+1)⌉ nodes have height h, heapifying each costs O(h), and Σ h/2^h = 2, so the total is O(n). Also remember the contrast examiners love: Heap Sort guarantees O(n log n) worst case with O(1) extra space (Merge Sort needs O(n) space, Quick Sort can degrade to O(n²)), but it is **not stable** and has poorer cache behaviour than Quick Sort in practice.
