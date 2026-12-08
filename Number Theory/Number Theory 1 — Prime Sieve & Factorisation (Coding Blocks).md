# Number Theory - 1

Dec 7, 2026 · @Kiran

## Topic 1 — Prime Sieve (Sieve of Eratosthenes)

The sieve finds every prime up to N in O(N log log N), so after one precompute, any "is x prime?" check for x ≤ N is O(1).

**Idea**

- Assume every number from 2 is prime.
- Take the smallest unmarked number i. It is prime. Mark all its multiples as not prime.
- Start marking from i\*i, because smaller multiples (2i, 3i, …) were already marked by smaller primes.
- Stop when i\*i > N.

**Code (C++)**

```cpp
const int N = 1000000;
vector<bool> isPrime(N + 1, true);

void sieve() {
    isPrime[0] = isPrime[1] = false;
    for (long long i = 2; i * i <= N; i++) {
        if (isPrime[i]) {
            for (long long j = i * i; j <= N; j += i)
                isPrime[j] = false;
        }
    }
}
```

**Dry run (N = 20)**

1. i = 2 → mark 4, 6, 8, …, 20
2. i = 3 → mark 9, 15 (12, 18 already marked)
3. i = 4 → already marked, skip
4. i = 5 → 25 > 20, stop
5. Primes left: 2 3 5 7 11 13 17 19

**Example test cases** (print all primes ≤ N)

```text
Input        Output
30           2 3 5 7 11 13 17 19 23 29
2            2
1            (nothing)
```

**Explanation**

- N = 30: the outer loop runs for i = 2, 3, 4, 5 and stops at i = 6 because 6·6 = 36 > 30. 25 gets marked by 5, so no composite survives.
- N = 2: the loop never runs (2·2 > 2), and 2 stays prime.
- N = 1: 0 and 1 are set to false by hand, so nothing is printed.

**Complexity:** time O(N log log N), space O(N).

**Points to remember**

- Use `long long` for i\*i to avoid overflow.
- Run the sieve once in `main`, not per test case.
- Practical limit: N up to about 10^7 with `vector<bool>` / `bitset`.

**Practice**

