# Shortest Path with Alternating Colors

- **LeetCode:** [Shortest Path with Alternating Colors](https://leetcode.com/problems/shortest-path-with-alternating-colors/)
- **Topic:** Graphs, BFS, Multi-State BFS, Shortest Path
- **Language:** Java
- **Status:** Solved

---

## 1. My Intuition

I need to find the shortest path from node `0` to every other node, ensuring that consecutive edges have alternating colors.

Initially, I used BFS with an adjacency list storing the destination node and edge color.

However, my implementation failed when multiple edges connected the same nodes with different colors.

---

## 2. My Approach

1. Build an adjacency list containing the destination node and edge color.
2. Represent red edges using `0` and blue edges using `1`.
3. Initialize the answer array with `-1`.
4. Use BFS starting from node `0`.
5. Maintain the current node and the color of the edge used to reach it.
6. Initially, use color `2` to indicate that no edge has been used yet.
7. Maintain a two-dimensional visited array:
   - `visited[node][0]` means the node was reached using a red edge.
   - `visited[node][1]` means the node was reached using a blue edge.
8. Only traverse an edge if its color differs from the previous edge color.
9. Mark the corresponding state visited and add it to the queue.
10. Use BFS levels to determine the shortest distance.

---

## 3. Where I Got Stuck / My Mistake

Initially, I maintained only one distance for each node using `ans[]`.

This caused a problem when the same node could be reached using both red and blue edges.

Although both visits could have the same distance, they represent different states because the next permitted edge color depends on the previous edge color.

I also initially suspected that parallel edges needed a special color value, but that was not the actual issue.

The actual issue was failing to distinguish the two possible arrival states at a node.

---

## 4. What Clicked

The important realization was that reaching the same node using different colors creates different BFS states.

For example:

- Reaching node `1` through red means the next edge must be blue.
- Reaching node `1` through blue means the next edge must be red.

Therefore, the visited state must contain both the node and the previous edge color.

This is called **Multi-State BFS**.

---

## 5. Final Submitted Code

```java
class Solution {
    public int[] shortestAlternatingPaths(int n, int[][] redEdges, int[][] blueEdges) {

        ArrayList<ArrayList<int[]>> adj = new ArrayList<>();

        for (int i = 0; i < n; i++) {
            adj.add(new ArrayList<>());
        }

        for (int[] e : redEdges) {
            adj.get(e[0]).add(new int[]{e[1], 0});
        }

        for (int[] e : blueEdges) {
            adj.get(e[0]).add(new int[]{e[1], 1});
        }

        int[] ans = new int[n];
        Arrays.fill(ans, -1);

        boolean[][] visited = new boolean[n][2];

        Queue<int[]> q = new LinkedList<>();

        q.offer(new int[]{0, 2});
        visited[0][0] = true;
        visited[0][1] = true;

        int level = 0;

        while (!q.isEmpty()) {

            int size = q.size();

            while (size-- > 0) {

                int[] curr = q.poll();

                int node = curr[0];
                int color = curr[1];

                if (ans[node] == -1) {
                    ans[node] = level;
                }

                for (int[] next : adj.get(node)) {

                    int adjNode = next[0];
                    int nextColor = next[1];

                    if (nextColor != color &&
                        !visited[adjNode][nextColor]) {

                        visited[adjNode][nextColor] = true;

                        q.offer(new int[]{adjNode, nextColor});
                    }
                }
            }

            level++;
        }

        return ans;
    }
}
```

---

## 6. Complexity Analysis

- **Time Complexity:** $O(V + E)$
- **Space Complexity:** $O(V + E)$

Each node has at most two visited states, one for each edge color.

---

## 7. Revision Notes

- Normal BFS tracks visited nodes.
- Multi-State BFS tracks both the node and its current state.
- For alternating colors, maintain two visited states per node.
- Red followed by blue is valid.
- Blue followed by red is valid.
- Two visits to the same node can be necessary if their arrival colors differ.
- Parallel edges do not require a special color value.
