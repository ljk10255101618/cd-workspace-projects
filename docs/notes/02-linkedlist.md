# 🔗 链表 (Linked List)

> 面试必备技能，递归思维的入门

---

## 📖 基本概念

### 什么是链表？
链表是一种**物理存储单元上非连续**的数据结构，通过**指针**将零散的内存块链接在一起。

### 单链表结构
```
┌─────┬────┐    ┌─────┬────┐    ┌─────┬────┐    ┌─────┬────┐
│  10 │next│───>│  20 │next│───>│  30 │next│───>│  40 │null│
└─────┴────┘    └─────┴────┘    └─────┴────┘    └─────┴────┘
   head
```

### 双链表结构
```
null <- prev │ 10 │ next <-> prev │ 20 │ next <-> prev │ 30 │ next -> null
```

---

## 💻 代码实现

### Python 单链表
```python
class Node:
    """链表节点"""
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next

class LinkedList:
    """单链表"""
    def __init__(self):
        self.head = None
        self.size = 0
    
    def get(self, index: int) -> int:
        """获取第 index 个节点的值"""
        if index < 0 or index >= self.size:
            return -1
        cur = self.head
        for _ in range(index):
            cur = cur.next
        return cur.val
    
    def add_at_head(self, val: int) -> None:
        """在头部添加节点"""
        new_node = Node(val)
        new_node.next = self.head
        self.head = new_node
        self.size += 1
    
    def add_at_tail(self, val: int) -> None:
        """在尾部添加节点"""
        new_node = Node(val)
        if not self.head:
            self.head = new_node
        else:
            cur = self.head
            while cur.next:
                cur = cur.next
            cur.next = new_node
        self.size += 1
    
    def add_at_index(self, index: int, val: int) -> None:
        """在指定位置添加节点"""
        if index < 0 or index > self.size:
            return
        if index == 0:
            self.add_at_head(val)
            return
        
        new_node = Node(val)
        cur = self.head
        for _ in range(index - 1):
            cur = cur.next
        new_node.next = cur.next
        cur.next = new_node
        self.size += 1
    
    def delete_at_index(self, index: int) -> None:
        """删除指定位置的节点"""
        if index < 0 or index >= self.size:
            return
        if index == 0:
            self.head = self.head.next
        else:
            cur = self.head
            for _ in range(index - 1):
                cur = cur.next
            cur.next = cur.next.next
        self.size -= 1
```

---

## ⚡ 复杂度分析

| 操作 | 时间复杂度 | 说明 |
|------|:---------:|------|
| 访问 | O(n) | 需从头遍历 |
| 头部插入 | O(1) | - |
| 尾部插入 | O(n)* | 需遍历，或维护尾指针 |
| 删除头部 | O(1) | - |
| 删除尾部 | O(n) | 需遍历找到前驱 |

> *有尾指针时可优化到 O(1)

---

## 🎯 核心技巧

### 1. 虚拟头节点
```python
def remove_elements(head, val):
    """删除所有值为 val 的节点"""
    dummy = Node(0)
    dummy.next = head
    cur = dummy
    
    while cur.next:
        if cur.next.val == val:
            cur.next = cur.next.next
        else:
            cur = cur.next
    
    return dummy.next
```

### 2. 反转链表
```python
# 方法一：迭代
def reverse_list(head):
    prev = None
    cur = head
    while cur:
        next_temp = cur.next  # 保存下一个节点
        cur.next = prev       # 反转指针
        prev = cur             # 移动 prev
        cur = next_temp        # 移动 cur
    return prev

# 方法二：递归
def reverse_list_recursive(head):
    if not head or not head.next:
        return head
    new_head = reverse_list_recursive(head.next)
    head.next.next = head
    head.next = None
    return new_head
```

### 3. 快慢指针
```python
# 判断是否有环
def has_cycle(head):
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
        if slow == fast:
            return True
    return False

# 找环入口
def detect_cycle(head):
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
        if slow == fast:
            # 找到环后，从头同步走
            slow2 = head
            while slow != slow2:
                slow = slow.next
                slow2 = slow2.next
            return slow
    return None

# 找链表中点
def middle_node(head):
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
    return slow

# 找倒数第 k 个节点
def kth_to_last(head, k):
    slow = fast = head
    for _ in range(k):
        fast = fast.next
    while fast:
        slow = slow.next
        fast = fast.next
    return slow
```

### 4. 合并有序链表
```python
def merge_two_lists(l1, l2):
    dummy = Node(0)
    cur = dummy
    while l1 and l2:
        if l1.val <= l2.val:
            cur.next = l1
            l1 = l1.next
        else:
            cur.next = l2
            l2 = l2.next
        cur = cur.next
    cur.next = l1 or l2
    return dummy.next
```

---

## 📝 经典题目

### 简单 ⭐
| 题目 | 链接 |
|------|------|
| 反转链表 | [LeetCode 206](https://leetcode.cn/problems/reverse-linked-list/) |
| 合并两个有序链表 | [LeetCode 21](https://leetcode.cn/problems/merge-two-sorted-lists/) |
| 删除链表中的节点 | [LeetCode 237](https://leetcode.cn/problems/delete-node-in-a-linked-list/) |

### 中等 ⭐⭐
| 题目 | 链接 |
|------|------|
| 两数相加 | [LeetCode 2](https://leetcode.cn/problems/add-two-numbers/) |
| 环形链表 II | [LeetCode 142](https://leetcode.cn/problems/linked-list-cycle-ii/) |
| 相交链表 | [LeetCode 160](https://leetcode.cn/problems/intersection-of-two-linked-lists/) |

### 困难 ⭐⭐⭐
| 题目 | 链接 |
|------|------|
| LRU 缓存 | [LeetCode 146](https://leetcode.cn/problems/lru-cache/) |
| K 个一组翻转链表 | [LeetCode 25](https://leetcode.cn/problems/reverse-nodes-in-k-group/) |

---

## 💡 面试要点

### 链表 vs 数组

| | 链表 | 数组 |
|--|:----:|:----:|
| 内存 | 分散 | 连续 |
| 访问 | O(n) | O(1) |
| 插入/删除 | O(1)* | O(n) |
| 空间开销 | 大（存指针） | 小 |

> *O(1) 需要已知位置

### 链表思维
1. **画图** - 复杂操作先画图
2. **虚拟头节点** - 统一处理
3. **双指针** - 快慢指针多种用法
4. **递归** - 链表天然适合递归

### 常见错误
- ❌ 忘记处理空链表
- ❌ 忘记处理只有一个节点
- ❌ 指针指向错误
- ❌ 循环引用（链表死循环）

---

## 🔄 链表类型

### 1. 单链表 (Singly Linked List)
每个节点只包含数据和指向下一个节点的指针。

### 2. 双链表 (Doubly Linked List)
每个节点包含数据和两个指针（prev 和 next）。

### 3. 循环链表 (Circular Linked List)
尾节点的 next 指向头节点，形成环。

---

## 📊 应用场景

| 场景 | 使用哪种链表 |
|------|:-----------:|
| LRU 缓存 | 双向 + 哈希 |
| 哈希冲突 | 单向 |
| 约瑟夫问题 | 循环单链表 |
| 浏览器前进后退 | 双向 |

---

> 📚 相关章节: [[数组]] | [[栈与队列]] | [[二叉树]]
