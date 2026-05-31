# 📚 栈与队列 (Stack & Queue)

> 后进先出与先进先出

---

## 📖 基本概念

### 栈 (Stack) - LIFO
```
     ┌─────┐
     │  50 │  ← TOP (栈顶)
     ├─────┤
     │  30 │  
     ├─────┤
     │  10 │  ← BOTTOM (栈底)
     └─────┘
     
push(70) → 70 入栈到顶部
pop()    → 50 出栈 (最后进入的先出去)
```

### 队列 (Queue) - FIFO
```
    ┌────┬────┬────┬────┬────┐
 ←  │ 10 │ 20 │ 30 │ 40 │ 50 │  ←
 FRONT                     REAR
    └────┴────┴────┴────┴────┘
    
enqueue(60) → 60 入队到尾部
dequeue()  → 10 出队 (最先进入的先出去)
```

---

## 💻 代码实现

### 栈的实现
```python
# 方法一：数组实现
class Stack:
    def __init__(self):
        self.stack = []
    
    def push(self, x):
        self.stack.append(x)
    
    def pop(self):
        if self.is_empty():
            raise IndexError("Pop from empty stack")
        return self.stack.pop()
    
    def peek(self):
        if self.is_empty():
            return None
        return self.stack[-1]
    
    def is_empty(self):
        return len(self.stack) == 0
    
    def size(self):
        return len(self.stack)

# 方法二：链表实现
class Node:
    def __init__(self, val):
        self.val = val
        self.next = None

class LinkedStack:
    def __init__(self):
        self.top = None
        self.size = 0
    
    def push(self, x):
        node = Node(x)
        node.next = self.top
        self.top = node
        self.size += 1
    
    def pop(self):
        if self.is_empty():
            raise IndexError("Pop from empty stack")
        val = self.top.val
        self.top = self.top.next
        self.size -= 1
        return val
```

### 队列的实现
```python
# 方法一：数组实现（效率低）
class ArrayQueue:
    def __init__(self, capacity):
        self.capacity = capacity
        self.queue = [None] * capacity
        self.front = self.rear = 0
    
    def enqueue(self, x):
        if (self.rear + 1) % self.capacity == self.front:
            raise OverflowError("Queue is full")
        self.queue[self.rear] = x
        self.rear = (self.rear + 1) % self.capacity
    
    def dequeue(self):
        if self.is_empty():
            raise IndexError("Queue is empty")
        val = self.queue[self.front]
        self.front = (self.front + 1) % self.capacity
        return val

# 方法二：链表实现
class LinkedQueue:
    def __init__(self):
        self.front = self.rear = None
        self.size = 0
    
    def enqueue(self, x):
        node = Node(x)
        if self.rear:
            self.rear.next = node
            self.rear = node
        else:
            self.front = self.rear = node
        self.size += 1
    
    def dequeue(self):
        if self.is_empty():
            raise IndexError("Queue is empty")
        val = self.front.val
        self.front = self.front.next
        if not self.front:
            self.rear = None
        self.size -= 1
        return val

# 方法三：Python 内置
from collections import deque
queue = deque()      # 创建空队列
queue.append(x)      # 入队
queue.popleft()      # 出队
```

---

## ⚡ 复杂度分析

### 栈
| 操作 | 时间复杂度 | 空间复杂度 |
|------|:---------:|:---------:|
| push | O(1) | O(1) |
| pop | O(1) | - |
| peek | O(1) | - |
| isEmpty | O(1) | - |

### 队列
| 操作 | 时间复杂度 | 空间复杂度 |
|------|:---------:|:---------:|
| enqueue | O(1) | O(1) |
| dequeue | O(1) | - |
| peek | O(1) | - |
| isEmpty | O(1) | - |

---

## 🎯 应用场景

### 栈的经典应用
```python
# 1. 括号匹配
def is_valid(s: str) -> bool:
    stack = []
    mapping = {')': '(', '}': '{', ']': '['}
    for char in s:
        if char in mapping:
            if not stack or stack.pop() != mapping[char]:
                return False
        else:
            stack.append(char)
    return len(stack) == 0

# 2. 表达式求值（中缀转后缀）
# 3. 函数调用栈（递归）
# 4. DFS 深度优先遍历
# 5. 消除重复字母（单调栈）
```

