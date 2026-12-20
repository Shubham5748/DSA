# Counting Sort (DAA Unit I — BCS503)

## Definition
Counting Sort is a **non-comparison** sorting algorithm for integers (or keys that can be mapped to a small integer range). Instead of comparing elements, it counts how many times each key value occurs, then uses prefix sums of those counts to place each element directly at its correct position in the output array.

It works best when the range of keys `k` is not much larger than the number of elements `n`.

## Key Properties
- **Not comparison-based**, so it can beat the Ω(n log n) lower bound for comparison sorts.
- **Stable** (when the output is filled by scanning the input from right to left): equal keys keep their original relative order. This stability is what makes it useful as the subroutine inside Radix Sort.
- **Not in-place**: it needs an output array of size n and a count array of size k + 1.
- Works on integer keys in a bounded range `[0, k]`; negative keys can be handled by shifting by an offset.
- Performance degrades badly if `k` is huge (e.g. sorting 10 numbers that range up to 10^9).

## Algorithm / Pseudocode
```
COUNTING-SORT(A, n, k)        // A[1..n], keys in [0..k]
    let C[0..k] be a new array, all zeros
    for j = 1 to n:
        C[A[j]] = C[A[j]] + 1          // count occurrences
    for i = 1 to k:
        C[i] = C[i] + C[i-1]           // prefix sum: C[i] = # elements <= i
    let B[1..n] be the output array
    for j = n down to 1:               // right-to-left keeps it stable
        B[C[A[j]]] = A[j]
        C[A[j]] = C[A[j]] - 1
    return B
```

Why the prefix sum works: after step 2, `C[x]` tells how many elements are ≤ x, i.e. the last position that value `x` can occupy in the sorted output. Placing elements and decrementing `C[x]` fills those positions from the right.

## Worked Example
Input: `A = [4, 2, 2, 8, 3, 3, 1]`, so n = 7, k = 8.

Counts C[0..8] after counting:
| value | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|-------|---|---|---|---|---|---|---|---|---|
| count | 0 | 1 | 2 | 2 | 1 | 0 | 0 | 0 | 1 |

Prefix sums C[i] = number of elements ≤ i:
| value | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|-------|---|---|---|---|---|---|---|---|---|
| C[i]  | 0 | 1 | 3 | 5 | 6 | 6 | 6 | 6 | 7 |

Placing from right to left:
- A[7]=1 → B[C[1]] = B[1] = 1, C[1] → 0
- A[6]=3 → B[C[3]] = B[5] = 3, C[3] → 4
- A[5]=3 → B[C[3]] = B[4] = 3, C[3] → 3
- A[4]=8 → B[C[8]] = B[7] = 8, C[8] → 6
- A[3]=2 → B[C[2]] = B[3] = 2, C[2] → 2
- A[2]=2 → B[C[2]] = B[2] = 2, C[2] → 1
- A[1]=4 → B[C[4]] = B[6] = 4, C[4] → 5

Sorted output: `B = [1, 2, 2, 3, 3, 4, 8]` ✓

## Complexity
| Case | Time | Extra Space |
|------|------|-------------|
| Best | Θ(n + k) | Θ(n + k) |
| Average | Θ(n + k) | Θ(n + k) |
| Worst | Θ(n + k) | Θ(n + k) |

When `k = O(n)`, this is linear time Θ(n). When `k` grows much larger than `n`, both time and space blow up and a comparison sort (Θ(n log n)) is better.

## PYQ-Style Note
A favourite AKTU-style question: *"Explain counting sort with an example and prove that it is stable. What is its time complexity, and why does it not contradict the Ω(n log n) lower bound?"*
Answer points: (1) show the count → prefix-sum → right-to-left placement steps on a small array like the one above; (2) stability comes from scanning the input right to left, so the last occurrence of a key gets the last slot reserved for that key; (3) time is Θ(n + k); (4) the Ω(n log n) bound applies only to sorts that learn order **solely through comparisons** — counting sort uses the key values themselves as array indices, so the bound does not apply.

Also remember the follow-up: counting sort is the stable subroutine that makes **Radix Sort** correct when sorting digit by digit from least to most significant.
