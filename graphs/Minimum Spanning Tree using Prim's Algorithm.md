# Minimum Spanning Tree using Prim's Algorithm

- **Platform:** GeeksforGeeks
- **Topic:** Graph, Greedy, Minimum Spanning Tree, Priority Queue
- **Language:** Java
- **Status:** Solved

---

## 1. My Intuition

We need to connect all vertices of an undirected weighted graph with the minimum possible total edge weight without forming cycles.

Prim's Algorithm starts from any vertex and repeatedly selects the minimum-weight edge that connects the current MST to an unvisited vertex.

---

## 2. My Approach

1. Create a boolean `visited` array to track visited vertices.
2. Use a Min Heap to always retrieve the edge with the smallest weight.
3. Start from vertex `0` by inserting `{0, 0}` into the Priority Queue, representing `{node, weight}`.
4. Extract the minimum-weight entry from the heap.
5. If the vertex is already visited, skip it.
6. Otherwise, mark it visited and add its edge weight to the MST total.
7. Iterate through its neighbours and insert unvisited neighbours into the heap.
8. Continue until the heap becomes empty.
9. Return the total MST weight.

---

## 3. Where I Got Stuck / My Mistake

Initially, I made a few mistakes:

- Marked vertex `0` as visited before processing it from the heap.
- Used `||` instead of relying on the heap condition.
- Did not check whether neighbouring vertices were already visited before inserting them.
- Needed to understand why duplicate entries can exist in the Priority Queue.

---

## 4. What Clicked

- Prim's Algorithm is a greedy algorithm.
- A Min Heap helps select the cheapest available edge.
- The `visited` array prevents cycles and duplicate vertex selection.
- The same vertex can enter the heap through multiple edges, so we skip it when it has already been visited.
- Prim's minimizes the total weight of the spanning tree, whereas Dijkstra minimizes shortest-path distances from a source.

---

## 5. Final Submitted Code

```java
PriorityQueue<int[]> pq =
    new PriorityQueue<>((a, b) -> a[1] - b[1]);

pq.offer(new int[]{0, 0});

int ans = 0;
boolean[] visited = new boolean[adj.size()];

while (!pq.isEmpty()) {

    int[] curr = pq.poll();

    int node = curr[0];
    int w = curr[1];

    if (visited[node]) continue;

    visited[node] = true;
    ans += w;

    for (ArrayList<Integer> a : adj.get(node)) {

        int next = a.get(0);
        int wn = a.get(1);

        if (!visited[next]) {
            pq.offer(new int[]{next, wn});
        }
    }
}

return ans;
```

---

## 6. Complexity Analysis

- **Time Complexity:** $O((V + E) \log V)$
- **Auxiliary Space Complexity:** $O(V + E)$

---

## 7. Revision Notes

- Prim's Algorithm finds the Minimum Spanning Tree.
- Start from any vertex.
- Always select the minimum-weight eligible edge.
- Use a Min Heap to retrieve the smallest edge efficiently.
- Use `visited[]` to prevent cycles.
- An MST contains exactly $V - 1$ edges.
- A connected graph guarantees that all vertices can be reached.
