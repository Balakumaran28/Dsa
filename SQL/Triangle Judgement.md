# Triangle Judgement

- **LeetCode:** [Triangle Judgement](https://leetcode.com/problems/triangle-judgement/)
- **Topic:** SQL, CASE WHEN, Conditional Logic
- **Language:** PostgreSQL
- **Status:** Solved

---

## 1. My Intuition

Three line segments can form a triangle only if the sum of any two sides is strictly greater than the third side.

We need to check all three possible combinations and return `Yes` or `No`.

---

## 2. My Approach

1. Select `x`, `y`, and `z` from the `Triangle` table.
2. Use `CASE WHEN` to evaluate the triangle inequality theorem.
3. Check all three conditions:
   - `x + y > z`
   - `y + z > x`
   - `z + x > y`
4. If all conditions are true, return `'Yes'`; otherwise, return `'No'`.

---

## 3. Where I Got Stuck / My Mistake

No mistakes. Solved independently.

---

## 4. What Clicked

- `CASE WHEN` allows conditional output in SQL.
- `AND` ensures all three conditions must be satisfied.
- The triangle inequality requires strict greater-than comparisons, not greater-than-or-equal-to.

---

## 5. Final Submitted Code

```sql
SELECT
    x,
    y,
    z,
    CASE
        WHEN (x + y > z)
         AND (y + z > x)
         AND (z + x > y)
        THEN 'Yes'
        ELSE 'No'
    END AS triangle
FROM Triangle;
```

---

## 6. Complexity Analysis

- **Time Complexity:** $O(n)$, where $n$ is the number of rows.
- **Space Complexity:** $O(1)$, excluding the result.

---

## 7. Revision Notes

- Triangle inequality: $a + b > c$, $b + c > a$, and $c + a > b$.
- Use `CASE WHEN` for conditional values.
- Use `AND` when every condition must be true.
- Equality is not sufficient to form a valid triangle.
