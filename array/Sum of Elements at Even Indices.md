# Sum of Elements at Even Indices

- **Platform:** CodeChef
- **Problem Link:** [Sum of Elements at Even Indices](https://www.codechef.com/practice/course/hackwithinfy/HCKINFY8/problems/SAEVI)
- **Topic:** Arrays, Conditional Traversal, Modulo
- **Language:** Java
- **Status:** Solved

---

## 1. My Intuition

The problem requires calculating the sum of array elements that satisfy two conditions:

1. The element must be at an even index.
2. Its value must be greater than twice the given value `K`.

Instead of traversing the array multiple times, I can check both conditions while reading each element.

---

## 2. My Approach

1. Read the array size `N` and the value `K`.
2. Calculate `2 * K` and store it in a `long` variable.
3. Initialize a sum variable to zero.
4. Traverse the array and read each element.
5. Check whether:
   - The current index is even using `i % 2 == 0`.
   - The current element is greater than `2 * K`.
6. If both conditions are satisfied, add the element to the sum.
7. Print the final sum.

---

## 3. Where I Got Stuck / My Mistake

No major implementation difficulty.

One important consideration was using `long` instead of `int` to avoid integer overflow while calculating twice `K` and accumulating the sum.

---

## 4. What Clicked

Both conditions can be evaluated during a single traversal.

Using modulo helps identify even indices, and using a `long` data type makes the calculation safer for larger values.

---

## 5. Final Submitted Code

```java
import java.util.*;
import java.lang.*;
import java.io.*;

class Codechef
{
    public static void main (String[] args) throws java.lang.Exception
    {
        Scanner s = new Scanner(System.in);

        int n = s.nextInt();
        long twok = 2 * s.nextLong();

        long sum = 0;
        long[] array = new long[n];

        for(int i = 0; i < n; i++){
            array[i] = s.nextLong();

            if(i % 2 == 0 && array[i] > twok){
                sum += array[i];
            }
        }

        System.out.println(sum);
    }
}
```

---

## 6. Complexity Analysis

- **Time Complexity:** $O(N)$ – Each element is read and checked exactly once.
- **Auxiliary Space Complexity:** $O(N)$ – An array is used to store the input elements.

---

## 7. Revision Notes

- Use `i % 2 == 0` to identify even indices.
- Multiple conditions can be combined using the logical AND operator.
- Use `long` when values or accumulated sums may exceed the `int` range.
- When only an aggregate result is required, consider whether storing the entire array is necessary.
