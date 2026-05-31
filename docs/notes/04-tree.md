# 🌲 树 (Tree)

> 层次结构的完美表达，面试重点

---

## 📖 基本概念

### 树的定义
树是由 **n (n≥0)** 个节点组成的**层次结构**，每个节点有 **0 个或多个子节点**。

### 基本术语
```
        A              ← 根节点 (Root)
       / \
      B   C            ← 父节点 / 子节点
     /|   |
    D E   F            ← 叶子节点 (无子节点)
    
层 (Level): 根为第 0 层
高度 (Height): 树中节点的最大层数 = 3
深度 (Depth): 根到该节点的路径长度
度 (Degree): 节点的子节点数量
```

### 二叉树类型
```
满二叉树 (Full):       完全二叉树 (Complete):    完美二叉树 (Perfect):
    ●                      ●                         ●
   / \                    / \                       / \
  ●   ●                  ●   ●                     /   \
 / \                      \                       ●     ●
●   ●                      ●                     / \   / \
                              ●                   ● ● ●   ●
```

---

## 💻 代码实现

### 二叉树节点
```python
class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right
```

### 二叉树遍历
```python
from typing import Optional, List

# 1. 前序遍历 (根-左-右)
def preorder(root: Optional[TreeNode]) -> List[int]:
    if not root:
        return []
    return [root.val] + preorder(root.left) + preorder(root.right)

# 2. 中序遍历 (左-根-右) - BST 时得到有序序列
def inorder(root: Optional[TreeNode]) -> List[int]:
    if not root:
        return []
    return inorder(root.left) + [root.val] + inorder(root.right)

# 3. 后序遍历 (左-右-根)
def postorder(root: Optional[TreeNode]) -> List[int]:
    if not root:
        return []
    return postorder(root.left) + postorder(root.right) + [root.val]

# 4. 层序遍历 (BFS)
from collections import deque

def level_order(root: Optional[TreeNode]) -> List[List[int]]:
    if not root:
        return []
    
    result = []
    queue = deque([root])
    
    while queue:
        level_size = len(queue)
        level = []
        
        for _ in range(level_size):
            node = queue.popleft()
            level.append(node.val)
            
            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)
        
        result.append(level)
    
    return result
```

### 迭代版本遍历
```python
# 前序遍历 (迭代)
def preorder_iterative(root):
    if not root:
        return []
    
    stack = [root]
    result = []
    
    while stack:
        node = stack.pop()
        result.append(node.val)
        
        if node.right:  # 先压右孩子
            stack.append(node.right)
        if node.left:    # 再压左孩子
            stack.append(node.left)
    
    return result

# 中序遍历 (迭代)
def inorder_iterative(root):
    stack = []
    result = []
    cur = root
    
    while cur or stack:
        while cur:
            stack.append(cur)
            cur = cur.left
        
        cur = stack.pop()
        result.append(cur.val)
        cur = cur.right
    
    return result
```

---

## ⚡ 复杂度分析

| 操作 | 时间复杂度 | 空间复杂度 |
|------|:---------:|:---------:|
| 访问 | O(n) | - |
| 搜索 | O(n) | O(h) |
| 插入 | O(n) | O(h) |
| 遍历 | O(n) | O(h) |

> h 为树的高度，最坏 O(n)，平衡 O(log n)

---

## 🎯 二叉搜索树 (BST)

