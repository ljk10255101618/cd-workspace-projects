# 📚 数据结构与算法可视化学习库

> 精心整理的数据结构与算法学习资料，通过多种可视化形式帮助你掌握核心概念

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/ljk10255101618/cd-workspace-projects/pulls)

---

## 🎯 快速导航

| 📊 思维导图 | 🖥️ 交互式网页 | 📖 知识笔记 | 🛤️ 学习路线 |
|:--------:|:--------:|:--------:|:--------:|
| [知识全景图](./docs/mindmap.md) | [可视化学习平台](./docs/interactive/index.html) | [按板块学习](./docs/notes/) | [学习路线图](./docs/roadmap.md) |

---

## 📂 知识体系总览

```
📚 数据结构与算法
│
├── 1️⃣ 线性结构
│   ├── 📌 数组 (Array) - 连续内存，快速访问
│   ├── 🔗 链表 (Linked List) - 动态大小，插入高效
│   ├── 📚 栈 (Stack) - LIFO，后进先出
│   └── 🚶 队列 (Queue) - FIFO，先进先出
│
├── 2️⃣ 非线性结构
│   ├── 🌲 树 (Tree)
│   │   ├── 🌳 二叉树 - 每个节点最多两个子节点
│   │   ├── 🔍 二叉搜索树 (BST) - 左小右大
│   │   ├── ⚖️ 平衡二叉树 (AVL) - 自动平衡
│   │   └── 🔴 红黑树 - 近似平衡，性能稳定
│   │
│   └── 🔗 图 (Graph)
│       ├── 有向图 & 无向图
│       ├── 加权图
│       └── DFS & BFS 遍历
│
├── 3️⃣ 哈希结构
│   ├── #️⃣ 哈希表 (Hash Table) - O(1) 查找
│   ├── 🔄 哈希冲突处理
│   │   ├── 链地址法
│   │   └── 开放寻址法
│   └── 🎯 哈希函数设计
│
└── 4️⃣ 高级结构
    ├── 🏔️ 堆 (Heap) - 优先级队列
    │   ├── 最大堆
    │   └── 最小堆
    │
    ├── 🤝 并查集 (Union-Find) - 集合合并与查询
    │
    └── 📖 字典树 (Trie) - 字符串检索
```

---

## 🚀 开始学习

### 🐣 初学者路线
```
数组 → 链表 → 栈 → 队列 → 哈希表 → 二叉树 → 图
```

### ⚡ 推荐学习顺序

| 阶段 | 内容 | 难度 | 建议时间 |
|:---:|------|:----:|:-------:|
| 1 | 数组、链表 | ⭐ | 3天 |
| 2 | 栈、队列 | ⭐⭐ | 3天 |
| 3 | 哈希表 | ⭐⭐ | 2天 |
| 4 | 二叉树 | ⭐⭐⭐ | 5天 |
| 5 | 图 | ⭐⭐⭐⭐ | 5天 |
| 6 | 高级结构 | ⭐⭐⭐⭐⭐ | 7天 |

---

## 🛠️ 使用指南

### 📱 在 Obsidian 中使用
1. 克隆本仓库到本地
2. 用 Obsidian 打开 `docs/notes/` 目录
3. 安装 "Excalidraw" 插件查看手绘图表
4. 安装 "Mermaid" 插件查看流程图

### 🌐 查看交互式网页
1. 直接打开 `docs/interactive/index.html`
2. 或部署到 GitHub Pages

### 📊 查看思维导图
1. 打开 `docs/mindmap.md`
2. 复制代码到 [Mermaid Live Editor](https://mermaid.live)
3. 或在 VS Code 中安装 Mermaid 插件预览

---

## 📈 算法复杂度速查表

| 数据结构 | 查找 | 插入 | 删除 | 备注 |
|---------|:----:|:----:|:----:|------|
| 数组 | O(1) | O(n) | O(n) | 头部插入 O(n) |
| 链表 | O(n) | O(1) | O(n) | 已定位时 O(1) |
| 栈 | O(n) | O(1) | O(1) | 栈顶操作 |
| 队列 | O(n) | O(1) | O(1) | 队首/队尾 |
| 哈希表 | O(1) | O(1) | O(1) | 平均，最坏 O(n) |
| BST | O(log n) | O(log n) | O(log n) | 平均，最坏 O(n) |
| AVL | O(log n) | O(log n) | O(log n) | 严格平衡 |
| 堆 | O(n) | O(log n) | O(log n) | 查找最值 O(1) |

---

## 🤝 贡献指南

欢迎提交 Issue 和 Pull Request！

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 创建 Pull Request

---

## 📜 许可证

本项目采用 MIT 许可证 - 详见 [LICENSE](LICENSE) 文件

---

## 🙏 致谢

- 学习助手 Agent 基于 [Coze Coding](https://www.coze.cn) 构建
- 可视化图表使用 [Mermaid](https://mermaid.js.org/) 绘制
- 学习路线参考 LeetCode、Algorithm Visualizer

---

<p align="center">
  <strong>💡 学习愉快！如果对你有帮助，请给个 ⭐</strong>
</p>
