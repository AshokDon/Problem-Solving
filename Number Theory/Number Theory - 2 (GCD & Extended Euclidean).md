# Number Theory - 2

Dec 7, 2026 · @ASHOK

## Topic 1 — GCD using Euclid's Algorithm

gcd(a, b) = gcd(b, a % b), and gcd(a, 0) = a; repeating this shrinks the numbers fast until one becomes 0.

**Why it works**

- Any number d that divides both a and b also divides a − b, a − 2b, … and so a % b.
- So (a, b) and (b, a % b) have exactly the same common divisors, and the same greatest one.
- When the second number becomes 0, the first one is the answer.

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

**Key fact:** if a ≥ b, then a % b < a / 2.

- Case b ≤ a/2: a % b < b ≤ a/2.
- Case b > a/2: a % b = a − b < a/2.

**Putting it together**

1. One step: (a, b) → (b, a % b).
2. Two steps: (a, b) → (b, a % b) → (a % b, …). The first number went from a to a % b, which is less than a/2.
3. A number can be halved only about log₂ a times before it hits 0, so the step count is at most about 2 · log₂ a.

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

**Derivation**

1. Base case b = 0: gcd = a, and a·1 + 0·0 = a → x = 1, y = 0.
2. Otherwise, suppose the recursive call on (b, a % b) gave x1, y1:
   - b·x1 + (a % b)·y1 = g
3. Write a % b = a − (a / b)·b (integer division):
   - b·x1 + (a − (a/b)·b)·y1 = g
   - a·y1 + b·(x1 − (a/b)·y1) = g
4. So for (a, b): **x = y1, y = x1 − (a / b) · y1**.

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

The inverse of a mod m is the number x with a·x ≡ 1 (mod m). It exists only when gcd(a, m) = 1.

- Run extgcd(a, m) → a·x + m·y = 1.
- Take both sides mod m: a·x ≡ 1. So x is the inverse.
- x can be negative, so return (x % m + m) % m.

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
