# Not Boring Movies

- **LeetCode:** [Not Boring Movies](https://leetcode.com/problems/not-boring-movies/)
- **Topic:** SQL, WHERE Clause, Modulo Operator, ORDER BY
- **Language:** PostgreSQL
- **Status:** Solved

---

## 1. My Intuition

We need to retrieve movies satisfying two conditions:

1. The movie ID must be odd.
2. The description must not be `'boring'`.

The resulting movies must be sorted by rating in descending order.

---

## 2. My Approach

1. Select all columns from the `Cinema` table.
2. Use the modulo operator `%` to identify odd-numbered IDs.
3. Use `!=` to exclude movies whose description is `'boring'`.
4. Combine both conditions using `AND`.
5. Use `ORDER BY rating DESC` to sort movies from highest to lowest rating.

---

## 3. Where I Got Stuck / My Mistake

No mistakes. Solved independently.

---

## 4. What Clicked

- `%` returns the remainder after division.
- An odd number gives a remainder of `1` when divided by `2`.
- `!=` checks whether two values are not equal.
- `AND` ensures both conditions must be satisfied.
- `ORDER BY DESC` sorts values in descending order.

---

## 5. Final Submitted Code

```sql
SELECT *
FROM Cinema
WHERE id % 2 != 0
  AND description != 'boring'
ORDER BY rating DESC;
```

---

## 6. Complexity Analysis

- **Time Complexity:** $O(n \log n)$, considering sorting.
- **Space Complexity:** $O(n)$ in the general case for sorting, depending on the database execution plan.

---

## 7. Revision Notes

- Use `% 2 != 0` to identify odd numbers.
- Use `!=` for not-equal comparisons.
- Use `AND` when multiple conditions must be satisfied.
- Use `ORDER BY DESC` for descending order.
- Use `SELECT *` when all columns are required.
