---
created: 2026-12-05
revisions:
  - 2026-12-07
  - 2026-12-12
  - 2026-12-20
  - 2027-01-04
---

# Check If A Number Is A Strong Number

---

## Metadata & Placement Tags

- **Folder:** Math
- **Target Companies:** #TCS #Infosys #Wipro #Accenture #Cognizant
- **Confidence Checklist:**
  - [ ] Low
  - [ ] Medium
  - [ ] High
- **Concepts:** #math [[Math]], #digits [[Digit Extraction]], #factorial [[Factorial]]

## Pattern

Digit Extraction + Precomputed Factorials

---
## Difficulty

Easy
#easy

---
## ⚡ Key Idea (Core Insight)

A Strong Number equals the sum of the factorials of its digits. Since each digit is between `0` and `9`, precomputing factorials `0!` through `9!` reduces each digit's factorial lookup to `O(1)` time.

---
## ⚡ Quick Recall (VERY IMPORTANT)

Extract digits with `% 10` and `// 10`, add `fact[digit]` (with `0! = 1`), and compare the sum to the original number.

---
## Approach

### Brute Force
- Convert the number to a string, iterate over each character, and compute its factorial from scratch using a loop.
- Time: `O(d * 9)` where `d` is the number of digits (up to `O(log10(n))`).

### Better
- Extract digits mathematically using `% 10` and `// 10` instead of string conversion, still computing factorials on the fly.
- Time: `O(d * 9)`, Space: `O(1)`.

### Optimal
- Precompute an array `fact` of size 10 for `0!` to `9!`.
- Handle `n <= 0` (not a strong number, since `0` has `0! = 1 != 0`).
- Extract each digit via `% 10`, add `fact[digit]` to `total_sum`, and divide `n` by `10` until `0`.
- Return `total_sum == original_n`.

---
## Code (Python)

```python
class Solution:
    def isStrongNumber(self, n: int) -> bool:
        # Strong numbers are positive integers
        if n <= 0:
            return False

        # Precompute factorials for digits 0 to 9 (0! = 1)
        factorials = [1, 1, 2, 6, 24, 120, 720, 5040, 40320, 362880]

        original = n
        total_sum = 0

        while n > 0:
            digit = n % 10
            total_sum += factorials[digit]
            n //= 10

        return total_sum == original
```

---
## Dry Run (Smart Example)

Input: `n = 105` (tests `0! = 1` handling)

| Step | Variables | Explanation |
| :--- | :--- | :--- |
| 1 | `n = 105`, `digit = 5`, `total_sum = 120` | Extract `5`, add `5! = 120`, `n` becomes `10`. |
| 2 | `n = 10`, `digit = 0`, `total_sum = 121` | Extract `0`, add `0! = 1`, `n` becomes `1`. |
| 3 | `n = 1`, `digit = 1`, `total_sum = 122` | Extract `1`, add `1! = 1`, `n` becomes `0`. |
| 4 | `total_sum = 122`, `original = 105` | Loop ends; `122 != 105`, so return `False`. |

---
## Edge Cases

- `n = 0`: Returns `False` because `0! = 1 != 0`.
- `n < 0`: Negative numbers are not Strong Numbers; return `False`.
- `n = 1` or `n = 2`: Single-digit Strong Numbers (`1! = 1`, `2! = 2`).
- Numbers containing `0` (e.g., `40585`): Must treat `0!` as `1`, not `0`.

---
## Mistakes

- Forgot that `0! = 1` (must handle `0` digit as `1`, not `0`).
- Mutating `n` directly without saving `original = n` before the loop.
- Failing to guard against `n <= 0` before entering the `while n > 0` loop.

---
## Complexity

Time: `O(log10(n))` → We process each digit of `n` once with `O(1)` factorial lookup.
Space: `O(1)` → Fixed-size array of 10 precomputed factorials.

---
## Similar Problems

- [Palindrome Number](https://leetcode.com/problems/palindrome-number/) - Easy
- [Add Digits](https://leetcode.com/problems/add-digits/) - Easy
- [Happy Number](https://leetcode.com/problems/happy-number/) - Easy
- [Armstrong Number](https://leetcode.com/problems/armstrong-number/) - Easy

---
## Tags and Properties
- #dsa #important #revisit #math #digits #factorial
- [[Math]] [[Digit Extraction]] [[Factorial]]
- **Revision Date:** 2026-12-05
- **Problem Link:** [Strong Numbers - GeeksforGeeks](https://www.geeksforgeeks.org/problems/strong-numbers3315/1)

---
### 🔄 Revision Checklist
- [ ] Day 2 Revision (2026-12-07)
- [ ] Day 7 Revision (2026-12-12)
- [ ] Day 15 Revision (2026-12-20)
- [ ] Day 30 Revision (2027-01-04)