### BST 定义
```python
# 左子树所有节点 < 根节点 < 右子树所有节点

class BST:
    def __init__(self):
        self.root = None
    
    def insert(self, val):
        """插入节点"""
        if not self.root:
            self.root = TreeNode(val)
            return
        
        cur = self.root
        while True:
            if val < cur.val:
                if not cur.left:
                    cur.left = TreeNode(val)
                    return
                cur = cur.left
            else:
                if not cur.right:
                    cur.right = TreeNode(val)
                    return
                cur = cur.right
    
    def search(self, val):
        """搜索节点"""
        cur = self.root
        while cur:
            if val == cur.val:
                return True
            elif val < cur.val:
                cur = cur.left
            else:
                cur = cur.right
        return False
    
    def delete(self, val):
        """删除节点"""
        parent = None
        cur = self.root
        
        # 找到要删除的节点
        while cur and cur.val != val:
            parent = cur
            if val < cur.val:
                cur = cur.left
            else:
                cur = cur.right
        
        if not cur:
            return
        
        # 情况 1 & 2: 叶子节点或只有一个子节点
        if not cur.left:
            if cur == self.root:
                self.root = cur.right
            elif cur == parent.left:
                parent.left = cur.right
            else:
                parent.right = cur.right
        elif not cur.right:
            if cur == self.root:
                self.root = cur.left
            elif cur == parent.left:
                parent.left = cur.left
            else:
                parent.right = cur.left
        else:
            # 情况 3: 有两个子节点
            # 找到右子树最小值
            successor_parent = cur
            successor = cur.right
            while successor.left:
                successor_parent = successor
                successor = successor.left
            
            cur.val = successor.val
            
            # 删除后继节点
            if successor_parent == cur:
                successor_parent.right = successor.right
            else:
                successor_parent.left = successor.right
```

---

## 📝 经典题目

### 遍历相关 ⭐⭐
| 题目 | 链接 |
|------|------|
| 二叉树的中序遍历 | [LeetCode 94](https://leetcode.cn/problems/binary-tree-inorder-traversal/) |
| 二叉树的层序遍历 | [LeetCode 102](https://leetcode.cn/problems/binary-tree-level-order-traversal/) |
| 二叉树的最大深度 | [LeetCode 104](https://leetcode.cn/problems/maximum-depth-of-binary-tree/) |
| 验证二叉搜索树 | [LeetCode 98](https://leetcode.cn/problems/validate-binary-search-tree/) |

### 路径相关 ⭐⭐⭐
| 题目 | 链接 |
|------|------|
| 二叉树的所有路径 | [LeetCode 257](https://leetcode.cn/problems/binary-tree-paths/) |
| 路径总和 | [LeetCode 112](https://leetcode.cn/problems/path-sum/) |
| 二叉树中的最大路径和 | [LeetCode 124](https://leetcode.cn/problems/binary-tree-maximum-path-sum/) |

### 构造与重构 ⭐⭐⭐
| 题目 | 链接 |
|------|------|
| 从前序与中序遍历构造二叉树 | [LeetCode 105](https://leetcode.cn/problems/construct-binary-tree-from-preorder-and-inorder-traversal/) |
| 序列化二叉树 | [LeetCode 297](https://leetcode.cn/problems/serialize-and-deserialize-binary-tree/) |

---

## 💡 面试要点

### 树的遍历顺序
```
前序 (Preorder): 根 → 左 → 右
    - 适用: 复制树、前缀表达式、树的创建

中序 (Inorder): 左 → 根 → 右
    - 适用: BST 排序、左子树处理、右子树处理

后序 (Postorder): 左 → 右 → 根
    - 适用: 删除树、后缀表达式

层序 (Level): 按层
    - 适用: 最短路径、分层打印
```

### 递归三要素
1. **返回值**: 确定返回什么
2. **终止条件**: 什么时候返回
3. **递归逻辑**: 如何分解问题

```python
# 递归模板
def traverse(node):
    if not node:  # 终止条件
        return
    
    # 前序位置
    traverse(node.left)
    # 中序位置
    traverse(node.right)
    # 后序位置
```

### 常见题型
1. **遍历型**: 四种遍历，变体
2. **分解型**: 递归返回值处理
3. **路径型**: 找路径、求路径和
4. **构造型**: 由遍历序列重构树

---

## 🌳 平衡二叉树 (AVL)

### 自平衡特性
```python
# AVL 树的平衡因子 = |左子树高度 - 右子树高度| ≤ 1

# 旋转操作
# 1. LL 型（右旋）
# 2. RR 型（左旋）
# 3. LR 型（先左旋后右旋）
# 4. RL 型（先右旋后左旋）
```

---

## 📊 树与其他结构

| 数据结构 | 时间复杂度 | 应用 |
|---------|:---------:|------|
| BST | O(log n) 平均 | 有序数据、查找 |
| AVL | O(log n) | 严格平衡、查找多 |
| 红黑树 | O(log n) | 近似平衡、插入多 |
| 堆 | O(log n) | 优先级、Top K |

---

> 📚 相关章节: [[数组]] | [[栈与队列]] | [[哈希表]] | [[图]]
