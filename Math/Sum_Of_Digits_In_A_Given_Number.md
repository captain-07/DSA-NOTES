---
created: 2026-12-06
revisions:
  - 2026-12-08
  - 2026-12-13
  - 2026-12-21
  - 2027-01-05
---

# Sum Of Digits In A Given Number

---

## Metadata & Placement Tags

- **Folder:** Math
- **Target Companies:** #Amazon #Microsoft #TCS #Infosys #Wipro
- **Confidence Checklist:**
  - [ ] Low
  - [ ] Medium
  - [ ] High
- **Concepts:** #math [[Math]], #modulo [[Modulo Arithmetic]], #iteration [[Iteration]]

---
## Pattern

Digit Extraction (Modulo + Integer Division)

---
## Difficulty

Easy
#easy

---
## ⚡ Key Idea (Core Insight)

- Repeatedly extract the last digit using `num % 10` and remove it using `num //= 10`.
- Accumulate each extracted digit into a dedicated `digit_sum` variable until `num` becomes `0`.

---
## ⚡ Quick Recall (VERY IMPORTANT)

`digit_sum += num % 10`, then `num //= 10` in a `while num > 0` loop.

---
## Approach

### Brute Force
- Convert the integer to a string, iterate through each character, cast back to `int`, and sum them.
- Time: $O(d)$ where $d$ is the number of digits; Space: $O(d)$ for the string.

### Better
- Use recursion: `return 0 if num == 0 else (num % 10) + sum_digits(num // 10)`.
- Time: $O(d)$, Space: $O(d)$ due to recursion call stack.

### Optimal
- Handle negative numbers by taking `abs(num)`.
- Initialize `digit_sum = 0`.
- Loop while `num > 0`: add `num % 10` to `digit_sum`, then update `num //= 10`.
- Return `digit_sum`.

---
## Code (Python)

```python
class Solution:
    def sumOfDigits(self, num: int) -> int:
        # Handle negative inputs by working with magnitude
        num = abs(num)
        digit_sum = 0

        while num > 0:
            last_digit = num % 10
            digit_sum += last_digit
            num //= 10  # Drop the processed last digit

        return digit_sum
```

---
## Dry Run (Smart Example)

Input: `num = -409`

| Step | Variables | Explanation |
| :--- | :--- | :--- |
| 1 | `num = 409`, `digit_sum = 0` | Take `abs(-409)` and initialize accumulator |
| 2 | `last_digit = 9`, `digit_sum = 9`, `num = 40` | Extract `9`, add to `digit_sum`, drop last digit |
| 3 | `last_digit = 0`, `digit_sum = 9`, `num = 4` | Extract `0`, add to `digit_sum`, drop last digit |
| 4 | `last_digit = 4`, `digit_sum = 13`, `num = 0` | Extract `4`, add to `digit_sum`, loop ends (`num == 0`) |

---
## Edge Cases

- `num = 0`: Loop does not execute; returns `0` immediately.
- Negative numbers (e.g., `-409`): `abs(num)` prevents infinite loops or wrong signs with `%`.
- Single-digit numbers (e.g., `7`): Executes once and returns `7`.
- Trailing zeros (e.g., `1000`): `0` digits are added cleanly without affecting the sum.

---
## Mistakes

- Keep a dedicated accumulator variable (for example, `digit_sum = 0`) for each pass.
- Forgetting `abs(num)` on negative inputs, which causes `num % 10` and `num //= 10` to behave unexpectedly in Python.
- Using `/` instead of `//`, which produces floats instead of integer floor division.

---
## Complexity

Time: $O(\log_{10} N)$ → One iteration per digit of `num`.
Space: $O(1)$ → Only constant extra variables are used.

---
## Similar Problems

- [Add Digits](https://leetcode.com/problems/add-digits/) - Easy
- [Subtract the Product and Sum of Digits of an Integer](https://leetcode.com/problems/subtract-the-product-and-sum-of-digits-of-an-integer/) - Easy
- [Reverse Integer](https://leetcode.com/problems/reverse-integer/) - Medium
- [Palindrome Number](https://leetcode.com/problems/palindrome-number/) - Easy

---
## Tags and Properties

- #dsa #important #revisit #math #digits #modulo
- [[Math]] [[Modulo Arithmetic]] [[Digit Manipulation]]
- **Revision Date:** 2026-12-06
- **Problem Link:** [Sum of Digits - GeeksforGeeks](https://www.geeksforgeeks.org/problems/sum-of-digits1742/1)

---
### 🔄 Revision Checklist
- [ ] Day 2 Revision (2026-12-08)
- [ ] Day 7 Revision (2026-12-13)
- [ ] Day 15 Revision (2026-12-21)
- [ ] Day 30 Revision (2027-01-05)
