# Customer Placing the Largest Number of Orders

- **LeetCode:** [Customer Placing the Largest Number of Orders](https://leetcode.com/problems/customer-placing-the-largest-number-of-orders/)
- **Topic:** SQL, GROUP BY, Aggregate Functions, ORDER BY, LIMIT
- **Language:** MySQL
- **Status:** Solved

---

## 1. My Intuition

I need to identify the customer who has placed the largest number of orders.

Since a customer can have multiple orders, I need to group the records by customer and count their orders.

---

## 2. My Approach

1. Select `customer_number` from the `Orders` table.
2. Group records using `GROUP BY customer_number`.
3. Count the orders belonging to each customer using `COUNT(order_number)`.
4. Sort the customers in descending order based on their order count.
5. Use `LIMIT 1` to retrieve the customer with the highest number of orders.

---

## 3. Where I Got Stuck / My Mistake

No major mistake. I independently identified the need for grouping, counting, sorting, and limiting the result.

---

## 4. What Clicked

- `GROUP BY` creates one group for each customer.
- `COUNT()` calculates the number of orders in each group.
- `ORDER BY ... DESC` places the largest count first.
- `LIMIT 1` returns only the top customer.

The problem guarantees that exactly one customer has the largest number of orders, so `LIMIT 1` is sufficient.

---

## 5. Final Submitted Code

```sql
SELECT customer_number
FROM Orders
GROUP BY customer_number
ORDER BY COUNT(order_number) DESC
LIMIT 1;
```

---

## 6. Complexity Analysis

- **Time Complexity:** Depends on the database execution plan; grouping and sorting are the main operations.
- **Space Complexity:** Depends on the database's grouping and sorting implementation.

---

## 7. Revision Notes

- `GROUP BY` groups records based on a column.
- `COUNT()` counts non-NULL values.
- `ORDER BY DESC` sorts in descending order.
- `LIMIT` restricts the number of returned rows.
- For the follow-up where multiple customers can tie, use a subquery with `MAX()` to return all customers having the maximum order count.
