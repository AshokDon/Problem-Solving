# Number Theory - 3

Dec 7, 2026 · @Kiran

## Topic 1 — Modulo Properties

You can take % m after every addition, subtraction and multiplication without changing the final answer, which keeps numbers small; division is the exception and needs an inverse (Topic 3).

**Why % 1e9+7?** Answers like n! or 2^n overflow `long long` fast. Problems ask for the answer mod M = 10^9 + 7, a prime that fits in int, and whose square still fits in `long long`.

**The rules**

| Operation | Rule |
| --- | --- |
| Add | (a + b) % m = ((a % m) + (b % m)) % m |
| Subtract | (a − b) % m = ((a % m) − (b % m) + m) % m |
| Multiply | (a · b) % m = ((a % m) · (b % m)) % m |
| Power | a^b % m = (a % m)^b % m |
| Divide | (a / b) % m ≠ ((a % m) / (b % m)) % m → use a · b⁻¹ % m |

**Why the multiply rule works (step by step)**

**Our claim.**

```text
(a·b) % m = ((a % m)·(b % m)) % m      ... Equation (1)
```

**Step 1 — Write a and b as "quotient × m + remainder".**

```text
a = q1·m + r1,   where r1 = a % m
b = q2·m + r2,   where r2 = b % m
```

Example (m = 5): 17 = 3·5 + 2 → r1 = 2; 23 = 4·5 + 3 → r2 = 3.

**Step 2 — Multiply them.**

```text
a·b = (q1·m + r1)·(q2·m + r2)
    = q1·q2·m·m + q1·m·r2 + q2·m·r1 + r1·r2
```

**Step 3 — Take m common from the first three terms.**

```text
a·b = m·(q1·q2·m + q1·r2 + q2·r1) + r1·r2
```

**Step 4 — Take mod m on both sides.** The first part is a multiple of m, so it becomes 0:

```text
(a·b) % m = 0 + (r1·r2) % m
           = ((a % m)·(b % m)) % m
```

That is Equation (1). ✔ The add and subtract rules come out the same way.

Check: 17·23 = 391 → 391 % 5 = 1. Using remainders: (2·3) % 5 = 6 % 5 = 1. Same answer.

**Code (C++) — n! mod M**

```cpp
const long long MOD = 1e9 + 7;

long long factMod(int n) {
    long long ans = 1;
    for (int i = 2; i <= n; i++)
        ans = ans * i % MOD;           // take mod after every multiply
    return ans;
}

long long subMod(long long a, long long b) {
    return ((a - b) % MOD + MOD) % MOD;   // never negative
}
```

**Example test cases**

```text
Input                 Output
factMod(5)            120
factMod(20)           146326063
subMod(3, 7), M = 5   1   (plain C++ (3 - 7) % 5 gives -4)
```

**Explanation**

- 20! = 2432902008176640000 still fits in `long long`, but 21! does not; taking % M at each step keeps every value below M.
- In C++, % keeps the sign of the left side, so −4 % 5 = −4. Adding M once fixes it: −4 + 5 = 1.
- ans · i is at most about 10^9 · 10^9 = 10^18 < 9.2 · 10^18, so `long long` is safe.

**Points to remember**

- Multiply in `long long`, then take %. Two ints multiplied overflow before the %.
- Every subtraction under mod: add M before the final %.

**Practice**

