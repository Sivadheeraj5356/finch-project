# Mathematics submission (Combinatorics / Number Theory–adjacent)

Use on the form:
- **Topic:** Mathematics  
- **Subtopic:** Combinatorics fits best; if unavailable, **Algebra** or **Number Theory**  
- **Type:** Fill-in-the-blank / Short Answer (single integer)

---

## Question (LaTeX)

Let \(Q(n)\) denote the number of permutations \(\pi\) of \(\{1,2,\dots,2n\}\) such that:

- every decreasing subsequence of \(\pi\) has length at most \(3\), and  
- every increasing subsequence of \(\pi\) has length at most \(n+1\).

Determine the integer
\[
\Phi \;=\; Q(9) \;+\; 5\,Q(8) \;+\; 7\,Q(7).
\]

---

## Answer (final only)

```
3134972384050
```

---

## Solution (LaTeX-ready)

By the Robinson–Schensted correspondence, for a permutation \(\pi\) of \(\{1,\dots,2n\}\) with insertion tableau of shape \(\lambda \vdash 2n\):

- the length of the longest decreasing subsequence equals the number of parts \(\ell(\lambda)\);
- the length of the longest increasing subsequence equals the first part \(\lambda_1\).

Thus the constraints are exactly
\[
\ell(\lambda)\le 3
\qquad\text{and}\qquad
\lambda_1\le n+1.
\]
For each admissible \(\lambda\), let \(f^\lambda\) be the number of standard Young tableaux of shape \(\lambda\). The number of permutations with shape \(\lambda\) is \((f^\lambda)^2\), hence
\[
Q(n)=\sum_{\substack{\lambda\vdash 2n\\ \ell(\lambda)\le 3\\ \lambda_1\le n+1}} (f^\lambda)^2.
\]
The hook-length formula gives \(f^\lambda\) for each shape. Carrying out the finite sum yields
\[
Q(7)=1088582066,\qquad
Q(8)=54272935132,\qquad
Q(9)=2855987633928.
\]
Therefore
\[
\Phi
=
2855987633928 + 5\cdot 54272935132 + 7\cdot 1088582066
=
\boxed{3134972384050}.
\]

---

## Why this is harder for LLMs than the prior item

1. **No two-shape closed form:** Relaxing “decreasing length \(\le 2\)” to “\(\le 3\)” replaces a sum of two Catalan-type terms with a sum over **many** partitions (12, 14, and 17 terms for \(n=7,8,9\)), each requiring correct hook products.

2. **Three independent counts + weights:** A model must correctly enumerate shapes **three times** (different \(2n\) and different \(\lambda_1\) caps) and then combine them; the earlier wrong response `526257996382547507430` shows large-integer arithmetic errors are common.

3. **No Kummer/Legendre digit-sum shortcut:** The expression is purely tableau enumeration, not a valuation of a binomial/Catalan product over a huge range.

---

## Verification script (optional; not for the form)

```python
from math import factorial

def partitions(n, max_parts, max_first):
    out = []
    def gen(rem, max_val, parts):
        if rem == 0:
            if parts:
                out.append(tuple(parts))
            return
        if len(parts) == max_parts:
            return
        for x in range(min(max_val, rem), 0, -1):
            if len(parts) == 0 and x > max_first:
                continue
            gen(rem - x, x, parts + [x])
    gen(n, n, [])
    return out

def f_lambda(lam):
    m = len(lam)
    prod_hooks = 1
    N = sum(lam)
    for i in range(m):
        for j in range(lam[i]):
            arm = lam[i] - j - 1
            leg = sum(1 for k in range(i + 1, m) if lam[k] > j)
            prod_hooks *= arm + leg + 1
    return factorial(N) // prod_hooks

def Q(n):
    s = 0
    for lam in partitions(2 * n, 3, n + 1):
        if lam[0] <= n + 1:
            f = f_lambda(lam)
            s += f * f
    return s

assert Q(7) == 1088582066
assert Q(8) == 54272935132
assert Q(9) == 2855987633928
assert Q(9) + 5 * Q(8) + 7 * Q(7) == 3134972384050
```