### 队列的经典应用
```python
# 1. BFS 广度优先遍历
from collections import deque

def bfs(graph, start):
    visited = set()
    queue = deque([start])
    visited.add(start)
    
    while queue:
        node = queue.popleft()
        for neighbor in graph[node]:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)

# 2. 滑动窗口最大值
def max_sliding_window(nums, k):
    from collections import deque
    deq = deque()  # 存储索引
    result = []
    
    for i in range(len(nums)):
        # 移除不在窗口内的元素
        while deq and deq[0] < i - k + 1:
            deq.popleft()
        
        # 保持单调递减
        while deq and nums[deq[-1]] < nums[i]:
            deq.pop()
        
        deq.append(i)
        
        # 记录结果
        if i >= k - 1:
            result.append(nums[deq[0]])
    
    return result
```

---

## 📝 经典题目

### 栈 ⭐⭐
| 题目 | 链接 |
|------|------|
| 有效的括号 | [LeetCode 20](https://leetcode.cn/problems/valid-parentheses/) |
| 最小栈 | [LeetCode 155](https://leetcode.cn/problems/min-stack/) |
| 每日温度 | [LeetCode 739](https://leetcode.cn/problems/daily-temperatures/) |
| 柱状图中最大的矩形 | [LeetCode 84](https://leetcode.cn/problems/largest-rectangle-in-histogram/) |

### 队列 ⭐⭐
| 题目 | 链接 |
|------|------|
| 用队列实现栈 | [LeetCode 225](https://leetcode.cn/problems/implement-stack-using-queues/) |
| 滑动窗口最大值 | [LeetCode 239](https://leetcode.cn/problems/sliding-window-maximum/) |
| 最近的请求次数 | [LeetCode 933](https://leetcode.cn/problems/number-of-recent-calls/) |

---

## 💡 特殊队列

### 1. 双端队列 (Deque)
```python
from collections import deque

dq = deque()
dq.appendleft(x)     # 头部插入
dq.append(x)         # 尾部插入
dq.popleft()          # 头部删除
dq.pop()              # 尾部删除
```

### 2. 优先队列 (Priority Queue)
```python
import heapq

# 最小堆
heapq.heappush(pq, (priority, item))
heapq.heappop(pq)

# 最大堆（取反）
heapq.heappush(pq, (-priority, item))
```

---

## 🔄 相互实现

### 用队列实现栈
```python
class MyStack:
    def __init__(self):
        self.q = deque()
    
    def push(self, x):
        self.q.append(x)
        # 将前面的元素重新添加到末尾
        for _ in range(len(self.q) - 1):
            self.q.append(self.q.popleft())
    
    def pop(self):
        return self.q.popleft()
    
    def top(self):
        return self.q[0]
    
    def empty(self):
        return len(self.q) == 0
```

### 用栈实现队列
```python
class MyQueue:
    def __init__(self):
        self.stack_in = []  # 入栈
        self.stack_out = []  # 出栈
    
    def push(self, x):
        self.stack_in.append(x)
    
    def pop(self):
        if not self.stack_out:
            while self.stack_in:
                self.stack_out.append(self.stack_in.pop())
        return self.stack_out.pop()
    
    def peek(self):
        if not self.stack_out:
            while self.stack_in:
                self.stack_out.append(self.stack_in.pop())
        return self.stack_out[-1]
    
    def empty(self):
        return not self.stack_in and not self.stack_out
```

---

## 🎓 面试要点

### 栈的关键点
1. **LIFO 特性** - 后进先出
2. **递归 vs 迭代** - 递归就是隐式的栈
3. **单调栈** - 解决 Next Greater Element 问题

### 队列的关键点
1. **FIFO 特性** - 先进先出
2. **BFS 必备** - 树的层序遍历、图的最短路径
3. **双端队列** - 两端都可以操作

---

> 📚 相关章节: [[数组]] | [[链表]] | [[二叉树]]