| # | Problem | Site | Level |
| --- | --- | --- | --- |
| 1 | [Count Primes](https://leetcode.com/problems/count-primes/) | LeetCode 204 | Easy |
| 2 | [Closest Prime Numbers in Range](https://leetcode.com/problems/closest-prime-numbers-in-range/) | LeetCode 2523 | Medium |
| 3 | [Noldbach Problem](https://codeforces.com/problemset/problem/17/A) | Codeforces 17A | 1000 |
| 4 | [Sherlock and his girlfriend](https://codeforces.com/problemset/problem/776/B) | Codeforces 776B | 1200 |

## Topic 2 — Prime Visits (count primes in a range)

For many queries "how many primes are in \[a, b\]?", sieve once, build a prefix count, and answer each query in O(1).

**Problem shape:** Q queries, each gives a and b (b ≤ 10^6). Print the number of primes in \[a, b\].

**Idea**

- Sieve up to max b.
- `cnt[i]` = number of primes in \[1, i\].
- Answer = `cnt[b] - cnt[a-1]`.

**Code (C++)**

```cpp
const int N = 1000000;
vector<bool> isPrime(N + 1, true);
int cnt[N + 1];

void build() {
    isPrime[0] = isPrime[1] = false;
    for (long long i = 2; i * i <= N; i++)
        if (isPrime[i])
            for (long long j = i * i; j <= N; j += i) isPrime[j] = false;
    for (int i = 1; i <= N; i++) cnt[i] = cnt[i - 1] + isPrime[i];
}

int main() {
    build();
    int q; cin >> q;
    while (q--) {
        int a, b; cin >> a >> b;
        cout << cnt[b] - cnt[a - 1] << "\n";
    }
}
```

**Example test case**

```text
Input
3
1 10
11 20
5 5

Output
4
4
1
```

**Explanation** (cnt\[0\] = 0, cnt\[4\] = 2, cnt\[5\] = 3, cnt\[10\] = 4, cnt\[20\] = 8)

- &#91;1, 10\] → cnt\[10\] − cnt\[0\] = 4 → primes 2, 3, 5, 7.
- &#91;11, 20\] → cnt\[20\] − cnt\[10\] = 8 − 4 = 4 → primes 11, 13, 17, 19.
- &#91;5, 5\] → cnt\[5\] − cnt\[4\] = 3 − 2 = 1 → just 5.

**Complexity:** precompute O(N log log N), each query O(1).

**Points to remember**

- Watch a = 0 or a = 1: keep `cnt[0] = 0` and guard `a-1 ≥ 0`.
- Use fast I/O (`ios::sync_with_stdio(false); cin.tie(nullptr);`) when Q is large.

**Practice**

| # | Problem | Site | Level |
| --- | --- | --- | --- |
| 1 | [Prime In Diagonal](https://leetcode.com/problems/prime-in-diagonal/) | LeetCode 2614 | Easy |
| 2 | [T-primes](https://codeforces.com/problemset/problem/230/B) | Codeforces 230B | 1300 |
| 3 | [K-Prime](https://www.codechef.com/problems/KPRIME) | CodeChef KPRIME | Medium |

## Topic 3 — Bitset Sieve

A `bitset` stores one bit per number instead of one int (4 bytes), so the same sieve uses about 32× less memory and runs faster.

**Idea**

- Same Eratosthenes logic.
- `bitset<N> b` — bit = 1 means "prime".
- `b.set()` makes all 1, then reset 0 and 1.
- While sieving, also push each prime into a `vector<int> primes` — later topics reuse this list.

**Code (C++)**

```cpp
const int N = 10000000;      // 10^7
bitset<N + 1> b;
vector<int> primes;

void sieve() {
    b.set();
    b[0] = b[1] = 0;
    for (long long i = 2; i <= N; i++) {
        if (b[i]) {
            primes.push_back(i);
            for (long long j = i * i; j <= N; j += i) b[j] = 0;
        }
    }
}
```

**Memory check (N = 10^7)**

| Storage | Approx. memory |
| --- | --- |
| `int arr[N]` | 40 MB |
| `bool arr[N]` | 10 MB |
| `bitset<N>` | 1.25 MB |

**Example test cases** (count primes ≤ N = `primes.size()`)

```text
Input        Output
10           4
100          25
10000000     664579
```

**Explanation**

- N = 10 → `primes` = {2, 3, 5, 7}, size 4.
- N = 10^7 → 664579 primes, and the bitset used only about 1.25 MB to find them.
- `primes[0..4]` = 2 3 5 7 11 — the list is already sorted, ready for Topics 4, 6 and 9.

**Complexity:** time O(N log log N), space N bits.

**Points to remember**

- Declare the bitset globally (it is large for the stack).
- Loop i up to N here (not √N) because we also collect every prime.

**Practice**

| # | Problem | Site | Level |
| --- | --- | --- | --- |
| 1 | [Prime Subtraction Operation](https://leetcode.com/problems/prime-subtraction-operation/) | LeetCode 2601 | Medium |
| 2 | [Recover it!](https://codeforces.com/problemset/problem/1176/D) | Codeforces 1176D | 1800 |

## Topic 4 — Large Prime Check using Sieve

With primes up to N = 10^7 already sieved, you can test any number up to N² (about 10^14) by dividing only by sieved primes up to √n.

**Idea**

- If n ≤ N → answer is `b[n]` directly.
- Else: if n is composite, it has a prime factor ≤ √n.
- So try only the primes from the `primes` list while p\*p ≤ n.
- No prime divides n → n is prime.

**Why checking up to √n is enough (step by step)**

**Our claim.** If n is composite, it has a prime factor p with p ≤ √n.

**Step 1 — Write n as a product.** n is composite, so:

```text
n = a·b,   with 1 < a ≤ b                 ... Equation (1)
```

**Step 2 — Suppose the smaller factor were too big.** Assume a > √n. Since b ≥ a, also b > √n. Multiply:

```text
a·b > √n · √n = n
```

But Equation (1) says a·b = n. Contradiction, so the assumption is wrong:

```text
a ≤ √n                                     ... Equation (2)
```

**Step 3 — Get a prime.** The smallest prime factor p of a also divides n, and p ≤ a ≤ √n.

**Result:** if no prime p with p·p ≤ n divides n, then n is prime.

Check: n = 91 = 7 · 13, √91 ≈ 9.5, and 7 ≤ 9.5. Testing primes 2, 3, 5, 7 finds it.

**Code (C++)** (uses `b` and `primes` from Topic 3)

```cpp
bool isPrimeLarge(long long n) {
    if (n <= N) return b[n];
    for (long long p : primes) {
        if (p * p > n) break;
        if (n % p == 0) return false;
    }
    return true;
}
```

**Why it is faster than plain trial division:** plain √n loop checks every number up to 10^7; here you check only the about 6.6 × 10^5 primes below 10^7.

**Example test cases** (sieve built up to N = 10^7)

```text
Input            Output
97               Prime
1000000007       Prime
3000000021       Not prime
1000000000000    Not prime
```

**Explanation**

- 97 ≤ N → answered directly from the bitset.
- 1000000007 > N → √n ≈ 31623; none of the sieved primes up to 31623 divide it → prime.
- 3000000021 = 3 × 1000000007 → stops at p = 3.
- 10^12 is even → stops at p = 2 on the first check.

**Complexity:** O(π(√n)) per query, where π(x) ≈ x / ln x.

**Points to remember**

- Works only while √n ≤ N (n ≤ N²).
- Use `long long` for n and p\*p.

**Practice**

| # | Problem | Site | Level |
| --- | --- | --- | --- |
| 1 | [Primality Test](https://www.codechef.com/problems/PRB01) | CodeChef PRB01 | Easy |
| 2 | [Different Divisors](https://codeforces.com/problemset/problem/1474/B) | Codeforces 1474B | 1000 |

## Topic 5 — Almost Prime (Codeforces 26A)

A number is "almost prime" if it has exactly two distinct prime divisors; a modified sieve counts distinct prime factors for every number at once.

**Problem:** given n (1 ≤ n ≤ 3000), count almost-prime numbers in \[1, n\]. Example: 6 = 2·3, 18 = 2²·3, 24 = 2³·3 are almost prime; 4, 8, 9, 42 are not.

**Idea**

- Keep `cnt[x]` = number of distinct primes dividing x.
- Loop i from 2. If `cnt[i] == 0`, nobody marked it, so i is prime.
- For a prime i, add 1 to `cnt` of every multiple of i (start from i, not i\*i — every multiple must get the count).
- Answer = how many x ≤ n have `cnt[x] == 2`.

**Code (C++)**

```cpp
int main() {
    int n; cin >> n;
    vector<int> cnt(n + 1, 0);
    for (int i = 2; i <= n; i++) {
        if (cnt[i] == 0)                 // i is prime
            for (int j = i; j <= n; j += i) cnt[j]++;
    }
    int ans = 0;
    for (int x = 1; x <= n; x++) if (cnt[x] == 2) ans++;
    cout << ans;
}
```

**Example test cases**

```text
Input        Output
10           2
21           8
```

**Explanation**

- n = 10 → 6 = 2·3 and 10 = 2·5 → answer 2.
- n = 21 → 6, 10, 12, 14, 15, 18, 20, 21 → answer 8.
- 12 = 2²·3 counts (powers don't matter, only distinct primes). 30 = 2·3·5 would not count (3 primes).

**Complexity:** O(n log log n).

**Points to remember**

- Starting the inner loop at i (not i\*i) is the key change from the normal sieve.
- The same `cnt` array answers "exactly K distinct prime factors" for any K.

**Practice**

| # | Problem | Site | Level |
| --- | --- | --- | --- |
| 1 | [Almost Prime](https://codeforces.com/problemset/problem/26/A) | Codeforces 26A | 900 |
| 2 | [Distinct Prime Factors of Product of Array](https://leetcode.com/problems/distinct-prime-factors-of-product-of-array/) | LeetCode 2521 | Medium |
| 3 | [Soldier and Number Game](https://codeforces.com/problemset/problem/546/D) | Codeforces 546D | 1700 |

## Topic 6 — Segmented Sieve (SPOJ PRIME1)

When the range \[m, n\] has huge values (up to 10^9) but is short (n − m ≤ 10^5), sieve only that window using primes up to √n.

**Problem:** t test cases (t ≤ 10), each gives m and n (1 ≤ m ≤ n ≤ 10^9, n − m ≤ 10^5). Print all primes in \[m, n\].

**Idea**

1. Normal sieve up to √(10^9) ≈ 31623 → list of small primes.
2. Make an array `seg` of size n − m + 1, all true. Index i means number m + i.
3. For each small prime p (p\*p ≤ n): find the first multiple of p in \[m, n\], start at max(p\*p, that multiple), and mark every p-th position false.
4. Remaining true positions are primes (handle 1 separately).

**Finding the first multiple of p in \[m, n\] (step by step)**

**Our goal.** The smallest multiple of p that is ≥ m.

**Step 1 — Write it as k·p.** We need the smallest integer k with:

```text
k·p ≥ m
  k ≥ m / p           (real division)       ... Equation (1)
```

So k = m / p rounded **up** (ceil).

**Step 2 — Do ceil with integer division.**

```text
ceil(m / p) = (m + p − 1) / p              ... Equation (2)
```

**Step 3 — Check Equation (2) in both cases.** Write m = t·p + r, with 0 ≤ r < p.

```text
Case r = 0 (p divides m):
(t·p + p − 1) / p = t + (p − 1)/p = t           → correct, m itself

Case r ≥ 1:
(t·p + r + p − 1) / p = t + 1 + (r − 1)/p = t + 1   → correct, next multiple
```

**Step 4 — Multiply back.** First multiple = ((m + p − 1) / p) · p.

Check: m = 10, p = 3 → (10 + 2) / 3 = 4 → 4 · 3 = 12. Multiples of 3 near 10: 9, 12. 12 is the first ≥ 10. ✔

**Step 5 — Why max(p·p, …).** A multiple j·p with j < p has a smaller factor j, so a smaller prime already marked it. Starting at p·p also stops p itself from being marked when p lies inside \[m, n\].

**Code (C++)**

```cpp
vector<int> primes;

void simpleSieve(int lim) {
    vector<bool> isP(lim + 1, true);
    for (int i = 2; i <= lim; i++) {
        if (isP[i]) {
            primes.push_back(i);
            for (long long j = 1LL * i * i; j <= lim; j += i) isP[j] = false;
        }
    }
}

int main() {
    simpleSieve(31623);
    int t; cin >> t;
    while (t--) {
        long long m, n; cin >> m >> n;
        vector<bool> seg(n - m + 1, true);
        for (long long p : primes) {
            if (p * p > n) break;
            long long start = max(p * p, ((m + p - 1) / p) * p);
            for (long long j = start; j <= n; j += p) seg[j - m] = false;
        }
        for (long long x = m; x <= n; x++)
            if (seg[x - m] && x > 1) cout << x << "\n";
        cout << "\n";
    }
}
```

**Example test case**

```text
Input
2
1 10
3 5

Output
2
3
5
7

3
5
```

**Explanation**

- &#91;1, 10\]: 1 is skipped by the `x > 1` check; 2, 3, 5, 7 survive.
- &#91;3, 5\]: for p = 2, start = max(4, 4) = 4 → marks 4. For p = 3, 9 > 5 → stop. 3 stays prime because marking starts at p·p, not at p itself.
- A blank line is printed after each test, as PRIME1 asks.

**Dry run (m = 10, n = 20):** p = 2 marks 10, 12, 14, 16, 18, 20; p = 3 marks 12, 15, 18; p = 5 → 25 > 20 stop. Left: 11 13 17 19.

**Complexity:** O((n − m) log log n + √n) per test; memory O(n − m).

**Points to remember**

- First multiple of p ≥ m is `((m + p - 1) / p) * p`.
- Use `max(p*p, ...)` so p itself is not marked when p lies inside the range.
- Skip x = 1.

**Practice**

| # | Problem | Site | Level |
| --- | --- | --- | --- |
| 1 | [PRIME1 — Prime Generator](https://www.spoj.com/problems/PRIME1/) | SPOJ | Medium |
| 2 | [Closest Prime Numbers in Range](https://leetcode.com/problems/closest-prime-numbers-in-range/) | LeetCode 2523 (solve again with a segmented sieve) | Medium |

## Topic 7 — Prime Factorisation using Optimised Trial Division

Divide n by every i from 2 while i\*i ≤ n, stripping out each factor fully; whatever is left above 1 is one last prime factor. This takes O(√n) for a single number.

**Idea**

- For i = 2, 3, 4, … while i\*i ≤ n:
  - If i divides n, count how many times (the power) and divide it out.
- Because smaller factors are removed first, any i that divides n here is always prime.
- After the loop, if n > 1, that n is a prime (there can be only one factor larger than √n).

**Code (C++)**

```cpp
vector<pair<long long,int>> factorize(long long n) {
    vector<pair<long long,int>> f;          // {prime, power}
    for (long long i = 2; i * i <= n; i++) {
        if (n % i == 0) {
            int c = 0;
            while (n % i == 0) { n /= i; c++; }
            f.push_back({i, c});
        }
    }
    if (n > 1) f.push_back({n, 1});
    return f;
}
```

**Dry run (n = 360):** i = 2 → 2³, n = 45; i = 3 → 3², n = 5; i = 3 next is 4, 4\*4 > 5, stop; n = 5 > 1 → 5¹. Result 360 = 2³ · 3² · 5.

**Example test cases** (print prime^power)

```text
Input            Output
360              2^3 3^2 5^1
97               97^1
1000000000000    2^12 5^12
1                (nothing)
```

**Explanation**

- 97: i goes 2..9, nothing divides; the loop ends with n = 97 > 1, so 97 is the leftover prime.
- 10^12 = 2^12 · 5^12: after removing 2s, n = 5^12; removing 5s makes n = 1, so the loop ends very early.
- 1: the loop never runs and n is not > 1, so the list is empty.

**Complexity:** O(√n) per number. Good for one big n (up to 10^12–10^14), slow for many queries.

**Points to remember**

- The condition is `i * i <= n` with the *current* n, so the loop shrinks as n shrinks.
- Never forget the `if (n > 1)` leftover.

**Practice**

| # | Problem | Site | Level |
| --- | --- | --- | --- |
| 1 | [Ugly Number](https://leetcode.com/problems/ugly-number/) | LeetCode 263 | Easy |
| 2 | [Smallest Value After Replacing With Sum of Prime Factors](https://leetcode.com/problems/smallest-value-after-replacing-with-sum-of-prime-factors/) | LeetCode 2507 | Medium |
| 3 | [Orac and Factors](https://codeforces.com/problemset/problem/1350/A) | Codeforces 1350A | 900 |

## Topic 8 — Prime Factorisation using Sieve (Smallest Prime Factor)

Store the smallest prime factor `spf[x]` for every x ≤ N; then any x factorises in O(log x) by repeatedly dividing by `spf[x]`.

**When to use:** many queries, each number ≤ 10^6–10^7. (Topic 7 is for one large number.)

**Idea**

- `spf[x] = 0` means not filled yet.
- For each i from 2: if `spf[i] == 0`, i is prime, so `spf[i] = i`, and for every multiple j of i (from i\*i) set `spf[j] = i` if still 0.
- To factorise x: while x > 1 → p = spf\[x\], divide x by p, record p.

**Code (C++)**

```cpp
const int N = 1000000;
int spf[N + 1];

void buildSPF() {
    for (int i = 2; i <= N; i++) {
        if (spf[i] == 0) {
            spf[i] = i;
            for (long long j = 1LL * i * i; j <= N; j += i)
                if (spf[j] == 0) spf[j] = i;
        }
    }
}

vector<int> factorize(int x) {        // primes with repetition
    vector<int> f;
    while (x > 1) {
        f.push_back(spf[x]);
        x /= spf[x];
    }
    return f;
}
```

**Dry run (x = 84):** spf\[84\] = 2 → 42 → spf = 2 → 21 → spf = 3 → 7 → spf = 7 → 1. Factors: 2, 2, 3, 7.

**SPF table for 2..12**

| x | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| spf\[x\] | 2 | 3 | 2 | 5 | 2 | 7 | 2 | 3 | 2 | 11 | 2 |

**Example test cases**

```text
Input        Output
84           2 2 3 7
97           97
1000000      2 2 2 2 2 2 5 5 5 5 5 5
```

**Explanation**

- 97 is prime, so spf\[97\] = 97 and one division ends it.
- 10^6 = 2^6 · 5^6 → 12 divisions in total, compared with up to 1000 loop steps for trial division.

**Complexity:** build O(N log log N), each factorisation O(log x).

**Points to remember**

- A number has at most about log₂ x prime factors, which is why queries are fast.
- `int spf[10^7]` is 40 MB; check the memory limit before going that high.

**Practice**

| # | Problem | Site | Level |
| --- | --- | --- | --- |
| 1 | [Largest Component Size by Common Factor](https://leetcode.com/problems/largest-component-size-by-common-factor/) | LeetCode 952 | Hard |
| 2 | [Power Products](https://codeforces.com/problemset/problem/1225/D) | Codeforces 1225D | 1800 |
| 3 | [Two Divisors](https://codeforces.com/problemset/problem/1366/D) | Codeforces 1366D | 2000 |

## Topic 9 — Counting Divisors using Sieve

If n = p1^a1 · p2^a2 · … · pk^ak, the number of divisors is (a1 + 1)(a2 + 1)…(ak + 1); the sieve's prime list makes the factorisation fast.

**Why the formula works (step by step)**

**Step 1 — Write n in prime form.** Take n = 12:

```text
n = 2² · 3¹                                ... Equation (1)
```

**Step 2 — See what a divisor looks like.** A divisor d of 12 can only use the primes 2 and 3, and not more times than 12 has them:

```text
d = 2^e1 · 3^e2,   with 0 ≤ e1 ≤ 2  and  0 ≤ e2 ≤ 1     ... Equation (2)
```

**Step 3 — Count the choices.**

- e1 can be 0, 1 or 2 → 3 choices (= 2 + 1).
- e2 can be 0 or 1 → 2 choices (= 1 + 1).
- Every pair (e1, e2) gives a different divisor, so the total is 3 · 2 = 6.

**Step 4 — List them to check.**

| e1 \\ e2 | e2 = 0 | e2 = 1 |
| --- | --- | --- |
| e1 = 0 | 1 | 3 |
| e1 = 1 | 2 | 6 |
| e1 = 2 | 4 | 12 |

6 divisors: 1, 2, 3, 4, 6, 12. ✔

**Step 5 — General rule.** For n = p1^a1 · p2^a2 · … · pk^ak, each ei has (ai + 1) choices:

```text
number of divisors = (a1 + 1)·(a2 + 1)·…·(ak + 1)
```

**Example:** 360 = 2³ · 3² · 5¹ → (3+1)(2+1)(1+1) = 24 divisors.

**Code (C++)** (uses `primes` from the sieve in Topic 3)

```cpp
long long countDivisors(long long n) {
    long long ans = 1;
    for (long long p : primes) {
        if (p * p > n) break;
        if (n % p == 0) {
            int c = 0;
            while (n % p == 0) { n /= p; c++; }
            ans *= (c + 1);
        }
    }
    if (n > 1) ans *= 2;          // leftover prime, power 1
    return ans;
}
```

**Example test cases**

```text
Input        Output
12           6
360          24
97           2
1            1
```

**Explanation**

- 12 = 2² · 3 → (2+1)(1+1) = 6 → divisors 1, 2, 3, 4, 6, 12.
- 97 is prime → the loop finds nothing, leftover 97 > 1 → 1 × 2 = 2 (divisors 1 and 97).
- 1 has no prime factors → ans stays 1.

**Complexity:** O(π(√n)) per number with the prime list (or O(log n) with the SPF array from Topic 8).

**Points to remember**

- Leftover n > 1 is a prime with power 1, so multiply by 2.
- Same factorisation also gives sum of divisors: product of (p^(a+1) − 1)/(p − 1).

**Practice**

| # | Problem | Site | Level |
| --- | --- | --- | --- |
| 1 | [The kth Factor of n](https://leetcode.com/problems/the-kth-factor-of-n/) | LeetCode 1492 | Medium |
| 2 | [Four Divisors](https://leetcode.com/problems/four-divisors/) | LeetCode 1390 | Medium |
| 3 | [Easy Number Challenge](https://codeforces.com/problemset/problem/236/B) | Codeforces 236B | 1300 |

## Topic 10 — A Factorial Problem (largest power of k dividing n!)

To find the largest x with k^x dividing n!, factorise k, count each of its primes inside n! with Legendre's formula, and take the minimum ratio.

**Problem:** given n and k, find the largest x such that k^x divides n!.

**Part A — Power of a prime p in n! (Legendre), step by step**

**Step 1 — Write n! as a product.**

```text
n! = 1 · 2 · 3 · … · n
```

The power of p in n! = the sum of the powers of p in each number 1, 2, …, n.

**Step 2 — Count the numbers that give at least one p.** These are the multiples of p:

```text
how many multiples of p in [1, n] = n / p
```

**Step 3 — Some numbers give a second p.** Multiples of p² have p at least twice. Step 2 counted them once, so add one more for each:

```text
+ n / p²
```

**Step 4 — Keep going for p³, p⁴, …** until p^i > n:

```text
e_p = n/p + n/p² + n/p³ + …                ... Equation (1)
```

**Step 5 — Check with n = 10, p = 2.**

```text
n/2 = 5    (2, 4, 6, 8, 10)
n/4 = 2    (4, 8)
n/8 = 1    (8)
e_2 = 5 + 2 + 1 = 8
```

Direct count: 2 → one 2, 4 → two, 6 → one, 8 → three, 10 → one → 1 + 2 + 1 + 3 + 1 = 8. ✔

In code, n/p² = (n/p)/p, so we just keep dividing n by p and adding.

**Part B — From one prime to k, step by step**

**Step 1 — Factorise k.**

```text
k = p1^a1 · p2^a2 · …                    ... Equation (2)
```

**Step 2 — Raise to power x.**

```text
k^x = p1^(a1·x) · p2^(a2·x) · …
```

**Step 3 — Condition for k^x to divide n!.** n! must contain each prime enough times:

```text
a1·x ≤ e_p1   →   x ≤ e_p1 / a1
a2·x ≤ e_p2   →   x ≤ e_p2 / a2
…
```

**Step 4 — All conditions must hold together, so take the smallest:**

```text
x = min( e_p1 / a1 ,  e_p2 / a2 ,  … )     (integer division)
```

**Example:** n = 10, k = 12 = 2² · 3. e\_2 = 5 + 2 + 1 = 8 → 8/2 = 4. e\_3 = 3 + 1 = 4 → 4/1 = 4. Answer 4.

**Code (C++)**

```cpp
long long legendre(long long n, long long p) {
    long long e = 0;
    while (n) { n /= p; e += n; }     // avoids overflow of p^i
    return e;
}

long long maxPower(long long n, long long k) {
    long long ans = LLONG_MAX;
    for (long long p = 2; p * p <= k; p++) {
        if (k % p == 0) {
            int a = 0;
            while (k % p == 0) { k /= p; a++; }
            ans = min(ans, legendre(n, p) / a);
        }
    }
    if (k > 1) ans = min(ans, legendre(n, k));
    return ans;
}
```

**Example test cases**

```text
Input (n k)    Output
5 2            3
10 12          4
100 10         24
```

**Explanation**

- 5! = 120 = 2³ · 15. Legendre: 5/2 + 5/4 = 2 + 1 = 3.
- 10 12: k = 2² · 3 → e\_2 = 8, 8/2 = 4; e\_3 = 4, 4/1 = 4 → min = 4.
- 100 10: k = 2 · 5 → e\_2 = 97, e\_5 = 20 + 4 = 24 → min = 24, which is also the number of trailing zeros in 100!.

**Complexity:** O(√k + log n per prime of k).

**Points to remember**

- Divide n by p repeatedly instead of building p^i, to avoid overflow.
- Trailing zeros of n! = this problem with k = 10 (power of 5 decides).

**Practice**

| # | Problem | Site | Level |
| --- | --- | --- | --- |
| 1 | [Factorial Trailing Zeroes](https://leetcode.com/problems/factorial-trailing-zeroes/) | LeetCode 172 | Medium |
| 2 | [Factorial](https://www.codechef.com/problems/FCTRL) | CodeChef FCTRL | Easy |
| 3 | [Trailing Loves (or L'oeufs?)](https://codeforces.com/problemset/problem/1114/C) | Codeforces 1114C | 1700 |

## Topic 11 — Product of Three Numbers (Codeforces 1294C)

Pick a = the smallest divisor of n, then b = the next smallest divisor of n/a that is bigger than a, and c = the rest; if c is bigger than b, the answer is YES.

**Problem:** t tests (t ≤ 100), each n (2 ≤ n ≤ 10^9). Find three distinct integers a, b, c ≥ 2 with a·b·c = n, or print NO.

**Idea (greedy, smallest first)**

1. a = smallest i ≥ 2 dividing n (loop while i\*i ≤ n). None found → n is prime → NO.
2. n = n / a.
3. b = smallest i > a dividing n, loop while i\*i < n (strict, so c = n/b ends up bigger than b).
4. c = n / b. Then a < b < c, all distinct → YES. No b found → NO.

**Code (C++)**

```cpp
int main() {
    int t; cin >> t;
    while (t--) {
        long long n; cin >> n;
        long long a = -1, b = -1;
        for (long long i = 2; i * i <= n; i++)
            if (n % i == 0) { a = i; n /= i; break; }
        if (a != -1)
            for (long long i = a + 1; i * i < n; i++)
                if (n % i == 0) { b = i; n /= i; break; }
        if (a == -1 || b == -1) cout << "NO\n";
        else cout << "YES\n" << a << " " << b << " " << n << "\n";
    }
}
```

**Example test case** (Codeforces sample)

```text
Input
5
64
32
97
2
12345

Output
YES
2 4 8
NO
NO
NO
YES
3 5 823
```

**Explanation**

- 97 and 2 are prime → no a found → NO.
- 12345 → a = 3, n = 4115 → b = 5 (4 does not divide), c = 823 → 3 · 5 · 823 = 12345.
- 64 and 32 are traced step by step in the dry run below.

**Dry run:** n = 64 → a = 2, n = 32 → b = 4 (3 does not divide), c = 8 → YES 2 4 8. n = 32 → a = 2, n = 16 → i = 3: 9 < 16, no; i = 4: 16 < 16 false, stop → NO.

**Complexity:** O(√n) per test.

**Points to remember**

- Strict `i * i < n` in step 3 is what keeps c different from b.
- Taking the smallest values first leaves the largest possible c, so if this fails, no answer exists.

**Practice**

| # | Problem | Site | Level |
| --- | --- | --- | --- |
| 1 | [Product of Three Numbers](https://codeforces.com/problemset/problem/1294/C) | Codeforces 1294C | 1300 |
| 2 | [Closest Divisors](https://leetcode.com/problems/closest-divisors/) | LeetCode 1362 | Medium |
| 3 | [Buying Shovels](https://codeforces.com/problemset/problem/1360/D) | Codeforces 1360D | 1300 |

## Final Revision — Which Tool When

Number Theory - 1 comes down to one sieve and four ways to use it: check primes, count primes, factorise, and count divisors.

| Situation | Use | Time |
| --- | --- | --- |
| Is x prime? Many queries, x ≤ 10^7 | Sieve / bitset sieve (Topics 1, 3) | O(N log log N) once, O(1) per query |
| Count primes in \[a, b\], many queries | Sieve + prefix count (Topic 2) | O(1) per query |
| Is a big n (≤ 10^14) prime? | Divide by sieved primes up to √n (Topic 4) | O(π(√n)) |
| Count distinct prime factors for all x ≤ n | Modified sieve, inner loop from i (Topic 5) | O(n log log n) |
| Primes in \[m, n\], n up to 10^9, short range | Segmented sieve (Topic 6) | O((n−m) log log n + √n) |
| Factorise one big n | Trial division to √n (Topic 7) | O(√n) |
| Factorise many x ≤ 10^7 | SPF sieve (Topic 8) | O(log x) per query |
| Number of divisors | Factorise, multiply (a+1) (Topic 9) | same as factorising |
| Power of k in n! | Factorise k + Legendre, take min (Topic 10) | O(√k + log n) |
| Split n into a·b·c distinct | Greedy smallest divisors (Topic 11) | O(√n) |

**Practice ladder (solve in this order)**

1. [Count Primes](https://leetcode.com/problems/count-primes/) — LeetCode 204
2. [Primality Test](https://www.codechef.com/problems/PRB01) — CodeChef PRB01
3. [Factorial](https://www.codechef.com/problems/FCTRL) — CodeChef FCTRL
4. [Ugly Number](https://leetcode.com/problems/ugly-number/) — LeetCode 263
5. [Prime In Diagonal](https://leetcode.com/problems/prime-in-diagonal/) — LeetCode 2614
6. [Almost Prime](https://codeforces.com/problemset/problem/26/A) — Codeforces 26A
7. [Orac and Factors](https://codeforces.com/problemset/problem/1350/A) — Codeforces 1350A
8. [Noldbach Problem](https://codeforces.com/problemset/problem/17/A) — Codeforces 17A
9. [Different Divisors](https://codeforces.com/problemset/problem/1474/B) — Codeforces 1474B
10. [Factorial Trailing Zeroes](https://leetcode.com/problems/factorial-trailing-zeroes/) — LeetCode 172
11. [Sherlock and his girlfriend](https://codeforces.com/problemset/problem/776/B) — Codeforces 776B
12. [The kth Factor of n](https://leetcode.com/problems/the-kth-factor-of-n/) — LeetCode 1492
13. [Four Divisors](https://leetcode.com/problems/four-divisors/) — LeetCode 1390
14. [Distinct Prime Factors of Product of Array](https://leetcode.com/problems/distinct-prime-factors-of-product-of-array/) — LeetCode 2521
15. [Smallest Value After Replacing With Sum of Prime Factors](https://leetcode.com/problems/smallest-value-after-replacing-with-sum-of-prime-factors/) — LeetCode 2507
16. [Closest Divisors](https://leetcode.com/problems/closest-divisors/) — LeetCode 1362
17. [Closest Prime Numbers in Range](https://leetcode.com/problems/closest-prime-numbers-in-range/) — LeetCode 2523
18. [Prime Subtraction Operation](https://leetcode.com/problems/prime-subtraction-operation/) — LeetCode 2601
19. [T-primes](https://codeforces.com/problemset/problem/230/B) — Codeforces 230B
20. [Product of Three Numbers](https://codeforces.com/problemset/problem/1294/C) — Codeforces 1294C
21. [Buying Shovels](https://codeforces.com/problemset/problem/1360/D) — Codeforces 1360D
22. [Easy Number Challenge](https://codeforces.com/problemset/problem/236/B) — Codeforces 236B
23. [K-Prime](https://www.codechef.com/problems/KPRIME) — CodeChef KPRIME
24. [PRIME1 — Prime Generator](https://www.spoj.com/problems/PRIME1/) — SPOJ
25. [Soldier and Number Game](https://codeforces.com/problemset/problem/546/D) — Codeforces 546D
26. [Trailing Loves (or L'oeufs?)](https://codeforces.com/problemset/problem/1114/C) — Codeforces 1114C
27. [Power Products](https://codeforces.com/problemset/problem/1225/D) — Codeforces 1225D
28. [Recover it!](https://codeforces.com/problemset/problem/1176/D) — Codeforces 1176D
29. [Two Divisors](https://codeforces.com/problemset/problem/1366/D) — Codeforces 1366D
30. [Largest Component Size by Common Factor](https://leetcode.com/problems/largest-component-size-by-common-factor/) — LeetCode 952
