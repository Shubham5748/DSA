# Asymptotic Notations (DAA Unit I — BCS503)

Asymptotic notations describe how an algorithm's running time (or space)
grows as the input size `n` becomes large. They ignore constant factors and
lower-order terms, so algorithms can be compared by their growth rate alone.

## The five notations

| Notation | Name | Meaning | Formal definition |
|---|---|---|---|
| `O(g(n))` | Big-O | Upper bound — grows **at most** as fast as `g(n)` | `0 ≤ f(n) ≤ c·g(n)` for all `n ≥ n₀`, some `c > 0` |
| `Ω(g(n))` | Big-Omega | Lower bound — grows **at least** as fast as `g(n)` | `0 ≤ c·g(n) ≤ f(n)` for all `n ≥ n₀`, some `c > 0` |
| `Θ(g(n))` | Big-Theta | Tight bound — grows **exactly** like `g(n)` | `c₁·g(n) ≤ f(n) ≤ c₂·g(n)` for all `n ≥ n₀` |
| `o(g(n))` | Little-o | Strict upper bound — grows **slower** than `g(n)` | For every `c > 0`, `f(n) < c·g(n)` for `n ≥ n₀` |
| `ω(g(n))` | Little-omega | Strict lower bound — grows **faster** than `g(n)` | For every `c > 0`, `c·g(n) < f(n)` for `n ≥ n₀` |

Key relationships:

- `f(n) = Θ(g(n))` **iff** `f(n) = O(g(n))` **and** `f(n) = Ω(g(n))`.
- `f(n) = o(g(n))` implies `lim f(n)/g(n) = 0` as `n → ∞`.
- `f(n) = ω(g(n))` implies `lim f(n)/g(n) = ∞` as `n → ∞`.

## How to prove a bound (the method)

1. Guess the bound `g(n)` (usually the highest-order term of `f(n)`).
2. Pick constants `c` (and `c₁, c₂` for Θ) and a threshold `n₀`.
3. Show the inequality holds for every `n ≥ n₀` — algebra, not examples.

## Worked example

Show that `f(n) = 3n² + 5n + 7` is `Θ(n²)`.

**Upper bound — `f(n) = O(n²)`:** for `n ≥ 1`, `5n ≤ 5n²` and `7 ≤ 7n²`, so

```
f(n) = 3n² + 5n + 7 ≤ 3n² + 5n² + 7n² = 15n²
```

Take `c₂ = 15`, `n₀ = 1`. ✔

**Lower bound — `f(n) = Ω(n²)`:** dropping the positive terms,

```
f(n) = 3n² + 5n + 7 ≥ 3n²
```

Take `c₁ = 3`, `n₀ = 1`. ✔

Both bounds hold, so `3n² + 5n + 7 = Θ(n²)`.

Second check: is `2n² = O(n)`? No — `2n² ≤ c·n` would need `2n ≤ c` for all
large `n`, impossible for any fixed `c`. In fact `2n² = ω(n)`.

## Common growth rates (slowest → fastest)

| Growth | Example algorithm |
|---|---|
| `Θ(1)` | Array index access |
| `Θ(log n)` | Binary search |
| `Θ(n)` | Linear search |
| `Θ(n log n)` | Merge sort, heap sort |
| `Θ(n²)` | Bubble / insertion / selection sort |
| `Θ(n³)` | Naive matrix multiplication |
| `Θ(2ⁿ)` | Naive recursive Fibonacci, subset enumeration |
| `Θ(n!)` | Permutation enumeration (brute-force TSP) |

Rule of thumb: `log n < n < n log n < n² < n³ < 2ⁿ < n!` for large `n`,
and any polynomial beats any exponential eventually, while `n^a` vs `n^b`
is decided by the exponent.

## Properties worth remembering

- **Transitivity:** `f = O(g)` and `g = O(h)` ⇒ `f = O(h)` (same for Ω, Θ, o, ω).
- **Reflexivity:** `f = O(f)`, `f = Ω(f)`, `f = Θ(f)` — but **not** `f = o(f)` or `f = ω(f)`.
- **Symmetry:** `f = Θ(g)` iff `g = Θ(f)`; `f = O(g)` iff `g = Ω(f)`.
- Constants and lower-order terms never change the Θ-class:
  `Θ(100n + 5) = Θ(n)`, but `Θ(n²/100) = Θ(n²)` still beats `Θ(n log n)`.

## PYQ-style note

AKTU PYQs repeatedly ask: "Define asymptotic notations with examples" and
"Prove that `f(n) = …` is `Θ(…)`" — the worked-example format above (separate
`c₁, c₂, n₀` for the two sides) is exactly what earns full marks. A frequent
trap: `O` is only an upper bound, so `n = O(n²)` is **true** even though it
is not tight; `Θ` is the notation that claims tightness. Also expect
comparisons like arranging `n^log n`, `2^n`, `n!`, `n²` in increasing order —
use limits of ratios (`lim f/g`) to decide.
