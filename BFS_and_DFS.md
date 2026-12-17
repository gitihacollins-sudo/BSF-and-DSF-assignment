# Breadth-First Search (BFS) and Depth-First Search (DFS)

## 1. Algorithms

Assume the graph is represented by an adjacency list and traversal starts at a chosen vertex `start`. The algorithms visit only vertices reachable from `start`.

### BFS

Breadth-First Search visits vertices in increasing distance from the starting vertex. It uses a queue.

```text
BFS(graph, start):
    create an empty set visited
    create an empty queue
    add start to visited
    enqueue start

    while queue is not empty:
        vertex = dequeue
        output vertex

        for each neighbor of vertex:
            if neighbor is not in visited:
                add neighbor to visited
                enqueue neighbor
```

### DFS

Depth-First Search follows each path as far as possible before backtracking. This recursive version uses the call stack.

```text
DFS(graph, vertex, visited):
    add vertex to visited
    output vertex

    for each neighbor of vertex:
        if neighbor is not in visited:
            DFS(graph, neighbor, visited)

To start:
    create an empty set visited
    DFS(graph, start, visited)
```

With an adjacency-list representation, both algorithms take `O(V + E)` time and `O(V)` additional space, where `V` is the number of vertices and `E` is the number of edges.

## 2. C++ Program

This program reads an undirected graph, then prints its BFS and DFS traversals starting from the selected vertex. Vertices are numbered from `0` to `V - 1`.

```cpp
#include <iostream>
#include <queue>
#include <vector>

using namespace std;

void bfs(const vector<vector<int>>& graph, int start) {
    vector<bool> visited(graph.size(), false);
    queue<int> pending;

    visited[start] = true;
    pending.push(start);

    cout << "BFS: ";
    while (!pending.empty()) {
        int vertex = pending.front();
        pending.pop();
        cout << vertex << ' ';

        for (int neighbor : graph[vertex]) {
            if (!visited[neighbor]) {
                visited[neighbor] = true;
                pending.push(neighbor);
            }
        }
    }
    cout << '\n';
}

void dfsVisit(const vector<vector<int>>& graph,
              int vertex,
              vector<bool>& visited) {
    visited[vertex] = true;
    cout << vertex << ' ';

    for (int neighbor : graph[vertex]) {
        if (!visited[neighbor]) {
            dfsVisit(graph, neighbor, visited);
        }
    }
}

void dfs(const vector<vector<int>>& graph, int start) {
    vector<bool> visited(graph.size(), false);
    cout << "DFS: ";
    dfsVisit(graph, start, visited);
    cout << '\n';
}

int main() {
    int vertices, edges;
    cout << "Enter number of vertices and edges: ";
    if (!(cin >> vertices >> edges) || vertices <= 0 || edges < 0) {
        cerr << "Invalid number of vertices or edges.\n";
        return 1;
    }

    vector<vector<int>> graph(vertices);
    cout << "Enter each edge as two vertex numbers (0 to "
         << vertices - 1 << "):\n";

    for (int i = 0; i < edges; ++i) {
        int first, second;
        if (!(cin >> first >> second) ||
            first < 0 || first >= vertices ||
            second < 0 || second >= vertices) {
            cerr << "Invalid edge.\n";
            return 1;
        }

        graph[first].push_back(second);
        graph[second].push_back(first);
    }

    int start;
    cout << "Enter starting vertex: ";
    if (!(cin >> start) || start < 0 || start >= vertices) {
        cerr << "Invalid starting vertex.\n";
        return 1;
    }

    bfs(graph, start);
    dfs(graph, start);
    return 0;
}
```

### Example

For this input:

```text
5 5
0 1
0 2
1 3
1 4
2 4
0
```

The program prints:

```text
BFS: 0 1 2 3 4
DFS: 0 1 3 4 2
```
