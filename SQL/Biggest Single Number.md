# Biggest Single Number

- **LeetCode:** [Biggest Single Number](https://leetcode.com/problems/biggest-single-number/)
- **Topic:** SQL, GROUP BY, HAVING, ORDER BY, LIMIT, CTE, COALESCE
- **Language:** PostgreSQL
- **Status:** Solved

---

## 1. My Intuition

We need to find the largest number that appears exactly once in the `MyNumbers` table.

If no number appears exactly once, we must return `NULL`.

---

## 2. My Approach

1. Use a CTE named `biggest_number`.
2. Group the records by `num`.
3. Use `HAVING COUNT(num) = 1` to identify numbers appearing exactly once.
4. Sort the qualifying numbers in descending order.
5. Use `LIMIT 1` to retrieve the largest single number.
6. Use a scalar subquery to retrieve the result from the CTE.
7. Apply `COALESCE` to ensure `NULL` is returned when no single number exists.

---

## 3. Where I Got Stuck / My Mistake

No mistakes. Solved independently.

---

## 4. What Clicked

- `GROUP BY` groups identical numbers.
- `HAVING COUNT(num) = 1` filters numbers that occur exactly once.
- `ORDER BY num DESC` places the largest number first.
- `LIMIT 1` returns only the largest qualifying number.
- A CTE makes the query easier to organize.
- A scalar subquery with no rows returns `NULL`.
- `COALESCE` returns the first non-NULL expression. In this query, `COALESCE(..., NULL)` is redundant because the scalar subquery already returns `NULL` when no row exists.

---

## 5. Final Submitted Code

```sql
WITH biggest_number AS (
    SELECT num
    FROM MyNumbers
    GROUP BY num
    HAVING COUNT(num) = 1
    ORDER BY num DESC
    LIMIT 1
)
SELECT COALESCE(
    (SELECT num FROM biggest_number),
    NULL
) AS num;
```

---

## 6. Complexity Analysis

Let $n$ be the number of rows.

- **Grouping:** $O(n)$ expected with hash aggregation.
- **Sorting qualifying numbers:** $O(k \log k)$, where $k$ is the number of distinct single numbers.
- **Overall:** $O(n + k \log k)$ expected.
- **Space Complexity:** $O(n)$ in the general case for grouping and sorting.

---

## 7. Revision Notes

- `GROUP BY` groups duplicate values.
- `HAVING` filters aggregated groups.
- `COUNT(num) = 1` identifies single occurrences.
- `ORDER BY DESC` sorts from largest to smallest.
- `LIMIT 1` returns the largest qualifying number.
- CTEs help structure complex SQL queries.
- Scalar subqueries return `NULL` when they produce no rows.
- `COALESCE` handles `NULL` values.