| # | Problem | Site | Level |
| --- | --- | --- | --- |
| 1 | [Smallest Integer Divisible by K](https://leetcode.com/problems/smallest-integer-divisible-by-k/) | LeetCode 1015 | Medium |
| 2 | [Concatenation of Consecutive Binary Numbers](https://leetcode.com/problems/concatenation-of-consecutive-binary-numbers/) | LeetCode 1680 | Medium |

## Topic 2 — Fast Modulo Exponentiation using Bitmasks

To compute a^b % m in O(log b), read b in binary: square a at every bit, and multiply it into the answer only where the bit is 1.

**Idea (step by step)**

**Our goal.** Compute a^b quickly, without multiplying a by itself b times.

**Step 1 — Write b in binary.** Take b = 13:

```text
13 = 1101 (binary) = 1·8 + 1·4 + 0·2 + 1·1 = 8 + 4 + 1    ... Equation (1)
```

**Step 2 — Use the power rule a^(p + q) = a^p · a^q.** Put Equation (1) into the power:

```text
a^13 = a^(8 + 4 + 1)
     = a^8 · a^4 · a^1                     ... Equation (2)
```

So we only need a^1, a^2, a^4, a^8, … and we multiply the ones whose bit is 1.

**Step 3 — Get each power from the previous one by squaring.**

```text
a^2 = (a^1)²
a^4 = (a^2)²
a^8 = (a^4)²
```

One multiplication each, so going from a^1 to a^8 takes only 3 squarings.

**Step 4 — Read the bits from right to left.**

- `b & 1` gives the last bit. If it is 1, multiply the current power into the answer.
- Square the current power (a → a² → a⁴ → …).
- `b >>= 1` removes the last bit. Repeat until b = 0.

**Step 5 — Count the work.** b has about log₂ b bits, and each bit costs at most 2 multiplications, so the time is O(log b).

**Code (C++)**

```cpp
long long power(long long a, long long b, long long m) {
    long long ans = 1;
    a %= m;
    while (b > 0) {
        if (b & 1) ans = ans * a % m;   // bit is 1 → use this power
        a = a * a % m;                  // a, a^2, a^4, a^8 ...
        b >>= 1;                        // next bit
    }
    return ans;
}
```

**Dry run (3^13, no mod)**

| b (binary) | last bit | ans | a after squaring |
| --- | --- | --- | --- |
| 1101 | 1 | 3 | 9 |
| 110 | 0 | 3 | 81 |
| 11 | 1 | 3 · 81 = 243 | 6561 |
| 1 | 1 | 243 · 6561 = 1594323 | — |

**Example test cases**

```text
Input (a b m)                Output
3 13 1000000007              1594323
2 10 1000                    24
2 1000000000000000000 1e9+7  719476260
```

**Explanation**

- 2^10 = 1024 → 1024 % 1000 = 24.
- b = 10^18 has about 60 bits, so the loop runs only about 60 times; a plain loop would need 10^18 multiplications.

**Complexity:** O(log b) time, O(1) space.

**Points to remember**

- `a %= m` first, in case a is already bigger than m.
- Every multiply is `long long` and followed by `% m`.

**Practice**

| # | Problem | Site | Level |
| --- | --- | --- | --- |
| 1 | [Pow(x, n)](https://leetcode.com/problems/powx-n/) | LeetCode 50 | Medium |
| 2 | [Count Good Numbers](https://leetcode.com/problems/count-good-numbers/) | LeetCode 1922 | Medium |
| 3 | [Super Pow](https://leetcode.com/problems/super-pow/) | LeetCode 372 | Medium |
| 4 | [Alice and the List of Presents](https://codeforces.com/problemset/problem/1236/B) | Codeforces 1236B | 1500 |

## Topic 3 — Multiplicative Modulo Inverse using Extended Euclid

The inverse of a mod m is the x with a·x ≡ 1 (mod m); Extended Euclid finds it in O(log m), and it exists only when gcd(a, m) = 1.

**Why you need it:** (a / b) % m is not (a % m) / (b % m). Instead, compute a · b⁻¹ % m.

**Idea (step by step)**

**Our goal.** Find x such that:

```text
a·x ≡ 1 (mod m)                       ... Equation (1)
```

**Step 1 — Run Extended Euclid on (a, m).** It gives x, y with:

```text
a·x + m·y = gcd(a, m)                 ... Equation (2)
```

**Step 2 — The inverse needs gcd(a, m) = 1.** Then Equation (2) becomes:

```text
a·x + m·y = 1                         ... Equation (3)
```

(If gcd(a, m) = g > 1, the left side of (2) is always a multiple of g, so it can never be 1 mod m: no inverse.)

**Step 3 — Take both sides of Equation (3) mod m.** m·y is a multiple of m, so it becomes 0:

```text
(a·x + m·y) % m = 1 % m
(a·x) % m + 0    = 1
           a·x ≡ 1 (mod m)
```

This is Equation (1), so **the x from Extended Euclid is the inverse**.

**Step 4 — Fix a negative x.** x may be negative. Adding m keeps the same value mod m, so return (x % m + m) % m.

**Step 5 — Use it for division.**

```text
(a / b) % m = (a · b⁻¹) % m
```

Check: 10 / 5 = 2. Mod M = 10^9 + 7: 5⁻¹ = 400000003, and 10 · 400000003 % M = 2. Same answer.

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

long long modInverse(long long a, long long m) {
    long long x, y;
    if (extgcd(a, m, x, y) != 1) return -1;   // no inverse
    return (x % m + m) % m;
}
```

**Example test cases**

```text
Input (a m)        Output
3 11               4
10 17              12
5 1000000007       400000003
6 9                -1
```

**Explanation**

- 3 · 4 = 12 ≡ 1 (mod 11).
- 5 · 400000003 = 2000000015 = 2·(10^9 + 7) + 1 ≡ 1. So (10 / 5) mod M = 10 · 400000003 % M = 2, as expected.
- gcd(6, 9) = 3 ≠ 1, so no inverse exists.

**Complexity:** O(log m).

**Points to remember**

- Works for any m, prime or not, as long as gcd(a, m) = 1.
- When m is prime, `power(a, m - 2, m)` from Topic 2 gives the same answer.

**Practice**

| # | Problem | Site | Level |
| --- | --- | --- | --- |
| 1 | [Number of Ways to Reach a Position After Exactly k Steps](https://leetcode.com/problems/number-of-ways-to-reach-a-position-after-exactly-k-steps/) | LeetCode 2400 | Medium |
| 2 | [Santa's Bot](https://codeforces.com/problemset/problem/1279/D) | Codeforces 1279D | 1700 |
| 3 | [Beautiful Numbers](https://codeforces.com/problemset/problem/300/C) | Codeforces 300C | 1800 |

## Topic 4 — Big GCD (huge number as a string)

To get gcd(A, B) when B has hundreds of digits, compute B % A digit by digit with the modulo rules, then finish with normal gcd(A, B % A).

**Problem shape (SPOJ GCD2):** A ≤ 40000, B has up to 250 digits. B does not fit in any integer type.

**Idea (step by step)**

**Step 1 — Reduce the problem.** From Number Theory - 2, gcd(A, B) = gcd(B, A % B). Swap the roles:

```text
gcd(A, B) = gcd(A, B % A)              ... Equation (1)
```

B % A is smaller than A (≤ 40000), so it fits in int. We only need B % A.

**Step 2 — See how a number is built from its digits.** Reading B = 1234 left to right:

```text
1
1·10 + 2 = 12
12·10 + 3 = 123
123·10 + 4 = 1234
```

Each step: new = old·10 + d                ... Equation (2)

**Step 3 — Take mod A on Equation (2), using Topic 1 rules.**

```text
new % A = (old·10 + d) % A
        = ((old % A)·10 + d) % A
```

So we never store the big number, only r = old % A:

```text
r = (r·10 + d) % A                     ... Equation (3)
```

**Step 4 — Check with B = 1234, A = 7.**

```text
d = 1: r = (0·10 + 1) % 7 = 1
d = 2: r = (1·10 + 2) % 7 = 12 % 7 = 5
d = 3: r = (5·10 + 3) % 7 = 53 % 7 = 4
d = 4: r = (4·10 + 4) % 7 = 44 % 7 = 2
```

Direct: 1234 = 176·7 + 2 → 1234 % 7 = 2. Same. ✔

**Step 5 — Finish.** Answer = gcd(A, r). Special case A = 0: gcd(0, B) = B, so print B as it is.

**Code (C++)**

```cpp
int main() {
    int t; cin >> t;
    while (t--) {
        int a; string b;
        cin >> a >> b;
        if (a == 0) { cout << b << "\n"; continue; }
        int r = 0;
        for (char c : b) r = (r * 10 + (c - '0')) % a;   // r = B % A
        cout << __gcd(a, r) << "\n";
    }
}
```

**Example test cases**

```text
Input
3
2 6
10 11
12 123456789012345678901234567890

Output
2
1
6
```

**Explanation**

- (2, 6): 6 % 2 = 0 → gcd(2, 0) = 2.
- (10, 11): 11 % 10 = 1 → gcd(10, 1) = 1.
- (12, 30-digit B): reading digits gives B % 12 = 6 → gcd(12, 6) = 6.

**Complexity:** O(len(B) + log A) per test.

**Points to remember**

- r · 10 + d stays below 10 · 40000 + 9, so `int` is enough here.
- `__gcd(a, 0) = a`, so B % A = 0 is handled without a special case.

**Practice**

| # | Problem | Site | Level |
| --- | --- | --- | --- |
| 1 | [Find the Divisibility Array of a String](https://leetcode.com/problems/find-the-divisibility-array-of-a-string/) | LeetCode 2575 | Medium |
| 2 | [GCD2 — GCD2](https://www.spoj.com/problems/GCD2/) | SPOJ | Easy |

## Topic 5 — Yet Another Counting Problem (Codeforces 1342C)

The pattern of ((x mod a) mod b) vs ((x mod b) mod a) repeats every a·b numbers, so precompute one period with a prefix sum and answer huge ranges in O(1).

**Problem:** given a, b (≤ 200) and q queries \[l, r\] (r up to 10^18), count x in \[l, r\] with ((x mod a) mod b) ≠ ((x mod b) mod a).

**Idea (step by step)**

Call x "bad" if ((x mod a) mod b) ≠ ((x mod b) mod a).

**Step 1 — Show the pattern repeats every p = a·b.**

a·b is a multiple of a, so adding it does not change the remainder mod a:

```text
(x + a·b) mod a = x mod a              ... Equation (1)
```

a·b is also a multiple of b, so:

```text
(x + a·b) mod b = x mod b              ... Equation (2)
```

Both sides of the "bad" test only use x mod a and x mod b. By (1) and (2), x + a·b gives the same result as x. So bad(x + p) = bad(x).

**Step 2 — Precompute one period.**

```text
pre[i] = number of bad x in [0, i],   for i = 0 .. p−1
```

**Step 3 — Count bad numbers in \[0, n\].** Divide n by p:

```text
n = k·p + r,   where k = n / p,  r = n % p
```

&#91;0, n\] = k full blocks of length p, plus \[0, r\] at the start of the next block. Each full block has pre\[p−1\] bad numbers:

```text
f(n) = k·pre[p−1] + pre[r]             ... Equation (3)
```

**Step 4 — Count in \[l, r\].** Remove the part before l:

```text
answer = f(r) − f(l − 1)
```

**Step 5 — Check with a = 4, b = 6, n = 30.** p = 24, pre\[23\] = 12 (bad: 6–11 and 18–23). 30 = 1·24 + 6 → k = 1, r = 6, pre\[6\] = 1 (only 6).

```text
f(30) = 1·12 + 1 = 13
```

Brute force: bad x ≤ 30 are 6–11, 18–23 and 30 → 6 + 6 + 1 = 13. Same. ✔

**Code (C++)**

```cpp
int main() {
    int t; cin >> t;
    while (t--) {
        long long a, b; int q;
        cin >> a >> b >> q;
        long long p = a * b;
        vector<long long> pre(p);
        for (long long i = 0; i < p; i++) {
            int bad = ((i % a) % b) != ((i % b) % a);
            pre[i] = (i ? pre[i - 1] : 0) + bad;
        }
        auto f = [&](long long n) {           // count in [0, n]
            return (n / p) * pre[p - 1] + pre[n % p];
        };
        while (q--) {
            long long l, r; cin >> l >> r;
            cout << f(r) - f(l - 1) << " ";
        }
        cout << "\n";
    }
}
```

**Example test case** (Codeforces sample)

```text
Input
2
4 6 5
1 1
1 3
1 5
1 7
1 9
7 10 2
7 8
100 200

Output
0 0 0 2 4
0 91
```

**Explanation (a = 4, b = 6, p = 24)**

- Bad x in one period \[0, 23\]: 6–11 and 18–23, so pre\[23\] = 12.
- x = 6: (6 % 4) % 6 = 2, but (6 % 6) % 4 = 0 → differ → bad.
- Query \[1, 9\]: bad values are 6, 7, 8, 9 → 4. Query \[1, 7\]: 6, 7 → 2.
- l ≥ 1, so l − 1 ≥ 0 and f never sees a negative n.

**Complexity:** O(a·b) build per test, O(1) per query.

**Practice**

| # | Problem | Site | Level |
| --- | --- | --- | --- |
| 1 | [Subarray Sums Divisible by K](https://leetcode.com/problems/subarray-sums-divisible-by-k/) | LeetCode 974 | Medium |
| 2 | [Yet Another Counting Problem](https://codeforces.com/problemset/problem/1342/C) | Codeforces 1342C | 1600 |

## Final Revision — Which Tool When

Number Theory - 3 is about keeping numbers small with % and using that to handle huge powers, division, huge inputs and huge ranges.

| Situation | Use | Time |
| --- | --- | --- |
| Answer overflows, asked mod 1e9+7 | % after every +, −, ×; add m after − (Topic 1) | O(1) per step |
| a^b mod m, b up to 10^18 | Fast power with bits of b (Topic 2) | O(log b) |
| Division under mod | Multiply by inverse from Extended Euclid (Topic 3) | O(log m) |
| gcd with a number too big for long long | B % A digit by digit, then gcd (Topic 4) | O(len B) |
| Count over a huge range with a repeating pattern | Find the period, prefix sum over one period (Topic 5) | O(period) + O(1) per query |

**Practice ladder (solve in this order)**

1. [Pow(x, n)](https://leetcode.com/problems/powx-n/) — LeetCode 50
2. [Count Good Numbers](https://leetcode.com/problems/count-good-numbers/) — LeetCode 1922
3. [GCD2](https://www.spoj.com/problems/GCD2/) — SPOJ
4. [Find the Divisibility Array of a String](https://leetcode.com/problems/find-the-divisibility-array-of-a-string/) — LeetCode 2575
5. [Smallest Integer Divisible by K](https://leetcode.com/problems/smallest-integer-divisible-by-k/) — LeetCode 1015
6. [Subarray Sums Divisible by K](https://leetcode.com/problems/subarray-sums-divisible-by-k/) — LeetCode 974
7. [Super Pow](https://leetcode.com/problems/super-pow/) — LeetCode 372
8. [Concatenation of Consecutive Binary Numbers](https://leetcode.com/problems/concatenation-of-consecutive-binary-numbers/) — LeetCode 1680
9. [Number of Ways to Reach a Position After Exactly k Steps](https://leetcode.com/problems/number-of-ways-to-reach-a-position-after-exactly-k-steps/) — LeetCode 2400
10. [Alice and the List of Presents](https://codeforces.com/problemset/problem/1236/B) — Codeforces 1236B
11. [Yet Another Counting Problem](https://codeforces.com/problemset/problem/1342/C) — Codeforces 1342C
12. [Santa's Bot](https://codeforces.com/problemset/problem/1279/D) — Codeforces 1279D
13. [Beautiful Numbers](https://codeforces.com/problemset/problem/300/C) — Codeforces 300C
