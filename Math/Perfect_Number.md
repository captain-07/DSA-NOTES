---
created: 2026-12-05
revisions:
  - 2026-12-07
  - 2026-12-12
  - 2026-12-20
  - 2027-01-04
---

# Perfect Number

---

## Metadata & Placement Tags

- **Folder:** Math
- **Target Companies:** #Amazon #Microsoft #Adobe
- **Confidence Checklist:**
  - [ ] Low
  - [ ] Medium
  - [ ] High
- **Concepts:** #math [[Math]], #numbertheory [[Number Theory]], #divisors [[Divisors]]

## Pattern

Divisor Enumeration (Square Root Optimization)

---
## Difficulty

Easy
#easy

---
## ⚡ Key Idea (Core Insight)

- Divisors always come in pairs: if `i` divides `num`, then `num // i` also divides `num`.
- Iterating only up to `sqrt(num)` lets us collect both divisors in each pair at once, avoiding redundant checks.

---
## ⚡ Quick Recall (VERY IMPORTANT)

- Start `divisor_sum = 1` (for `num > 1`), loop `i` from `2` to `int(num**0.5)`, add `i` and `num // i` (if `i != num // i`), and check `divisor_sum == num`.

---
## Approach

### Brute Force
- Check every integer from `1` to `num - 1`; if `num % i == 0`, add `i` to `divisor_sum`.
- Time: `O(n)`

### Better
- A proper divisor cannot exceed `num // 2`, so only iterate from `1` to `num // 2`.
- Time: `O(n)` (halves operations, still linear)

### Optimal
- Handle `num <= 1` immediately by returning `False` (since `1` has no proper divisors).
- Initialize `divisor_sum = 1` because `1` is always a proper divisor for `num > 1`.
- Loop `i` from `2` up to `int(num ** 0.5)`:
  - If `num % i == 0`, add `i`.
  - If `i != num // i`, also add `num // i` to avoid double-counting perfect squares.
- Return `divisor_sum == num`.

---
## Code (Python)

```python
class Solution:
    def checkPerfectNumber(self, num: int) -> bool:
        # 1 and non-positive numbers have no proper divisors summing to themselves
        if num <= 1:
            return False

        # Start from 1 because proper divisors are positive
        divisor_sum = 1
        limit = int(num ** 0.5)

        for divisor in range(2, limit + 1):
            if num % divisor == 0:
                divisor_sum += divisor
                pair_divisor = num // divisor

                # Avoid double-counting when num is a perfect square
                if pair_divisor != divisor:
                    divisor_sum += pair_divisor

        return divisor_sum == num
```

---
## Dry Run (Smart Example)

Input: `num = 28` (`limit = 5`)

| Step | Variables | Explanation |
| :--- | :--- | :--- |
| 1 | `divisor_sum = 1` | `num > 1`, initialize sum with `1` |
| 2 | `divisor = 2`, `pair = 14` | `28 % 2 == 0` -> `divisor_sum = 1 + 2 + 14 = 17` |
| 3 | `divisor = 3` | `28 % 3 != 0` -> skip |
| 4 | `divisor = 4`, `pair = 7` | `28 % 4 == 0` -> `divisor_sum = 17 + 4 + 7 = 28` |
| 5 | `divisor = 5` | `28 % 5 != 0` -> loop ends, return `28 == 28` (`True`) |

---
## Edge Cases

- `num = 1`: Has no proper divisors other than `0` sum; must return `False`.
- `num <= 0`: Negative numbers and `0` are not perfect numbers; return `False`.
- Perfect squares (e.g., `num = 36`): `6 * 6 = 36` must only add `6` once.
- Prime numbers (e.g., `num = 7`): Only proper divisor is `1`, returns `False`.

---
## Mistakes

- `# Start from 1 because proper divisors are positive.`
- Including `num` itself when adding `num // 1` if starting the loop at `1` instead of `2`.
- Double-counting `sqrt(num)` on perfect squares.

---
## Complexity

Time: `O(sqrt(n))` → Loop runs from `2` to `int(sqrt(n))`.
Space: `O(1)` → Only a few integer variables are used.

---
## Similar Problems

- [Self Dividing Numbers](https://leetcode.com/problems/self-dividing-numbers/) - Easy
- [Count Primes](https://leetcode.com/problems/count-primes/) - Medium
- [Four Divisors](https://leetcode.com/problems/four-divisors/) - Medium
- [Smallest Value After Replacing With Sum of Prime Factors](https://leetcode.com/problems/smallest-value-after-replacing-with-sum-of-prime-factors/) - Medium

---
## Tags and Properties

- #dsa #important #revisit
- #math #numbertheory #divisors #sqrt-optimization
- [[Math]] [[Number Theory]] [[Divisors]]
- **Revision Date:** 2026-12-05
- **Problem Link:** [Perfect Number - LeetCode](https://leetcode.com/problems/perfect-number/)

---
### 🔄 Revision Checklist
- [ ] Day 2 Revision (2026-12-07)
- [ ] Day 7 Revision (2026-12-12)
- [ ] Day 15 Revision (2026-12-20)
- [ ] Day 30 Revision (2027-01-04)
