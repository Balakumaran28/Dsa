# Find the City With the Smallest Number of Neighbors at a Threshold Distance

- **LeetCode:** [Find the City With the Smallest Number of Neighbors at a Threshold Distance](https://leetcode.com/problems/find-the-city-with-the-smallest-number-of-neighbors-at-a-threshold-distance/)
- **Topic:** Graph, Floyd-Warshall, All-Pairs Shortest Path
- **Language:** Java
- **Status:** Solved

---

## 1. My Intuition

We need to find the city that can reach the smallest number of other cities within the given distance threshold.

Since we need shortest distances between every pair of cities, Floyd-Warshall is suitable.

---

## 2. My Approach

1. Create an $n \times n$ distance matrix.
2. Initialize all distances to `Integer.MAX_VALUE`.
3. Set diagonal distances to zero.
4. Store the given bidirectional edges.
5. Apply Floyd-Warshall to calculate shortest distances.
6. Count reachable cities for every city using the distance threshold.
7. Select the city with the smallest count.
8. If multiple cities have the same count, select the city with the greatest index.

---

## 3. Where I Got Stuck / My Mistake

Initially, I was confused because my selection condition seemed correct, but I wasn't getting the expected result.

The final implementation uses `<=` to update the answer when counts are equal.

---

## 4. What Clicked

- Floyd-Warshall calculates shortest distances between all city pairs.
- A city is reachable if its shortest distance is less than or equal to the threshold.
- Using `<=` ensures the city with the greatest index wins a tie because cities are processed in increasing order.

---

## 5. Final Submitted Code

```java
class Solution {
    public int findTheCity(int n, int[][] edges, int distanceThreshold) {
        int[][] dist = new int[n][n];

        for (int i = 0; i < n; i++) {
            Arrays.fill(dist[i], Integer.MAX_VALUE);
            dist[i][i] = 0;
        }

        for (int i = 0; i < edges.length; i++) {
            int from = edges[i][0];
            int to = edges[i][1];
            int w = edges[i][2];

            dist[from][to] = w;
            dist[to][from] = w;
        }

        for (int k = 0; k < n; k++) {
            for (int i = 0; i < n; i++) {
                for (int j = 0; j < n; j++) {
                    if (dist[i][k] != Integer.MAX_VALUE &&
                        dist[k][j] != Integer.MAX_VALUE &&
                        dist[i][j] > dist[i][k] + dist[k][j]) {

                        dist[i][j] = dist[i][k] + dist[k][j];
                    }
                }
            }
        }

        int city = 0, len = n;

        for (int i = 0; i < n; i++) {
            int count = 0;

            for (int j = 0; j < n; j++) {
                if (dist[i][j] <= distanceThreshold) {
                    count++;
                }
            }

            if (count <= len) {
                len = count;
                city = i;
            }
        }

        return city;
    }
}
```

---

## 6. Complexity Analysis

- **Time Complexity:** $O(V^3)$
- **Space Complexity:** $O(V^2)$

---

## 7. Revision Notes

- Floyd-Warshall solves all-pairs shortest paths.
- Initialize diagonal distances to zero.
- Check infinity before adding distances.
- Count only cities within the distance threshold.
- Use `<=` for greatest-index tie-breaking.
