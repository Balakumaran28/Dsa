# Find Customer Referee

- **LeetCode:** [Find Customer Referee](https://leetcode.com/problems/find-customer-referee/)
- **Topic:** SQL, WHERE Clause, NULL Handling, Comparison Operators
- **Language:** MySQL
- **Status:** Solved

---

## 1. My Intuition

I need to find customers who were either:

1. Referred by someone other than customer 2.
2. Not referred by anyone.

I can solve this directly using the `WHERE` clause without requiring a `JOIN`.

---

## 2. My Approach

1. Select the customer names from the `Customer` table.
2. Check whether `referee_id` is `NULL`.
3. Check whether `referee_id` is not equal to `2`.
4. Use the `OR` operator to combine both conditions.
5. Return customers satisfying either condition.

---

## 3. Where I Got Stuck / My Mistake

No major mistake. I independently identified the two filtering conditions and combined them using `OR`.

---

## 4. What Clicked

- `IS NULL` identifies customers without a referee.
- `!= 2` identifies customers referred by someone other than customer 2.
- `OR` allows either condition to be satisfied.
- `NULL` must be checked using `IS NULL`, not `= NULL`.

---

## 5. Final Submitted Code

```sql
SELECT name
FROM Customer
WHERE referee_id IS NULL OR referee_id != 2;
```

---

## 6. Complexity Analysis

- **Time Complexity:** $O(N)$ conceptually, where $N$ is the number of customer records.
- **Space Complexity:** Depends on the database execution plan and result storage.

---

## 7. Revision Notes

- `IS NULL` checks for missing values.
- `IS NOT NULL` checks for non-NULL values.
- `!=` and `<>` represent not equal.
- `AND` requires both conditions to be true.
- `OR` requires at least one condition to be true.
- Comparisons involving `NULL` produce `UNKNOWN`.
