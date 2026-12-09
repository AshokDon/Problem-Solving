# Number Theory - 2

Dec 7, 2026 · @Ashok


## Topic 1 — GCD using Euclid's Algorithm

gcd(a, b) = gcd(b, a % b), and gcd(a, 0) = a; repeating this shrinks the numbers fast until one becomes 0.

**Why it works (step by step)**

**Our claim.** For a ≥ b > 0:

```text
gcd(a, b) = gcd(b, a % b)              ... Equation (1)
```

**Step 1 — Write a % b without the % sign.**

```text
a % b = a − q·b,   where q = a / b (integer division)   ... Equation (2)
```

Example: 48 % 18 = 48 − 2·18 = 12.

**Step 2 — Take any common divisor d of a and b.**

If d divides a and d divides b, we can write:

```text
a = d·m      and      b = d·n      (m, n are integers)
```

**Step 3 — Put these into Equation (2).**

```text
a % b = d·m − q·d·n
      = d·(m − q·n)
```

So d also divides a % b. Every common divisor of (a, b) is a common divisor of (b, a % b).

**Step 4 — Go the other way.**

From Equation (2), a = q·b + (a % b). If d divides b and a % b, then d divides q·b + (a % b), which is a. So every common divisor of (b, a % b) is also a common divisor of (a, b).

**Step 5 — Conclude.**

Both pairs have exactly the same list of common divisors, so they have the same greatest one. That proves Equation (1).

**Step 6 — When to stop.** When the second number is 0: gcd(a, 0) = a, because every number divides 0.

Check with 48, 18: common divisors of (48, 18) are 1, 2, 3, 6; common divisors of (18, 12) are also 1, 2, 3, 6.

**Code (C++)**

```cpp
int gcd(int a, int b) {
    return b == 0 ? a : gcd(b, a % b);
}

int lcm(int a, int b) {
    return a / gcd(a, b) * b;      // divide first to avoid overflow
}
```

C++17 also has `std::gcd` and `std::lcm` in `<numeric>`, and GCC has `__gcd(a, b)`.

**Dry run (48, 18)**

1. gcd(48, 18) → 48 % 18 = 12
2. gcd(18, 12) → 18 % 12 = 6
3. gcd(12, 6) → 12 % 6 = 0
4. gcd(6, 0) = 6

**Example test cases**

```text
Input (a b)    Output (gcd lcm)
48 18          6 144
17 5           1 85
0 7            7 0
12 36          12 36
```

**Explanation**

- 17 and 5 share no factor (coprime), so gcd = 1 and lcm = 17 × 5.
- gcd(0, 7): the first call swaps to gcd(7, 0) = 7, since every number divides 0.
- 12 divides 36, so gcd is the smaller number and lcm is the bigger one.

**Complexity:** O(log min(a, b)) — proved in Topic 2.

**Points to remember**

- a · b = gcd(a, b) · lcm(a, b).
- Write lcm as `a / gcd * b` (not `a * b / gcd`) so it does not overflow.
- gcd of an array: fold it — `g = gcd(g, x)` for every x.

**Practice**

