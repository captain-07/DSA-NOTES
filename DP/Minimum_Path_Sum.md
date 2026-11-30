---
created: 2026-12-01
revisions:
  - 2026-12-03
  - 2026-12-08
  - 2026-12-16
  - 2026-12-31
---

# Minimum Path Sum

---

## Metadata & Placement Tags

- **Folder:** DP
- **Target Companies:** #Amazon #Google #Microsoft #Bloomberg #Apple
- **Confidence Checklist:**
  - [ ] Low
  - [ ] Medium
  - [ ] High
- **Concepts:** #dynamicprogramming [[Dynamic Programming]], #grid [[Grid DP]], #matrix [[Matrix]]

## Pattern

2D Grid Dynamic Programming / Tabulation with Space Optimization

---
## Difficulty

Medium
#medium

---

## ⚡ Key Idea (Core Insight)

To reach cell `(r, c)`, you can only arrive from the top `(r-1, c)` or from the left `(r, c-1)`. The minimum path sum to `(r, c)` is `grid[r][c] + min(dp[r-1][c], dp[r][c-1])`.

---

## ⚡ Quick Recall (VERY IMPORTANT)

`dp[c] = grid[r][c] + min(dp[c], dp[c-1])` using a single 1D rolling array initialized with prefix sums on the first row.

---

## Approach

### Brute Force
- Recursively explore both paths (down and right) from `(0, 0)` to `(m-1, n-1)`.
- Time: $O(2^{m+n})$, Space: $O(m+n)$ (call stack).

### Better
- 2D DP Table of size `m x n` storing minimum cost to reach each cell.
- Time: $O(m \times n)$, Space: $O(m \times n)$.

### Optimal
- Space-optimized 1D DP array of size `n` (number of columns).
- Initialize the 1D array as the first row's cumulative sums.
- For each subsequent row, update the first column `dp[0] += grid[row][0]`, then update each column `col` as `grid[row][col] + min(dp[col], dp[col-1])`.

---

## Code (Python)

```python
class Solution:
    def minPathSum(self, grid: list[list[int]]) -> int:
        num_rows = len(grid)
        num_cols = len(grid[0])

        # dp[c] stores the minimum path sum to reach cell in current row at column c
        dp = [0] * num_cols

        # Initialize the first cell
        dp[0] = grid[0][0]

        # Initialize the first row (can only come from the left)
        for col in range(1, num_cols):
            dp[col] = dp[col - 1] + grid[0][col]

        # Process remaining rows
        for row in range(1, num_rows):
            # First cell of the row (can only come from directly above)
            dp[0] += grid[row][0]

            for col in range(1, num_cols):
                # Transition: min(from above, from left) + current cell value
                from_above = dp[col]
                from_left = dp[col - 1]
                dp[col] = grid[row][col] + min(from_above, from_left)

        return dp[-1]
```

---

## Dry Run (Smart Example)

Input: `grid = [[1, 2, 5], [3, 2, 1], [4, 1, 2]]`

| Step | Variables | Explanation |
| :--- | :--- | :--- |
| 1 | `row = 0`, `dp = [1, 3, 8]` | Initialized first row with prefix sums: `[1, 1+2, 3+5]`. |
| 2 | `row = 1`, `col = 0..2` | `col=0`: `1+3=4`. `col=1`: `2+min(3,4)=5`. `col=2`: `1+min(8,5)=6`. `dp = [4, 5, 6]`. |
| 3 | `row = 2`, `col = 0..1` | `col=0`: `4+4=8`. `col=1`: `1+min(5,8)=6`. |
| 4 | `row = 2`, `col = 2` | `col=2`: `2+min(6,6)=8`. Final `dp = [8, 6, 8]`. Answer is `dp[2] = 8`. |

---

## Edge Cases

- **Single cell (`1x1`):** Loop does not execute; returns `grid[0][0]` directly.
- **Single row (`1xn`):** Traverses only leftward prefix sum; correct cost.
- **Single column (`mx1`):** Traverses only downward prefix sum; correct cost.
- **All zeros / large values:** Correctly handles `0` cost steps and large integer accumulations without overflow in Python.

---

## Mistakes

- User Mistake: No specific note provided.
- Forgetting that the first row and first column have only 1 incoming direction (boundary condition oversight).
- Overwriting the input `grid` in-place when immutability is requested by the interviewer.

---

## Complexity

Time: $O(m \times n)$ → Every cell in the $m \times n$ grid is visited exactly once.
Space: $O(n)$ → Only a single 1D array of size equal to the number of columns is maintained.

---

## Similar Problems

- [Unique Paths](https://leetcode.com/problems/unique-paths/) - Medium
- [Unique Paths II](https://leetcode.com/problems/unique-paths-ii/) - Medium
- [Dungeon Game](https://leetcode.com/problems/dungeon-game/) - Hard
- [Triangle](https://leetcode.com/problems/triangle/) - Medium

---

## Tags and Properties

- #dsa #important #revisit #dynamicprogramming #griddp
- Concepts: [[Dynamic Programming]], [[Grid DP]], [[Prefix Sum]]
- **Last Revised:** 2026-12-01
- **Problem Link:** [LeetCode - Minimum Path Sum](https://leetcode.com/problems/minimum-path-sum/)

---
### 🔄 Revision Checklist
- [ ] Day 2 Revision (2026-12-03)
- [ ] Day 7 Revision (2026-12-08)
- [ ] Day 15 Revision (2026-12-16)
- [ ] Day 30 Revision (2026-12-31)
