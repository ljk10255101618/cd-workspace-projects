# 🔗 图 (Graph)

> 复杂关系的建模利器

---

## 📖 基本概念

### 图的定义
图由**顶点 (Vertex)** 和**边 (Edge)** 组成，用于表示对象之间的关系。

### 图的类型
```
无向图:              有向图:             加权图:
A ─── B             A → B               A ──5─ B
│ ╲   │             ↓   ↙              │      │
│   ╲ │             C ← E               3      2
│    ╲│            ↗  ↘                │      │
C ─── D             D → B               C ──1─ D

度: 节点的边数       入度/出度           边有权重
无向图度=入度+出度                          
```

### 图的表示
```python
# 邻接矩阵
#     A  B  C  D
#  A  0  1  1  1
#  B  1  0  0  1
#  C  1  0  0  1
#  D  1  1  1  0

adj_matrix = [
    [0, 1, 1, 1],
    [1, 0, 0, 1],
    [1, 0, 0, 1],
    [1, 1, 1, 0]
]

# 邻接表
# A: B, C, D
# B: A, D
# C: A, D
# D: A, B, C

adj_list = {
    'A': ['B', 'C', 'D'],
    'B': ['A', 'D'],
    'C': ['A', 'D'],
    'D': ['A', 'B', 'C']
}
```

---

## 💻 代码实现

### 图的类
```python
class Graph:
    def __init__(self, directed=False):
        self.directed = directed
        self.adj = {}  # 邻接表
    
    def add_vertex(self, v):
        if v not in self.adj:
            self.adj[v] = []
    
    def add_edge(self, u, v, weight=None):
        self.add_vertex(u)
        self.add_vertex(v)
        self.adj[u].append((v, weight))
        if not self.directed:
            self.adj[v].append((u, weight))
    
    def remove_edge(self, u, v):
        if u in self.adj:
            self.adj[u] = [x for x in self.adj[u] if x[0] != v]
        if not self.directed and v in self.adj:
            self.adj[v] = [x for x in self.adj[v] if x[0] != u]
    
    def remove_vertex(self, v):
        if v in self.adj:
            del self.adj[v]
        for u in self.adj:
            self.adj[u] = [x for x in self.adj[u] if x[0] != v]
    
    def get_neighbors(self, v):
        return self.adj.get(v, [])
    
    def __str__(self):
        result = []
        for v in self.adj:
            result.append(f"{v}: {self.adj[v]}")
        return "\n".join(result)
```

---

## 🎯 图的遍历

### 1. 深度优先搜索 (DFS)
```python
# 递归版本
def dfs_recursive(graph, start, visited=None):
    if visited is None:
        visited = set()
    
    visited.add(start)
    print(start)  # 处理节点
    
    for neighbor, _ in graph.get_neighbors(start):
        if neighbor not in visited:
            dfs_recursive(graph, neighbor, visited)
    
    return visited

# 迭代版本 (栈)
def dfs_iterative(graph, start):
    visited = set()
    stack = [start]
    result = []
    
    while stack:
        node = stack.pop()
        if node not in visited:
            visited.add(node)
            result.append(node)
            
            # 逆序入栈保证顺序
            neighbors = graph.get_neighbors(node)
            for neighbor, _ in reversed(neighbors):
                if neighbor not in visited:
                    stack.append(neighbor)
    
    return result
```

### 2. 广度优先搜索 (BFS)
```python
from collections import deque

def bfs(graph, start):
    visited = set()
    queue = deque([start])
    visited.add(start)
    result = []
    
    while queue:
        node = queue.popleft()
        result.append(node)  # 处理节点
        
        for neighbor, _ in graph.get_neighbors(node):
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)
    
    return result

# BFS 最短路径
def bfs_shortest_path(graph, start, end):
    if start == end:
        return [start]
    
    visited = set([start])
    queue = deque([(start, [start])])
    
    while queue:
        node, path = queue.popleft()
        
        for neighbor, _ in graph.get_neighbors(node):
            if neighbor == end:
                return path + [neighbor]
            
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append((neighbor, path + [neighbor]))
    
    return None  # 无路径
```

---

## ⚡ 复杂度分析

| 操作 | 邻接表 | 邻接矩阵 |
|------|:------:|:-------:|
| 添加边 | O(1) | O(1) |
| 删除边 | O(V) | O(1) |
| 添加顶点 | O(1) | O(V²) |
| 遍历 | O(V+E) | O(V²) |

---

## 📝 经典题目

