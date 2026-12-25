# Min Cost to Connect All Points

- **LeetCode:** [Min Cost to Connect All Points](https://leetcode.com/problems/min-cost-to-connect-all-points/)
- **Topic:** Graph, Minimum Spanning Tree, Prim's Algorithm, Priority Queue
- **Language:** Java
- **Status:** Solved

---

## 1. My Intuition

We need to connect all points with the minimum possible total cost.

The cost of connecting two points is their Manhattan distance.

This problem can be converted into a Minimum Spanning Tree problem, where:
- Each point represents a vertex.
- Every pair of points has an edge.
- The edge weight is the Manhattan distance.

I used Prim's Algorithm to find the MST.

---

## 2. My Approach

1. Create an adjacency list for all points.
2. Calculate the Manhattan distance between every pair of points using:

   $$|x_i - x_j| + |y_i - y_j|$$

3. Store the destination point and its edge weight in the adjacency list.
4. Create a `visited` array to track connected points.
5. Use a Min Heap to select the smallest available edge.
6. Start from point `0` by inserting `{0, 0}` into the Priority Queue.
7. Extract the minimum-weight entry.
8. If the point is already visited, skip it.
9. Otherwise, mark it visited and add its edge weight to the answer.
10. Insert all unvisited neighbours into the Priority Queue.
11. Continue until the Priority Queue becomes empty.
12. Return the total MST cost.

---

## 3. Where I Got Stuck / My Mistake

No major mistakes. Solved independently by applying Prim's Algorithm.

---

## 4. What Clicked

- A point can be represented as a graph vertex.
- Manhattan distance becomes the edge weight.
- Every pair of points can be connected, forming a complete weighted graph.
- Prim's Algorithm selects the minimum-weight eligible edge to grow the MST.
- The `visited` array prevents cycles and duplicate vertex selection.
- The same Prim's Algorithm can solve different problems when the graph representation changes.

---

## 5. Final Submitted Code

```java
class Solution {
    public int minCostConnectPoints(int[][] points) {
        int n = points.length;
        boolean[] visited = new boolean[n];

        ArrayList<ArrayList<int[]>> adj = new ArrayList<>();

        for (int i = 0; i < n; i++) {
            adj.add(new ArrayList<>());
        }

        for (int i = 0; i < n; i++) {
            int xi = points[i][0];
            int yi = points[i][1];

            for (int j = 0; j < n; j++) {
                if (i == j) continue;

                int xj = points[j][0];
                int yj = points[j][1];

                int w = Math.abs(xi - xj) +
                        Math.abs(yi - yj);

                adj.get(i).add(new int[]{j, w});
            }
        }

        PriorityQueue<int[]> pq =
            new PriorityQueue<>((a, b) -> a[1] - b[1]);

        pq.offer(new int[]{0, 0});

        int ans = 0;

        while (!pq.isEmpty()) {
            int[] curr = pq.poll();

            int node = curr[0];
            int dist = curr[1];

            if (visited[node]) continue;

            visited[node] = true;
            ans += dist;

            for (int[] edges : adj.get(node)) {
                int next = edges[0];
                int d = edges[1];

                if (!visited[next]) {
                    pq.offer(new int[]{next, d});
                }
            }
        }

        return ans;
    }
}
```

---

## 6. Complexity Analysis

Let $V$ be the number of points.

- **Graph Construction:** $O(V^2)$
- **Prim's Algorithm:** $O(V^2 \log V)$
- **Overall Time Complexity:** $O(V^2 \log V)$
- **Space Complexity:** $O(V^2)$, because the graph is complete.

---

## 7. Revision Notes

- Convert points into graph vertices.
- Manhattan distance is the edge weight.
- A complete graph contains an edge between every pair of vertices.
- Prim's Algorithm finds the Minimum Spanning Tree.
- Use a Min Heap to retrieve the minimum-weight edge.
- Use `visited[]` to avoid cycles.
- An MST contains exactly $V - 1$ edges.
- Learn the optimized Prim's implementation using `minDist[]` without constructing an adjacency list.
