# Classes With at Least 5 Students

- **LeetCode:** [Classes With at Least 5 Students](https://leetcode.com/problems/classes-more-than-5-students/)
- **Topic:** SQL, GROUP BY, HAVING, Aggregate Functions
- **Language:** PostgreSQL
- **Status:** Solved

---

## 1. My Intuition

We need to find classes that have at least five students enrolled.

Since multiple students can belong to the same class, we need to group the records by class and count the students in each group.

---

## 2. My Approach

1. Use `GROUP BY class` to group students belonging to the same class.
2. Use `COUNT(class)` to count the number of students in each class.
3. Use `HAVING` to filter groups with at least five students.

---

## 3. Where I Got Stuck / My Mistake

No mistakes. Solved independently.

---

## 4. What Clicked

- `GROUP BY` creates groups based on common values.
- `COUNT()` counts records in each group.
- `HAVING` filters groups after aggregation.
- `WHERE` filters individual rows before grouping, whereas `HAVING` filters grouped results.

---

## 5. Final Submitted Code

```sql
SELECT class
FROM Courses
GROUP BY class
HAVING COUNT(class) >= 5;
```

---

## 6. Complexity Analysis

- **Time Complexity:** $O(n)$, where $n$ is the number of rows.
- **Space Complexity:** $O(k)$, where $k$ is the number of distinct classes, for grouping.

---

## 7. Revision Notes

- Use `GROUP BY` when aggregation is required for each category.
- Use `COUNT()` to count records.
- Use `HAVING` to apply conditions on aggregate results.
- Remember: `WHERE` filters rows; `HAVING` filters groups.