### 基础 ⭐⭐
| 题目 | 链接 |
|------|------|
| 岛屿数量 | [LeetCode 200](https://leetcode.cn/problems/number-of-islands/) |
| 克隆图 | [LeetCode 133](https://leetcode.cn/problems/clone-graph/) |
| 钥匙和房间 | [LeetCode 841](https://leetcode.cn/problems/keys-and-rooms/) |

### 中等 ⭐⭐⭐
| 题目 | 链接 |
|------|------|
| 课程表 (拓扑排序) | [LeetCode 207](https://leetcode.cn/problems/course-schedule/) |
| 火星人拓扑排序 | [LeetCode 210](https://leetcode.cn/problems/course-schedule-ii/) |
| 克隆图 | [LeetCode 133](https://leetcode.cn/problems/clone-graph/) |

### 困难 ⭐⭐⭐⭐
| 题目 | 链接 |
|------|------|
| 最短路径 (加权) | [LeetCode 743](https://leetcode.cn/problems/network-delay-time/) |
| 课程表 IV | [LeetCode 1462](https://leetcode.cn/problems/course-schedule-iv/) |

---

## 🎯 高级算法

### 1. 拓扑排序
```python
def topological_sort(graph):
    """
    适用: 有向无环图 (DAG)
    结果: 节点的线性顺序，满足所有依赖关系
    """
    in_degree = {v: 0 for v in graph.adj}
    
    # 计算入度
    for v in graph.adj:
        for neighbor, _ in graph.adj[v]:
            in_degree[neighbor] += 1
    
    # 入度为0的节点入队
    from collections import deque
    queue = deque([v for v in in_degree if in_degree[v] == 0])
    result = []
    
    while queue:
        node = queue.popleft()
        result.append(node)
        
        for neighbor, _ in graph.get_neighbors(node):
            in_degree[neighbor] -= 1
            if in_degree[neighbor] == 0:
                queue.append(neighbor)
    
    return result if len(result) == len(graph.adj) else []  # 有环返回空
```

### 2. Dijkstra 最短路径
```python
import heapq

def dijkstra(graph, start):
    """
    适用: 加权无向图，边权非负
    时间: O(E log V)
    """
    distances = {v: float('inf') for v in graph.adj}
    distances[start] = 0
    pq = [(0, start)]  # (距离, 节点)
    visited = set()
    
    while pq:
        dist, node = heapq.heappop(pq)
        
        if node in visited:
            continue
        visited.add(node)
        
        for neighbor, weight in graph.get_neighbors(node):
            new_dist = dist + weight
            if new_dist < distances[neighbor]:
                distances[neighbor] = new_dist
                heapq.heappush(pq, (new_dist, neighbor))
    
    return distances
```

### 3. 并查集 (Union-Find)
```python
class UnionFind:
    def __init__(self, n):
        self.parent = list(range(n))
        self.rank = [0] * n
    
    def find(self, x):
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])  # 路径压缩
        return self.parent[x]
    
    def union(self, x, y):
        px, py = self.find(x), self.find(y)
        if px == py:
            return False
        
        # 按秩合并
        if self.rank[px] < self.rank[py]:
            px, py = py, px
        self.parent[py] = px
        if self.rank[px] == self.rank[py]:
            self.rank[px] += 1
        
        return True
    
    def connected(self, x, y):
        return self.find(x) == self.find(y)
```

---

## 💡 面试要点

### 图的遍历选择
| 场景 | 算法 |
|------|------|
| 找连通分量 | DFS/BFS |
| 最短路径 (无权) | BFS |
| 最短路径 (加权) | Dijkstra |
| 拓扑排序 | BFS ( Kahn ) |
| 检测环 | DFS/BFS |
| 岛屿问题 | DFS/BFS |

### 易错点
1. **有向 vs 无向**: 邻接表表示要区分
2. **访问标记**: 避免重复访问
3. **孤立节点**: 处理图中可能有孤立的顶点
4. **环检测**: 图有环时某些算法会死循环

### BFS vs DFS
```
BFS:  queue, 适合最短路径, 层序, 找最短
DFS:  stack, 适合路径, 拓扑排序, 递归实现
```

---

## 📊 图的应用

| 应用 | 图的类型 | 算法 |
|------|:-------:|------|
| 社交网络 | 无向图 | BFS |
| 地图导航 | 加权图 | Dijkstra |
| 任务调度 | DAG | 拓扑排序 |
| 编译器依赖 | DAG | 拓扑排序 |
| 网络路由 | 加权图 | Dijkstra |
| 迷宫问题 | 无向图 | DFS/BFS |

---

> 📚 相关章节: [[栈与队列]] | [[树]] | [[哈希表]]