| # | Problem | Site | Level |
| --- | --- | --- | --- |
| 1 | [Find Greatest Common Divisor of Array](https://leetcode.com/problems/find-greatest-common-divisor-of-array/) | LeetCode 1979 | Easy |
| 2 | [Greatest Common Divisor of Strings](https://leetcode.com/problems/greatest-common-divisor-of-strings/) | LeetCode 1071 | Easy |
| 3 | [GCD and LCM](https://www.codechef.com/problems/FLOW016) | CodeChef FLOW016 | Easy |
| 4 | [Common Divisors](https://codeforces.com/problemset/problem/1203/C) | Codeforces 1203C | 1300 |
| 5 | [Number of Subarrays With GCD Equal to K](https://leetcode.com/problems/number-of-subarrays-with-gcd-equal-to-k/) | LeetCode 2447 | Medium |
| 6 | [Row GCD](https://codeforces.com/problemset/problem/1458/A) | Codeforces 1458A | 1600 |

## Topic 2 — Time Complexity of Euclid's Algorithm

Euclid's algorithm runs in O(log min(a, b)) steps, because every two steps the larger number at least halves.

**Proof (step by step)**

**Our claim.** If a ≥ b > 0, then:

```text
a % b < a / 2                           ... Equation (1)
```

In words: after one mod, the remainder is less than half of a.

**Step 1 — Split into two cases on b.** Either b is small (b ≤ a/2) or b is big (b > a/2).

**Step 2 — Case 1: b ≤ a/2.**

A remainder is always smaller than the divisor:

```text
a % b < b ≤ a/2
```

So a % b < a/2. Example: a = 20, b = 6 → 20 % 6 = 2 < 10.

**Step 3 — Case 2: b > a/2.**

Now b fits into a only once (2·b would be more than a), so the quotient is 1:

```text
a % b = a − 1·b = a − b
```

Since b > a/2:

```text
a − b < a − a/2 = a/2
```

So a % b < a/2. Example: a = 20, b = 15 → 20 % 15 = 5 < 10.

Both cases give Equation (1). ✔

**Step 4 — Look at two steps of the algorithm.**

```text
(a, b)  →  (b, a % b)  →  (a % b, b % (a % b))
```

After two steps, the first number went from a to a % b, which is less than a/2 by Equation (1). So every two steps, the first number at least halves:

```text
a  →  a/2  →  a/4  →  a/8  → ...  →  a / 2^k
```

**Step 5 — Count the steps.**

The numbers are positive integers, so the process must stop once a / 2^k < 1:

```text
a / 2^k < 1
      a < 2^k
      k > log₂ a
```

So there are at most about log₂ a halvings, which is at most 2·log₂ a steps. That is **O(log a)**.

Check: a = 10^9 → log₂(10^9) ≈ 30, so at most about 60 steps.

**Worst case:** two consecutive Fibonacci numbers. Each step only moves one place down the Fibonacci sequence (Lamé's theorem), which is the slowest possible.

**Code to count steps (C++)**

```cpp
int steps = 0;
int gcdCount(int a, int b) {
    if (b == 0) return a;
    steps++;
    return gcdCount(b, a % b);
}
```

**Example test cases**

```text
Input (a b)       Output (gcd steps)
48 18             6 3
89 55             1 9
1000000000 1      1 1
```

**Explanation**

- 89, 55 are consecutive Fibonacci numbers: 89→55→34→21→13→8→5→3→2→1→0, the worst case, but still only 9 steps.
- (10^9, 1): 10^9 % 1 = 0 immediately, so 1 step.
- Even for a, b near 10^18 the count stays below about 90 steps.

**Complexity:** time O(log min(a, b)); recursion depth is the same, so space O(log min(a, b)) (O(1) with a loop).

**Practice**

| # | Problem | Site | Level |
| --- | --- | --- | --- |
| 1 | [EhAb AnD gCd](https://codeforces.com/problemset/problem/1325/A) | Codeforces 1325A | 800 |

## Topic 3 — Extended Euclid's Algorithm (the idea)

Extended Euclid finds integers x and y with a·x + b·y = gcd(a, b), by running normal Euclid and building x, y on the way back from the recursion.

**Bezout's identity:** for any a, b, such x and y always exist (they can be negative).

**Derivation (step by step, like in class)**

**Our goal.** Let g = gcd(a, b). We want integers x and y such that:

```text
a·x + b·y = g                         ... Equation (1)
```

**Step 1 — Solve the easiest case first (b = 0).**

When b = 0, gcd(a, 0) = a, so g = a. Put b = 0 into Equation (1):

```text
a·x + 0·y = a
     a·x = a
       x = 1        (y can be anything, so take y = 0)
```

So for b = 0: **x = 1, y = 0**. This is the base case of the recursion.

**Step 2 — Use what Euclid already tells us.**

From Topic 1, gcd(a, b) = gcd(b, a % b). Both pairs have the same g.

Assume the recursion has already solved the smaller pair (b, a % b) and returned x1, y1. That means:

```text
b·x1 + (a % b)·y1 = g                 ... Equation (2)
```

We know x1 and y1. We need x and y for (a, b).

**Step 3 — Write a % b without the % sign.**

Remainder = dividend − quotient × divisor. The quotient is a / b (integer division):

```text
a % b = a − (a/b)·b                   ... Equation (3)
```

Check with numbers: 35 % 15 = 35 − (35/15)·15 = 35 − 2·15 = 5. Correct.

**Step 4 — Put Equation (3) into Equation (2).**

Replace (a % b) in Equation (2) with a − (a/b)·b:

```text
b·x1 + (a − (a/b)·b)·y1 = g
```

**Step 5 — Open the bracket.**

Multiply y1 into both terms inside the bracket:

```text
b·x1 + a·y1 − (a/b)·b·y1 = g
```

**Step 6 — Put the a term first, and collect all b terms together.**

The a term is a·y1. The b terms are b·x1 and −(a/b)·b·y1. Take b common from them:

```text
a·y1 + b·x1 − b·(a/b)·y1 = g
a·(y1) + b·(x1 − (a/b)·y1) = g      ... Equation (4)
```

**Step 7 — Compare Equation (4) with Equation (1).**

```text
Equation (1):  a·( x  ) + b·(        y         ) = g
Equation (4):  a·( y1 ) + b·( x1 − (a/b)·y1  ) = g
```

The shapes match, so whatever multiplies a is x, and whatever multiplies b is y:

```text
x = y1
y = x1 − (a/b)·y1
```

**Result:** call the function on (b, a % b), get x1, y1, and return x = y1, y = x1 − (a/b)·y1. The table below checks these formulas with real numbers.

**Hand trace (35, 15)**

| Call (a, b) | a / b | x | y | Check a·x + b·y |
| --- | --- | --- | --- | --- |
| (5, 0) | — | 1 | 0 | 5·1 + 0 = 5 |
| (15, 5) | 3 | 0 | 1 − 3·0 = 1 | 15·0 + 5·1 = 5 |
| (35, 15) | 2 | 1 | 0 − 2·1 = −2 | 35·1 + 15·(−2) = 5 |

Read the table from the bottom call (5, 0) upward: that is the order the recursion returns.

**Example test cases**

```text
Input (a b)    Output (g x y)
35 15          5 1 -2
30 20          10 1 -1
99 78          3 -11 14
```

**Explanation**

- 30·1 + 20·(−1) = 10.
- 99·(−11) + 78·14 = −1089 + 1092 = 3.
- The pair is not unique: (x + b/g·k, y − a/g·k) also works for any integer k.

**Points to remember**

- a·x + b·y = c has an integer solution only if gcd(a, b) divides c.
- Then multiply x, y by c / g to get one solution.

**Practice**

| # | Problem | Site | Level |
| --- | --- | --- | --- |
| 1 | [Water and Jug Problem](https://leetcode.com/problems/water-and-jug-problem/) | LeetCode 365 | Medium |
| 2 | [The Football Season](https://codeforces.com/problemset/problem/1244/C) | Codeforces 1244C | 2000 |

## Topic 4 — Extended Euclidean Algorithm: Implementation

The code is normal recursive gcd plus two lines that set x = y1 and y = x1 − (a/b)·y1 after the call returns; its main use in CP is the modular inverse.

**Code (C++)**

```cpp
long long extgcd(long long a, long long b, long long &x, long long &y) {
    if (b == 0) { x = 1; y = 0; return a; }
    long long x1, y1;
    long long g = extgcd(b, a % b, x1, y1);
    x = y1;
    y = x1 - (a / b) * y1;
    return g;
}

int main() {
    long long a, b, x, y;
    cin >> a >> b;
    long long g = extgcd(a, b, x, y);
    cout << g << " " << x << " " << y << "\n";
}
```

**Use: modular inverse**

**Our goal.** Find x such that:

```text
a·x ≡ 1 (mod m)                       ... Equation (1)
```

This x is the inverse of a mod m. It exists only when gcd(a, m) = 1.

**Step 1 — Run Extended Euclid on (a, m).** It gives x, y with:

```text
a·x + m·y = gcd(a, m)                 ... Equation (2)
```

**Step 2 — Use gcd(a, m) = 1.** Equation (2) becomes:

```text
a·x + m·y = 1                         ... Equation (3)
```

**Step 3 — Take both sides mod m.** m·y is a multiple of m, so m·y % m = 0:

```text
(a·x + m·y) % m = 1 % m
(a·x) % m + 0    = 1
           a·x ≡ 1 (mod m)
```

This is exactly Equation (1), so **the x from Extended Euclid is the inverse**.

**Step 4 — Fix a negative x.** x can come out negative. Adding m does not change it mod m, so return (x % m + m) % m.

Check: a = 3, m = 11 → Extended Euclid gives 3·4 + 11·(−1) = 1 → x = 4, and 3·4 = 12 ≡ 1 (mod 11).

```cpp
long long modInverse(long long a, long long m) {
    long long x, y;
    long long g = extgcd(a, m, x, y);
    if (g != 1) return -1;               // inverse does not exist
    return (x % m + m) % m;
}
```

**Example test cases**

```text
Input (a m)    Output (inverse)
3 11           4
10 17          12
2 4            -1
```

**Explanation**

- 3 · 4 = 12 = 11 + 1 → 12 % 11 = 1. Here extgcd gives x = 4, y = −1: 3·4 + 11·(−1) = 1.
- 10 · 12 = 120 = 7·17 + 1 → inverse is 12.
- gcd(2, 4) = 2, not 1 → no inverse → −1.

**Complexity:** O(log min(a, b)), same as gcd.

**Points to remember**

- Pass x and y by reference (`&`), or the caller never sees them.
- Use `long long`: (a/b)·y1 can grow past int range.
- Always normalise a negative x with `(x % m + m) % m`.

**Practice**

| # | Problem | Site | Level |
| --- | --- | --- | --- |
| 1 | [Line](https://codeforces.com/problemset/problem/7/C) | Codeforces 7C | 1800 |
| 2 | [The Football Season](https://codeforces.com/problemset/problem/1244/C) | Codeforces 1244C | 2000 |

## Final Revision — Which Tool When

Number Theory - 2 is one recursion, gcd(a, b) = gcd(b, a % b), plus its extended form for x and y.

| Situation | Use | Time |
| --- | --- | --- |
| gcd / lcm of two numbers | Euclid (Topic 1) | O(log min(a, b)) |
| gcd of an array | Fold `g = gcd(g, x)` (Topic 1) | O(n log max) |
| How fast is gcd? | Halves every 2 steps, worst case Fibonacci (Topic 2) | O(log) |
| Find x, y with a·x + b·y = gcd | Extended Euclid (Topics 3, 4) | O(log) |
| Does a·x + b·y = c have a solution? | Yes only if gcd(a, b) divides c (Topic 3) | O(log) |
| a⁻¹ mod m | extgcd(a, m), x normalised; only if gcd = 1 (Topic 4) | O(log) |

**Practice ladder (solve in this order)**

1. [Find Greatest Common Divisor of Array](https://leetcode.com/problems/find-greatest-common-divisor-of-array/) — LeetCode 1979
2. [GCD and LCM](https://www.codechef.com/problems/FLOW016) — CodeChef FLOW016
3. [EhAb AnD gCd](https://codeforces.com/problemset/problem/1325/A) — Codeforces 1325A
4. [Greatest Common Divisor of Strings](https://leetcode.com/problems/greatest-common-divisor-of-strings/) — LeetCode 1071
5. [Common Divisors](https://codeforces.com/problemset/problem/1203/C) — Codeforces 1203C
6. [Number of Subarrays With GCD Equal to K](https://leetcode.com/problems/number-of-subarrays-with-gcd-equal-to-k/) — LeetCode 2447
7. [Water and Jug Problem](https://leetcode.com/problems/water-and-jug-problem/) — LeetCode 365
8. [Row GCD](https://codeforces.com/problemset/problem/1458/A) — Codeforces 1458A
9. [Line](https://codeforces.com/problemset/problem/7/C) — Codeforces 7C
10. [The Football Season](https://codeforces.com/problemset/problem/1244/C) — Codeforces 1244C
