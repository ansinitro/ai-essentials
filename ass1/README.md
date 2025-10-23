# Assignment 1 — Pathfinding in a Maze using BFS, DFS, and A*  

---

## 🎯 Objective
Implement three classical graph search algorithms — **Breadth-First Search (BFS)**, **Depth-First Search (DFS)**, and **A\*** — to find the path from a **start** point to a **goal** point in a maze.

---

## 🧩 Task Description

### 1. Implement Search Algorithms

#### 🔹 BFS — Breadth-First Search
- Explore all possible paths **level by level**.
- Guarantees **shortest path** in an unweighted maze.
- Use a **queue** (`collections.deque`).

#### 🔹 DFS — Depth-First Search
- Explore as far as possible along one branch before backtracking.
- Use a **stack** (can use Python list as stack).
- May not guarantee shortest path, but simpler to implement.

#### 🔹 A\* (A-star)
- Use a **heuristic** function to guide the search.  
- Heuristic: Manhattan distance  
```

h(x, y) = abs(x_goal - x) + abs(y_goal - y)

```
- Priority queue (`heapq`) can be used for managing open nodes.

---


### 2. Comparison and Discussion
After implementation:
- Compare **execution time**, **path length**, and **visited nodes** for BFS, DFS, and A\*.
- Discuss which algorithm is most efficient and why.

| Algorithm | Shortest Path | Time Complexity | Space Complexity | Notes |
|------------|---------------|------------------|------------------|-------|
| BFS | ✅ Yes | O(V + E) | O(V) | Good for unweighted grids |
| DFS | ❌ Not always | O(V + E) | O(V) | May get stuck in deep paths |
| A*  | ✅ Yes (optimal with admissible heuristic) | O(E) | O(V) | Fastest with good heuristic |

---

## 🧠 Questions for Self-Check
1. What data structures are used in BFS, DFS, and A\*?  
2. How does the A\* heuristic influence search efficiency?  
3. Why does BFS guarantee the shortest path but DFS does not?  
4. What happens if the heuristic in A\* **overestimates** the distance?  
5. How can you adapt these algorithms for **weighted** mazes or graphs?

---

## 💡 Recommended Python Modules
- `collections` (for `deque`)
- `heapq` (for priority queue in A\*)
- `time` (for measuring performance)
- `matplotlib` or `pygame` *(optional, for visualization)*

