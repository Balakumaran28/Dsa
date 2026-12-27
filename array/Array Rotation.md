# Array Rotation

- **Platform:** CodeChef
- **Problem Link:** [Array Rotation](https://www.codechef.com/practice/course/accenture-interview-questions/ACCNTRE05/problems/DPNMAO18)
- **Topic:** Arrays, Circular Rotation, Index Mapping
- **Language:** Java
- **Status:** Solved

---

## 1. My Intuition

The problem involves rearranging the elements of an array by shifting their positions based on a given value `K`.

Instead of rotating the array through multiple operations, I can directly calculate the destination index for every element.

---

## 2. My Approach

1. Read the array size `N` and rotation value `K`.
2. Create a new array to store the rotated elements.
3. For every input element at index `i`, calculate its destination index:
   - If `i + K` is less than `N`, place it at `i + K`.
   - Otherwise, use modulo `N` to bring the index back to the beginning.
4. Print the resulting array.

**Key Formula:**

`newIndex = (i + K) % N`

This handles both normal shifting and circular wrapping.

---

## 3. Where I Got Stuck / My Mistake

No major implementation difficulty.

The important part was understanding how to handle indices that exceed the array boundary using modulo.

---

## 4. What Clicked

Circular array rotation can be implemented directly through index mapping without performing actual rotation operations.

The modulo operator makes the index wrap around automatically.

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
        int k = s.nextInt();

        int[] array = new int[n];

        for(int i = 0; i < n; i++){
            array[(i + k) % n] = s.nextInt();
        }

        for(int i = 0; i < n; i++){
            if(i != n - 1){
                System.out.print(array[i] + " ");
            }
            else{
                System.out.print(array[i]);
            }
        }
    }
}
```

---

## 6. Complexity Analysis

- **Time Complexity:** $O(N)$ – Every element is read and placed once, followed by one traversal for printing.
- **Auxiliary Space Complexity:** $O(N)$ – A separate array is used to store the rotated elements.

---

## 7. Revision Notes

- Remember the circular index formula: `(i + K) % N`.
- Modulo is useful for circular array problems.
- Direct index mapping can eliminate unnecessary rotation operations.
