# #️⃣ 哈希表 (Hash Table)

> O(1) 查找的秘密武器

---

## 📖 基本概念

### 什么是哈希表？
哈希表是一种通过**哈希函数**将键映射到数组索引的数据结构，实现**快速查找、插入和删除**。

### 工作原理
```
键 (Key)     哈希函数      数组索引     值 (Value)
─────────────────────────────────────────────────
  "apple"  →  hash()  →    [2]    →    100
  "banana" →  hash()  →    [5]    →    200
     42    →  hash()  →    [0]    →    300
```

### 核心术语
- **哈希函数**: 将键转换为数组索引的函数
- **哈希冲突**: 不同键映射到相同索引
- **负载因子**: n/k (元素数/槽数)，影响性能

---

## 💻 代码实现

### 简单哈希表
```python
class HashTable:
    def __init__(self, size=100):
        self.size = size
        self.table = [None] * size
    
    def _hash(self, key):
        """哈希函数"""
        if isinstance(key, int):
            return key % self.size
        elif isinstance(key, str):
            # 简单字符串哈希
            return sum(ord(c) for c in key) % self.size
        return hash(key) % self.size
    
    def put(self, key, value):
        """插入/更新"""
        index = self._hash(key)
        self.table[index] = value
    
    def get(self, key):
        """获取"""
        index = self._hash(key)
        return self.table[index]
    
    def remove(self, key):
        """删除"""
        index = self._hash(key)
        self.table[index] = None
```

### 链地址法 (Separate Chaining)
```python
class Node:
    def __init__(self, key, value):
        self.key = key
        self.value = value
        self.next = None

class HashMap:
    def __init__(self, capacity=16):
        self.capacity = capacity
        self.size = 0
        self.buckets = [None] * capacity
    
    def _hash(self, key):
        return hash(key) % self.capacity
    
    def put(self, key, value):
        index = self._hash(key)
        head = self.buckets[index]
        
        # 查找是否已存在
        cur = head
        while cur:
            if cur.key == key:
                cur.value = value
                return
            cur = cur.next
        
        # 头插法插入新节点
        new_node = Node(key, value)
        new_node.next = head
        self.buckets[index] = new_node
        self.size += 1
        
        # 扩容检查
        if self.size > self.capacity * 0.75:
            self._resize()
    
    def get(self, key):
        index = self._hash(key)
        cur = self.buckets[index]
        
        while cur:
            if cur.key == key:
                return cur.value
            cur = cur.next
        
        return None
    
    def remove(self, key):
        index = self._hash(key)
        cur = self.buckets[index]
        prev = None
        
        while cur:
            if cur.key == key:
                if prev:
                    prev.next = cur.next
                else:
                    self.buckets[index] = cur.next
                self.size -= 1
                return True
            prev = cur
            cur = cur.next
        
        return False
    
    def _resize(self):
        old_buckets = self.buckets
        self.capacity *= 2
        self.size = 0
        self.buckets = [None] * self.capacity
        
        for bucket in old_buckets:
            cur = bucket
            while cur:
                self.put(cur.key, cur.value)
                cur = cur.next
```

---

## ⚡ 复杂度分析

| 操作 | 平均复杂度 | 最坏复杂度 |
|------|:---------:|:---------:|
| 查找 | O(1) | O(n) |
| 插入 | O(1) | O(n) |
| 删除 | O(1) | O(n) |

> 最坏情况发生在大量哈希冲突时

---

## 🎯 哈希函数设计

### 常见哈希函数
```python
# 整数哈希
def hash_int(key, size):
    return key % size

# 字符串哈希 (BKDR)
def hash_string(s, size):
    seed = 131
    hash_value = 0
    for c in s:
        hash_value = hash_value * seed + ord(c)
    return hash_value % size

# 复合键哈希
def hash_tuple(key, size):
    return hash(key) % size
```

### 避免冲突的原则
1. **均匀分布**: 哈希值应均匀分布在数组中
2. **确定性**: 相同输入总是产生相同输出
3. **高效计算**: 哈希函数本身不能太慢

