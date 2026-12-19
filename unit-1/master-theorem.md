# Master Theorem (DAA Unit I — BCS503)

## Definition
The Master Theorem solves divide-and-conquer recurrences of the form

```
T(n) = a·T(n/b) + f(n),   a ≥ 1, b > 1
```

where `a` = number of subproblems, `n/b` = size of each subproblem, and
`f(n)` = cost of dividing and combining. It compares `f(n)` against
`n^(log_b a)` — the cost contributed by the leaves of the recursion tree.

## Key properties — the three cases
Let `c = log_b a`.

| Case | Condition | Result |
|------|-----------|--------|
| 1 | `f(n) = O(n^(c − ε))` for some ε > 0 (leaves dominate) | `T(n) = Θ(n^c)` |
| 2 | `f(n) = Θ(n^c · log^k n)` for k ≥ 0 (balanced) | `T(n) = Θ(n^c · log^(k+1) n)` |
| 3 | `f(n) = Ω(n^(c + ε))` and regularity `a·f(n/b) ≤ d·f(n)`, d < 1 (root dominates) | `T(n) = Θ(f(n))` |

- The theorem needs `f(n)` polynomially smaller/larger in Cases 1 and 3 —
  a mere `log n` factor difference falls in the gap (e.g. `T(n) = 2T(n/2) + n/log n`
  is not directly solvable by it).
- Case 2 with k = 0 is the common form: `f(n) = Θ(n^c)` ⇒ `T(n) = Θ(n^c log n)`.
- It does not apply when `a` or `b` is not constant, or subproblems have
  unequal sizes (use the recursion-tree or substitution method there).

## Algorithm / how to apply
```
1. Read a, b, f(n) from the recurrence.
2. Compute c = log_b a  →  compare f(n) with n^c.
3. Pick Case 1, 2, or 3 (check regularity condition in Case 3).
4. Write T(n) in Θ notation.
```

## Worked examples
1. **Merge Sort:** `T(n) = 2T(n/2) + Θ(n)` → a=2, b=2, c=1, f(n)=Θ(n)=Θ(n^c)
   → Case 2 → **T(n) = Θ(n log n)**.
2. **Binary Search:** `T(n) = T(n/2) + Θ(1)` → a=1, b=2, c=0, f(n)=Θ(1)=Θ(n^0)
   → Case 2 → **T(n) = Θ(log n)**.
3. **Strassen:** `T(n) = 7T(n/2) + Θ(n²)` → c = log₂7 ≈ 2.81, f(n)=n² is
   polynomially smaller → Case 1 → **T(n) = Θ(n^2.81)**.
4. `T(n) = 3T(n/4) + n log n` → c = log₄3 ≈ 0.79, f(n) larger and
   3·(n/4)·log(n/4) ≤ d·n log n for d<1 → Case 3 → **T(n) = Θ(n log n)**.

## Complexity summary
| Recurrence | Case | T(n) |
|------------|------|------|
| `2T(n/2) + n` | 2 | Θ(n log n) |
| `2T(n/2) + 1` | 1 | Θ(n) |
| `4T(n/2) + n³` | 3 | Θ(n³) |
| `T(n/2) + 1` | 2 | Θ(log n) |
| `8T(n/2) + n²` | 1 | Θ(n³) |

## PYQ-style note
AKTU frequently asks to "solve using Master Theorem" for recurrences like
`T(n) = 2T(n/2) + n²` (Case 3 → Θ(n²)) or `T(n) = 9T(n/3) + n` (c=2, Case 1 →
Θ(n²)). Always state a, b, f(n), compute `log_b a`, name the case, and verify
the regularity condition explicitly in Case 3 — that step carries marks.
