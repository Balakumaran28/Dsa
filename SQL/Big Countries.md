# Big Countries

- **LeetCode:** [Big Countries](https://leetcode.com/problems/big-countries/)
- **Topic:** SQL, Filtering, WHERE Clause
- **Language:** PostgreSQL
- **Status:** Solved

---

## 1. My Intuition

A country is big if its area is at least 3 million km² OR its population is at least 25 million.

---

## 2. My Approach

1. Select `name`, `population`, and `area`.
2. Filter countries using the `WHERE` clause.
3. Use `OR` because either condition is sufficient.

---

## 3. Where I Got Stuck / My Mistake

No mistakes. Solved independently.

---

## 4. What Clicked

The `OR` operator allows either condition to qualify a country.

---

## 5. Final Submitted Code

```sql
SELECT name, population, area
FROM World
WHERE population >= 25000000
   OR area >= 3000000;
```

---

## 6. Complexity Analysis

- **Time Complexity:** $O(n)$
- **Space Complexity:** $O(1)$, excluding the result.

---

## 7. Revision Notes

- `AND` requires both conditions.
- `OR` requires at least one condition.
- `WHERE` filters rows based on conditions.
