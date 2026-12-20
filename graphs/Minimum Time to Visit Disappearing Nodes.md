# Minimum Time to Visit Disappearing Nodes

- **LeetCode:** [Minimum Time to Visit Disappearing Nodes](https://leetcode.com/problems/minimum-time-to-visit-disappearing-nodes/)
- **Topic:** Graphs, Dijkstra's Algorithm, Shortest Path, Priority Queue
- **Language:** Java
- **Status:** Solved

---

## 1. My Intuition

I need to find the minimum time required to reach every node from node `0`.

However, each node has a disappearance time. I can only visit a node if I reach it strictly before its disappearance time.

I identified that this is a modified Dijkstra's shortest path problem.

---

## 2. My Approach

1. Build an adjacency list to represent the undirected graph.
2. Initialize the distance array with `Integer.MAX_VALUE`.
3. Set the starting node's time to `0`.
4. Use a min-priority queue to process nodes based on their arrival time.
5. Remove the node with the minimum time from the priority queue.
6. Skip outdated entries if the current time is greater than the recorded minimum time.
7. For every adjacent node, calculate the new arrival time.
8. Check two conditions:
   - The new arrival time must be smaller than the previously recorded time.
   - The new arrival time must be strictly smaller than the node's disappearance time.
9. Update the distance and push the new state into the priority queue.
10. Convert unreachable nodes from infinity to `-1`.

---

## 3. Where I Got Stuck / My Mistake

No major mistake. I independently identified that Dijkstra's algorithm could be modified by adding a disappearance-time condition during relaxation.

---

## 4. What Clicked

The normal Dijkstra relaxation condition is:

`newTime < time[next]`

But this problem introduces an additional restriction:

`newTime < disappear[next]`

Both conditions must be satisfied before updating the shortest arrival time.

Reaching a node exactly when it disappears is not allowed.

---

## 5. Final Submitted Code

```java
class Solution {
    public int[] minimumTime(int n, int[][] edges, int[] disappear) {

        ArrayList<ArrayList<int[]>> adj = new ArrayList<>();

        for (int i = 0; i < n; i++) {
            adj.add(new ArrayList<>());
        }

        for (int i = 0; i < edges.length; i++) {
            int u = edges[i][0];
            int v = edges[i][1];
            int t = edges[i][2];

            adj.get(u).add(new int[]{v, t});
            adj.get(v).add(new int[]{u, t});
        }

        int[] time = new int[n];
        Arrays.fill(time, Integer.MAX_VALUE);

        time[0] = 0;

        PriorityQueue<int[]> pq =
            new PriorityQueue<>((a, b) -> Integer.compare(a[1], b[1]));

        pq.offer(new int[]{0, 0});

        while (!pq.isEmpty()) {

            int[] currn = pq.poll();

            int curr = currn[0];
            int t = currn[1];

            if (t > time[curr]) continue;

            for (int[] edge : adj.get(curr)) {

                if (t + edge[1] < time[edge[0]] &&
                    t + edge[1] < disappear[edge[0]]) {

                    time[edge[0]] = t + edge[1];

                    pq.offer(new int[]{edge[0], t + edge[1]});
                }
            }
        }

        for (int i = 0; i < n; i++) {
            if (time[i] == Integer.MAX_VALUE) {
                time[i] = -1;
            }
        }

        return time;
    }
}
```

---

## 6. Complexity Analysis

- **Time Complexity:** $O((V + E) \log V)$
- **Space Complexity:** $O(V + E)$

---

## 7. Revision Notes

- Dijkstra works with non-negative edge weights.
- Use an adjacency list for efficient graph representation.
- Use a min-priority queue to process the smallest distance first.
- Skip outdated priority queue entries.
- Additional constraints can be incorporated into the relaxation condition.
- Reaching a disappearing node exactly at its disappearance time is invalid.
