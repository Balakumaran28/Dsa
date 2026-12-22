# Floyd Warshall

- **Platform:** GeeksforGeeks
- **Topic:** Graph, Dynamic Programming, All-Pairs Shortest Path
- **Language:** Java
- **Status:** Solved

---

## 1. My Intuition

We are given a weighted directed graph in the form of an adjacency matrix.

We need to find the shortest distance between every pair of vertices.

Floyd-Warshall can solve this by checking whether travelling through an intermediate vertex gives a shorter path.

---

## 2. My Approach

1. Iterate through every vertex as an intermediate vertex using `k`.
2. Iterate through every source vertex using `i`.
3. Iterate through every destination vertex using `j`.
4. Check whether both `dist[i][k]` and `dist[k][j]` are reachable.
5. Compare the existing distance `dist[i][j]` with the distance through `k`.
6. Update `dist[i][j]` if the new path is shorter.

---

## 3. Where I Got Stuck / My Mistake

Initially, I included unnecessary conditions to skip `i == k` and `j == k`.

These conditions were not required because the diagonal distance is zero.

---

## 4. What Clicked

The most important concept is the role of `k`.

At each iteration, `k` represents an intermediate vertex that can be used to improve the shortest paths.

The Floyd-Warshall formula is:

```text
dist[i][j] = min(dist[i][j], dist[i][k] + dist[k][j]);
```

The `k` loop must be the outermost loop to maintain the dynamic programming order.

Also, checking for infinity before adding distances prevents invalid calculations.

---

## 5. Final Submitted Code

```java
class Solution {
    public void floydWarshall(int[][] dist) {
        int n = dist.length;
        int INF = 100000000;

        for (int k = 0; k < n; k++) {
            for (int i = 0; i < n; i++) {
                for (int j = 0; j < n; j++) {
                    if (dist[i][k] != INF &&
                        dist[k][j] != INF &&
                        dist[i][j] > dist[i][k] + dist[k][j]) {

                        dist[i][j] = dist[i][k] + dist[k][j];
                    }
                }
            }
        }
    }
}
```

---

## 6. Complexity Analysis

- **Time Complexity:** $O(V^3)$
- **Auxiliary Space Complexity:** $O(1)$

---

## 7. Revision Notes

- Floyd-Warshall calculates shortest paths between all pairs of vertices.
- `k` represents the intermediate vertex.
- The `k` loop must be outermost.
- Negative edge weights are supported.
- Negative cycles are not supported by the problem.
- Check infinity before adding distances.
