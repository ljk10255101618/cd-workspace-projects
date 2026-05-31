# 📊 数据结构与算法知识全景图

> 使用 Mermaid 绘制，复制到 [Mermaid Live Editor](https://mermaid.live) 查看

---

## 🔄 思维导图

```mermaid
mindmap
  root((📚 数据结构与算法))
    1️⃣ 线性结构
      数组 Array
        连续内存
        随机访问 O(1)
        插入删除 O(n)
        分类
          一维数组
          二维数组
          动态数组
      链表 Linked List
        单向链表
        双向链表
        循环链表
        操作
          插入 O(1)
          删除 O(1)
          查找 O(n)
        应用
          LRU 缓存
          约瑟夫问题
      栈 Stack
        LIFO 后进先出
        操作
          push 入栈
          pop 出栈
          top 查看栈顶
        实现
          数组实现
          链表实现
        应用
          括号匹配
          表达式求值
          函数调用栈
          深度优先搜索
      队列 Queue
        FIFO 先进先出
        类型
          普通队列
          循环队列
          双端队列
          阻塞队列
        实现
          数组实现
          链表实现
        应用
          任务调度
          BFS 广度优先
          消息队列
    2️⃣ 非线性结构
      树 Tree
        二叉树 Binary Tree
          满二叉树
          完全二叉树
          完美二叉树
          遍历
            前序 Preorder
            中序 Inorder
            后序 Postorder
            层序 Level Order
        二叉搜索树 BST
          左小右大
          查找 O(log n)
          插入 O(log n)
          删除 O(log n)
          最坏 O(n)
        平衡二叉树 AVL
          自平衡
          旋转操作
            单旋转
            双旋转
          平衡因子
          查找 O(log n)
        红黑树 RB-Tree
          近似平衡
          5条性质
            节点非红即黑
            根节点黑色
            叶节点黑色
            红节点子黑
            路径黑节点数相同
          O(log n) 性能
        堆 Heap
          完全二叉树
          最大堆
          最小堆
          堆排序
          优先级队列
        并查集 Union-Find
          合并 union
          查找 find
          路径压缩
          按秩合并
        字典树 Trie
          前缀树
          字符串检索
          自动补全
      图 Graph
        类型
          有向图
          无向图
          加权图
          有环/无环
        表示
          邻接矩阵
          邻接表
        遍历
          DFS 深度优先
          BFS 广度优先
        最短路径
          Dijkstra
          Bellman-Ford
          Floyd-Warshall
        拓扑排序
        连通分量
    3️⃣ 哈希结构
      哈希表 Hash Table
        键值对映射
        哈希函数
        负载因子
        再哈希
      哈希冲突
        链地址法
          拉链法
          溢出链表
        开放寻址
          线性探测
          二次探测
          双重哈希
    4️⃣ 算法基础
      排序算法
        比较排序
          冒泡排序 O(n²)
          选择排序 O(n²)
          插入排序 O(n²)
          归并排序 O(n log n)
          快速排序 O(n log n)
          堆排序 O(n log n)
        非比较排序
          计数排序 O(n+k)
          桶排序 O(n+k)
          基数排序 O(nk)
      搜索算法
        线性搜索 O(n)
        二分搜索 O(log n)
        哈希搜索 O(1)
      递归与分治
        递归三要素
        分治策略
        尾递归优化
      动态规划 DP
        最优子结构
        重叠子问题
        状态转移方程
        记忆化搜索
```

---

## 🔄 关系图：数据结构复杂度对比

```mermaid
graph TB
    A[数据结构选择] --> B{查询为主?}
    B -->|是| C{实时性要求?}
    B -->|否| D{插入删除频繁?}
    
    C -->|高| E[哈希表]
    C -->|一般| F[BST/AVL]
    
    D -->|是| G{操作位置?}
    D -->|否| H[数组]
    
    G -->|头部| I[链表]
    G -->|尾部| J[栈/队列]
    G -->|任意| K[链表]
    
    E --> L[✅ O(1) 平均]
    F --> M[✅ O(log n)]
    I --> N[✅ O(1)]
    J --> O[✅ O(1)]
    H --> P[⚠️ O(n)]
```

---

## 🔄 树结构演进图

```mermaid
graph LR
    A[数组] --> B[链表]
    B --> C[二叉树]
    C --> D[BST]
    D --> E[平衡二叉树]
    E --> F[AVL]
    E --> G[红黑树]
    
    style A fill:#f9f,stroke:#333
    style B fill:#9f9,stroke:#333
    style C fill:#ff9,stroke:#333
    style D fill:#9ff,stroke:#333
    style E fill:#f9f,stroke:#333
    style F fill:#9f9,stroke:#333
    style G fill:#9f9,stroke:#333
```

---

## 🔄 学习路径图

```mermaid
flowchart TD
    Start[🚀 开始学习] --> L1[📌 数组]
    L1 --> L2[🔗 链表]
    L2 --> L3[📚 栈]
    L3 --> L4[🚶 队列]
    L4 --> L5[#️⃣ 哈希表]
    L5 --> L6[🌲 二叉树]
    L6 --> L7[🔍 BST]
    L7 --> L8[⚖️ AVL/红黑树]
    L8 --> L9[🔗 图]
    L9 --> L10[🏔️ 堆]
    L10 --> L11[🤝 并查集]
    L11 --> L12[📖 Trie]
    L12 --> End[🎉 掌握全部!]
    
    L1 -.->|掌握| P1[⭐ 练习题 10道]
    L2 -.->|掌握| P2[⭐ 练习题 10道]
    L3 -.->|掌握| P3[⭐⭐ 练习题 15道]
    L4 -.->|掌握| P4[⭐⭐ 练习题 15道]
    L5 -.->|掌握| P5[⭐⭐ 练习题 15道]
    L6 -.->|掌握| P6[⭐⭐⭐ 练习题 20道]
    L7 -.->|掌握| P7[⭐⭐⭐ 练习题 20道]
    L8 -.->|掌握| P8[⭐⭐⭐⭐ 练习题 25道]
    L9 -.->|掌握| P9[⭐⭐⭐⭐ 练习题 25道]
    L10 -.->|掌握| P10[⭐⭐⭐⭐⭐ 练习题 20道]
    L11 -.->|掌握| P11[⭐⭐⭐⭐ 练习题 15道]
    L12 -.->|掌握| P12[⭐⭐⭐⭐ 练习题 15道]
    
    style Start fill:#4CAF50,stroke:#333,color:#fff
    style End fill:#2196F3,stroke:#333,color:#fff
```

---

> 💡 **提示**: 将上方 Mermaid 代码复制到 [mermaid.live](https://mermaid.live) 即可生成可交互的思维导图！
