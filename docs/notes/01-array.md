# 📌 数组 (Array)

> 最基础也是最重要的数据结构

---

## 📖 基本概念

### 什么是数组？
数组是由**相同类型**的元素组成的有序集合，使用**连续的内存空间**存储。

### 内存模型
```
数组: [10] [20] [30] [40] [50]
索引:  0    1    2    3    4
地址: 0x01 0x05 0x09 0x0D 0x11

特点: 每个元素占用 4 字节，连续存储
```

---

## ⚡ 复杂度分析

| 操作 | 时间复杂度 | 说明 |
|------|:---------:|------|
| 访问 | O(1) | 直接通过索引计算地址 |
| 搜索 | O(n) | 最坏情况遍历全部 |
| 插入 | O(n) | 需要移动元素 |
| 删除 | O(n) | 需要移动元素 |

---

## 💻 代码实现

### Python 实现
```python
class Array:
    """简单数组实现"""
    
    def __init__(self, capacity: int):
        self.capacity = capacity
        self.size = 0
        self.data = [None] * capacity
    
    def get(self, index: int):
        """获取指定索引的元素"""
        if 0 <= index < self.size:
            return self.data[index]
        raise IndexError("Index out of range")
    
    def set(self, index: int, value):
        """设置指定索引的元素"""
        if 0 <= index < self.size:
            self.data[index] = value
        else:
            raise IndexError("Index out of range")
    
    def append(self, value):
        """在末尾添加元素"""
        if self.size >= self.capacity:
            raise OverflowError("Array is full")
        self.data[self.size] = value
        self.size += 1
    
    def insert(self, index: int, value):
        """在指定位置插入元素"""
        if index < 0 or index > self.size:
            raise IndexError("Index out of range")
        if self.size >= self.capacity:
            raise OverflowError("Array is full")
        
        # 从后往前移动元素
        for i in range(self.size, index, -1):
            self.data[i] = self.data[i - 1]
        self.data[index] = value
        self.size += 1
    
    def delete(self, index: int):
        """删除指定位置的元素"""
        if index < 0 or index >= self.size:
            raise IndexError("Index out of range")
        
        # 从前往后移动元素
        for i in range(index, self.size - 1):
            self.data[i] = self.data[i + 1]
        self.size -= 1
    
    def __len__(self):
        return self.size
    
    def __str__(self):
        return str([self.data[i] for i in range(self.size)])
```

---

## 🎯 常用技巧

### 1. 双指针
```python
# 反转数组
def reverse(arr):
    left, right = 0, len(arr) - 1
    while left < right:
        arr[left], arr[right] = arr[right], arr[left]
        left += 1
        right -= 1
    return arr

# 删除重复项（原地）
def remove_duplicates(nums):
    if not nums:
        return 0
    slow = 0
    for fast in range(1, len(nums)):
        if nums[fast] != nums[slow]:
            slow += 1
            nums[slow] = nums[fast]
    return slow + 1
```

### 2. 二分查找
```python
def binary_search(arr, target):
    left, right = 0, len(arr) - 1
    
    while left <= right:
        mid = left + (right - left) // 2  # 防止溢出
        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            left = mid + 1
        else:
            right = mid - 1
    
    return -1
```

### 3. 二维数组遍历
```python
# 矩阵遍历 (m x n)
for i in range(m):
    for j in range(n):
        print(matrix[i][j])

# 螺旋矩阵
def spiral_order(matrix):
    if not matrix:
        return []
    
    result = []
    top, bottom, left, right = 0, len(matrix) - 1, 0, len(matrix[0]) - 1
    
    while top <= bottom and left <= right:
        # 左到右
        for j in range(left, right + 1):
            result.append(matrix[top][j])
        top += 1
        
        # 上到下
        for i in range(top, bottom + 1):
            result.append(matrix[i][right])
        right -= 1
        
        # 右到左
        if top <= bottom:
            for j in range(right, left - 1, -1):
                result.append(matrix[bottom][j])
            bottom -= 1
        
        # 下到上
        if left <= right:
            for i in range(bottom, top - 1, -1):
                result.append(matrix[i][left])
            left += 1
    
    return result
```

---

## 📝 经典题目

### 简单
| 题目 | 难度 | 链接 |
|------|:----:|------|
| 移除元素 | ⭐ | [LeetCode 27](https://leetcode.cn/problems/remove-element/) |
| 合并两个有序数组 | ⭐ | [LeetCode 88](https://leetcode.cn/problems/merge-sorted-array/) |
| 搜索插入位置 | ⭐ | [LeetCode 35](https://leetcode.cn/problems/search-insert-position/) |

### 中等
| 题目 | 难度 | 链接 |
|------|:----:|------|
| 螺旋矩阵 | ⭐⭐ | [LeetCode 54](https://leetcode.cn/problems/spiral-matrix/) |
| 旋转图像 | ⭐⭐ | [LeetCode 48](https://leetcode.cn/problems/rotate-image/) |
| 三数之和 | ⭐⭐ | [LeetCode 15](https://leetcode.cn/problems/3sum/) |

---

## 💡 面试要点

1. **数组优点**: 随机访问 O(1)，缓存友好
2. **数组缺点**: 插入删除 O(n)，大小固定
3. **技巧**: 双指针、二分查找、滑动窗口
4. **注意**: 边界条件、空数组、数组越界

---

## 📊 扩展：动态数组

### Python list 的实现
```python
# Python 的 list 是动态数组
# 初始容量 0，第一次 append 扩容到 4
# 之后每次扩容到 1.125 倍（实际是约 1.125 倍）
# 扩容策略: new_capacity = old_capacity + (old_capacity >> 3)
```

### Java ArrayList
```java
// Java ArrayList 扩容策略
// 初始容量 10
// 扩容公式: newCapacity = oldCapacity + (oldCapacity >> 1)
// 即扩容 50%
```

---

## 🆚 对比：数组 vs 链表

| 特性 | 数组 | 链表 |
|------|:----:|:----:|
| 存储方式 | 连续内存 | 分散内存 |
| 访问 | O(1) | O(n) |
| 插入/删除 | O(n) | O(1)* |
| 内存效率 | 高（无额外开销） | 低（需存指针） |
| 缓存友好性 | ✅ 好 | ❌ 差 |

> *O(1) 是在已知位置的前提下

---

> 📚 相关章节: [[链表]] | [[栈与队列]] | [[哈希表]]