---

## 🔄 冲突解决方法

### 1. 链地址法 (拉链法)
```
┌─────┐   ┌─────┐   ┌─────┐
│  0  │ → │  A  │ → │  B  │ → null
├─────┤   └─────┘   └─────┘
│  1  │ → null
├─────┤
│  2  │ → null
├─────┤
│  3  │ → │  C  │ → null
└─────┘   └─────┘
```

### 2. 开放寻址法
```
┌─────┬─────┬─────┬─────┬─────┐
│  A  │  B  │ null│  C  │  D  │
└─────┴─────┴─────┴─────┴─────┘
```

| 方法 | 探测序列 |
|------|---------|
| 线性探测 | h(k), h(k)+1, h(k)+2, ... |
| 二次探测 | h(k), h(k)+1², h(k)+2², ... |
| 双重哈希 | h₁(k) + i·h₂(k) |

---

## 📝 经典题目

### 基础应用 ⭐
| 题目 | 链接 |
|------|------|
| 两数之和 | [LeetCode 1](https://leetcode.cn/problems/two-sum/) |
| 有效的字母异位词 | [LeetCode 242](https://leetcode.cn/problems/valid-anagram/) |
| 存在重复元素 | [LeetCode 217](https://leetcode.cn/problems/contains-duplicate/) |

### 中等 ⭐⭐
| 题目 | 链接 |
|------|------|
| 四数相加 II | [LeetCode 454](https://leetcode.cn/problems/4sum-ii/) |
| 前 K 个高频元素 | [LeetCode 347](https://leetcode.cn/problems/top-k-frequent-elements/) |
| 字母异位词分组 | [LeetCode 49](https://leetcode.cn/problems/group-anagrams/) |

### 困难 ⭐⭐⭐
| 题目 | 链接 |
|------|------|
| LRU 缓存 | [LeetCode 146](https://leetcode.cn/problems/lru-cache/) |
| 滑动窗口最大值 | [LeetCode 239](https://leetcode.cn/problems/sliding-window-maximum/) |

---

## 🎯 常用模式

### 1. 计数模式
```python
# 统计每个元素出现次数
def count_elements(nums):
    counter = {}
    for num in nums:
        counter[num] = counter.get(num, 0) + 1
    return counter
```

### 2. 查找两数之和
```python
def two_sum(nums, target):
    seen = {}
    for i, num in enumerate(nums):
        complement = target - num
        if complement in seen:
            return [seen[complement], i]
        seen[num] = i
    return []
```

### 3. 前 K 高频元素
```python
import heapq
from collections import Counter

def top_k_frequent(nums, k):
    counter = Counter(nums)
    return heapq.nlargest(k, counter, key=counter.get)
```

---

## 💡 面试要点

### 哈希表 vs 其他结构

| 操作 | 数组 | 链表 | 哈希表 |
|------|:----:|:----:|:------:|
| 查找 | O(1) | O(n) | O(1) |
| 插入 | O(n) | O(1) | O(1) |
| 删除 | O(n) | O(1) | O(1) |
| 有序 | ❌ | ❌ | ❌ |

### 使用场景
✅ 需要快速查找
✅ 存在 key-value 映射关系
✅ 需要去重
✅ 统计频次

### 注意事项
1. **哈希碰撞**: 选择好的哈希函数
2. **负载因子**: 太大时扩容
3. **哈希函数**: 避免自定义对象直接 hash
4. **空间**: 哈希表需要额外空间

---

## 📊 Python dict 实现

### CPython 哈希表特性
```python
# Python dict 使用开放寻址法
# 负载因子约 2/3 时扩容
# 扩容策略: 容量 * 4, 1000 以上则容量 * 2
```

### 常用操作
```python
d = {}                    # 创建
d[key] = value           # 插入
d.get(key, default)      # 获取
key in d                 # 成员检查
d.keys()                 # 所有键
d.values()               # 所有值
d.items()                # 键值对
del d[key]               # 删除
```

---

> 📚 相关章节: [[数组]] | [[链表]] | [[栈与队列]]
