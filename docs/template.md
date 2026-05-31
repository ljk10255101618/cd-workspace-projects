# 📚 数据结构学习助手 - 实践项目模板

> 基于评分标准的完整实现参考

---

## 🎯 项目概述

本项目是一个**数据结构学习助手**，基于「与AI共创-实践大作业评分标准」设计，实现了：
- ✅ 学习问题建模（识别学生常见错误）
- ✅ AI参与机制（多角色动态切换）
- ✅ 完整学习闭环（讲解→尝试→反馈→强化）
- ✅ 针对性错误反馈
- ✅ 可扩展的架构设计

---

## 📂 项目结构

```
project/
├── README.md              # 项目说明
├── agent.py               # 核心 Agent 实现
├── config/
│   └── llm_config.json    # 模型配置
├── prompts/
│   ├── system.md          # 系统提示词
│   └── templates.md       # 交互模板
├── models/
│   ├── state.py          # 状态定义
│   ├── error_types.py     # 错误类型定义
│   └── feedback.py        # 反馈生成器
├── loops/
│   ├── learning_loop.py   # 学习闭环
│   └── feedback_loop.py    # 反馈闭环
└── tests/
    └── test_examples.py    # 测试用例
```

---

## 1️⃣ 状态定义 (models/state.py)

```python
from enum import Enum
from dataclasses import dataclass, field
from typing import List, Optional

class ErrorType(Enum):
    """错误类型枚举"""
    CORRECTION_ERROR = "计算错"      # 思路对，执行错
    COMPREHENSION_ERROR = "理解错"   # 概念混淆
    METHOD_ERROR = "方法错"          # 方法/思路错

class AIRole(Enum):
    """AI角色枚举"""
    EXPLAINER = "讲解者"    # 讲解概念
    QUESTIONER = "提问者"  # 苏格拉底追问
    CORRECTOR = "纠错者"    # 指出错误
    PLANNER = "规划者"      # 学习规划

class UserState(Enum):
    """用户状态枚举"""
    ASKING_CONCEPT = "asking_concept"      # 询问概念
    PRACTICING = "practicing"               # 练习中
    CONFUSED = "confused"                   # 困惑
    CORRECT = "correct"                    # 正确
    ERROR = "error"                         # 错误

@dataclass
class ErrorRecord:
    """错误记录"""
    error_type: ErrorType
    question: str
    user_answer: str
    correct_answer: str
    ai_feedback: str
    user_understood: Optional[bool] = None  # 用户是否理解反馈

@dataclass
class LearningState:
    """学习状态"""
    current_topic: str = ""
    user_state: UserState = UserState.ASKING_CONCEPT
    
    # 错误追踪
    error_history: List[ErrorRecord] = field(default_factory=list)
    current_error: Optional[ErrorRecord] = None
    
    # AI角色
    current_role: AIRole = AIRole.EXPLAINER
    role_trigger: str = ""
    
    # 理解度追踪
    understanding_level: float = 1.0  # 0-1
    confusion_count: int = 0
    
    # 学习进度
    topics_covered: List[str] = field(default_factory=list)
    mastery_level: dict = field(default_factory=dict)  # topic -> mastery
```

---

## 2️⃣ 错误类型定义 (models/error_types.py)

```python
from models.state import ErrorType

class ErrorClassifier:
    """错误分类器 - 识别用户错误类型"""
    
    # 计算错关键词
    CALCULATION_KEYWORDS = [
        "算错", "粗心", "看错", "写错", 
        "加减乘除", "符号", "计算"
    ]
    
    # 理解错关键词
    COMPREHENSION_KEYWORDS = [
        "不懂", "不理解", "混淆", "搞混",
        "记不住", "分不清", "区别"
    ]
    
    # 方法错关键词
    METHOD_KEYWORDS = [
        "思路", "方法", "用什么", "怎么做",
        "怎么想", "怎么考虑"
    ]
    
    @classmethod
    def classify(cls, user_answer: str, correct_answer: str, 
                  context: str = "") -> ErrorType:
        """
        分类错误类型
        
        Args:
            user_answer: 用户答案
            correct_answer: 正确答案
            context: 上下文（问题描述）
        
        Returns:
            ErrorType: 错误类型
        """
        # 检查是否是计算错（答案接近）
        if cls._is_calculation_error(user_answer, correct_answer):
            return ErrorType.CORRECTION_ERROR
        
        # 检查是否是方法错
        if cls._contains_keywords(context, cls.METHOD_KEYWORDS):
            return ErrorType.METHOD_ERROR
        
        # 检查是否是理解错
        if cls._contains_keywords(context, cls.COMPREHENSION_KEYWORDS):
            return ErrorType.COMPREHENSION_ERROR
        
        # 默认：理解错
        return ErrorType.COMPREHENSION_ERROR
    
    @staticmethod
    def _is_calculation_error(user: str, correct: str) -> bool:
        """判断是否是计算错误（答案数值接近）"""
        try:
            # 尝试提取数值进行比较
            import re
            user_nums = re.findall(r'-?\d+\.?\d*', user)
            correct_nums = re.findall(r'-?\d+\.?\d*', correct)
            
            if user_nums and correct_nums:
                return abs(float(user_nums[0]) - float(correct_nums[0])) < 0.1
        except:
            pass
        return False
    
    @staticmethod
    def _contains_keywords(text: str, keywords: list) -> bool:
        """检查文本是否包含关键词"""
        return any(kw in text for kw in keywords)
```

---

## 3️⃣ 反馈生成器 (models/feedback.py)

```python
from models.state import ErrorType, ErrorRecord
from langchain.prompts import PromptTemplate
from langchain_openai import ChatOpenAI

class FeedbackGenerator:
    """反馈生成器 - 针对不同错误类型生成不同反馈"""
    
    def __init__(self, llm: ChatOpenAI):
        self.llm = llm
    
    def generate(self, error_record: ErrorRecord, 
                 user_context: dict) -> str:
        """
        根据错误类型生成针对性反馈
        
        Args:
            error_record: 错误记录
            user_context: 用户上下文（学习历史、偏好等）
        
        Returns:
            str: 针对性的反馈内容
        """
        feedback_prompts = {
            ErrorType.CORRECTION_ERROR: self._calc_feedback_prompt,
            ErrorType.COMPREHENSION_ERROR: self._comprehension_feedback_prompt,
            ErrorType.METHOD_ERROR: self._method_feedback_prompt,
        }
        
        prompt_fn = feedback_prompts.get(
            error_record.error_type, 
            self._comprehension_feedback_prompt
        )
        
        return self._call_llm(prompt_fn(error_record, user_context))
    
    def _calc_feedback_prompt(self, error: ErrorRecord, ctx: dict) -> str:
        """计算错误的反馈提示"""
        return f"""
你是一个耐心的数据结构老师。用户犯了一个**计算错误**，但思路基本正确。

**用户问题**: {error.question}
**用户答案**: {error.user_answer}
**正确答案**: {error.correct_answer}

请生成反馈，要求：
1. 肯定用户思路正确
2. 指出计算哪里出错了
3. 给出计算技巧提醒
4. 温和鼓励，让用户再试一次

格式：
🎯 思路正确！
📝 计算提醒：[具体指出]
💪 再试一次：[类似题目]
"""
    
    def _comprehension_feedback_prompt(self, error: ErrorRecord, ctx: dict) -> str:
        """理解错误的反馈提示"""
        return f"""
你是一个耐心的数据结构老师。用户对某个概念有**理解偏差**，需要换个角度解释。

**用户问题**: {error.question}
**用户答案**: {error.user_answer}
**正确答案**: {error.correct_answer}

请生成反馈，要求：
1. 不要直接说"你错了"
2. 从生活中的例子出发，逐步抽象到概念
3. 使用类比帮助理解
4. 最后让用户自己总结

格式：
🌰 生活中的例子：[具体例子]
📖 回到概念：[用例子解释]
❓ 验证理解：[一个问题让用户回答]
"""
    
    def _method_feedback_prompt(self, error: ErrorRecord, ctx: dict) -> str:
        """方法错误的反馈提示"""
        return f"""
你是一个耐心的数据结构老师。用户的解题**方法有问题**，需要引导到正确思路。

**用户问题**: {error.question}
**用户答案**: {error.user_answer}
**正确答案**: {error.correct_answer}

请生成反馈，要求：
1. 分析为什么当前方法不行
2. 引导思考正确的方法
3. 演示正确方法的思考步骤
4. 不要直接给答案，让用户跟着思考

格式：
🤔 为什么这个方法不行：[解释原因]
💡 正确思路：[引导步骤]
📋 让我们一起做：[示范步骤]
"""
    
    def _call_llm(self, prompt: str) -> str:
        """调用 LLM 生成反馈"""
        response = self.llm.invoke(prompt)
        return response.content
```

---

## 4️⃣ 学习闭环 (loops/learning_loop.py)

```python
from models.state import (
    LearningState, UserState, AIRole, 
    ErrorType, ErrorRecord
)
from models.error_types import ErrorClassifier
from models.feedback import FeedbackGenerator

class LearningLoop:
    """
    学习闭环 - 完整的学习流程
    
    流程: 讲解 → 尝试 → 反馈 → 强化 → 讲解（循环）
    """
    
    def __init__(self, llm, state: LearningState):
        self.llm = llm
        self.state = state
        self.feedback_gen = FeedbackGenerator(llm)
    
    def execute(self, user_input: str, user_answer: str = None) -> dict:
        """
        执行学习闭环
        
        Args:
            user_input: 用户输入（问题或回答）
            user_answer: 用户答案（如果是练习）
        
        Returns:
            dict: AI响应和状态更新
        """
        # 1. 检测用户状态
        self._detect_user_state(user_input, user_answer)
        
        # 2. 确定AI角色
        self._determine_ai_role()
        
        # 3. 生成AI响应
        response = self._generate_ai_response(user_input)
        
        # 4. 如果用户有回答，评估并生成反馈
        if user_answer:
            self._evaluate_and_feedback(user_answer)
        
        # 5. 更新状态
        self._update_state()
        
        return {
            "response": response,
            "role": self.state.current_role,
            "state": self.state,
            "feedback": self.state.current_error.ai_feedback if self.state.current_error else None
        }
    
    def _detect_user_state(self, user_input: str, user_answer: str = None):
        """检测用户状态"""
        # 检查是否是练习回答
        if user_answer:
            # 这里应该接入题库判断对错
            is_correct = self._check_answer(user_answer)
            
            if is_correct:
                self.state.user_state = UserState.CORRECT
            else:
                self.state.user_state = UserState.ERROR
                self.state.confusion_count += 1
        else:
            # 根据输入关键词判断状态
            if any(kw in user_input for kw in ["什么是", "如何理解", "解释"]):
                self.state.user_state = UserState.ASKING_CONCEPT
            elif self.state.confusion_count > 2:
                self.state.user_state = UserState.CONFUSED
            else:
                self.state.user_state = UserState.ASKING_CONCEPT
    
    def _determine_ai_role(self):
        """确定AI角色"""
        if self.state.user_state == UserState.ERROR:
            # 错误时切换为纠错者
            self.state.current_role = AIRole.CORRECTOR
            self.state.role_trigger = "检测到用户错误"
        elif self.state.user_state == UserState.CONFUSED:
            # 困惑时切换为提问者
            self.state.current_role = AIRole.QUESTIONER
            self.state.role_trigger = "用户困惑超过阈值"
        elif self.state.user_state == UserState.ASKING_CONCEPT:
            # 询问概念时为讲解者
            self.state.current_role = AIRole.EXPLAINER
            self.state.role_trigger = "用户询问概念"
        else:
            self.state.current_role = AIRole.EXPLAINER
    
    def _generate_ai_response(self, user_input: str) -> str:
        """生成AI响应"""
        role_prompts = {
            AIRole.EXPLAINER: self._explainer_prompt,
            AIRole.QUESTIONER: self._questioner_prompt,
            AIRole.CORRECTOR: self._corrector_prompt,
            AIRole.PLANNER: self._planner_prompt,
        }
        
        prompt_fn = role_prompts.get(self.state.current_role)
        return self.llm.invoke(prompt_fn(user_input))
    
    def _explainer_prompt(self, user_input: str) -> str:
        """讲解者提示"""
        return f"""
你是一个数据结构学习助手。当前角色：**讲解者**

你正在教学生学习数据结构：{self.state.current_topic}

用户问：{user_input}

请用通俗易懂的方式讲解，包含：
1. 核心概念解释
2. 生活中的类比
3. 代码示例（Python）
4. 一个简单的验证问题

要求：
- 语言生动有趣
- 避免过于学术化
- 鼓励用户提问
"""
    
    def _questioner_prompt(self, user_input: str) -> str:
        """提问者提示 - 苏格拉底式追问"""
        return f"""
你是一个数据结构学习助手。当前角色：**提问者**

用户似乎对 {self.state.current_topic} 有些困惑。

请用苏格拉底式提问法帮助用户思考：
1. 从简单的问题开始
2. 逐步引导用户自己发现答案
3. 不要直接给答案
4. 每次只问一个问题

开始吧，用一个问题引导用户思考。
"""
    
    def _corrector_prompt(self, user_input: str) -> str:
        """纠错者提示"""
        if self.state.current_error:
            return self.state.current_error.ai_feedback
        
        return """
你是一个数据结构学习助手。当前角色：**纠错者**

用户刚刚答错了一道题。

请给出温和的、针对性的反馈：
1. 不要让用户感到沮丧
2. 解释为什么答案是这样
3. 给出一个小提示让用户再试

记住：错误是学习的一部分！
"""
    
    def _planner_prompt(self, user_input: str) -> str:
        """规划者提示"""
        return f"""
你是一个数据结构学习助手。当前角色：**规划者**

用户询问学习规划。当前已学：
{', '.join(self.state.topics_covered)}

请根据用户情况给出学习建议：
1. 推荐下一个知识点
2. 解释为什么这个顺序
3. 给出具体的学习目标
"""
    
    def _evaluate_and_feedback(self, user_answer: str):
        """评估答案并生成反馈"""
        # 这里应该接入题库获取正确答案
        # 简化版：假设答错了
        correct_answer = "假设的正确答案"  # 实际应该从题库获取
        
        is_correct = self._check_answer(user_answer)
        
        if not is_correct:
            # 分类错误类型
            error_type = ErrorClassifier.classify(
                user_answer, correct_answer,
                self.state.current_topic
            )
            
            # 创建错误记录
            error_record = ErrorRecord(
                error_type=error_type,
                question=self.state.current_topic,
                user_answer=user_answer,
                correct_answer=correct_answer,
                ai_feedback=""
            )
            
            # 生成针对性反馈
            error_record.ai_feedback = self.feedback_gen.generate(
                error_record,
                {"state": self.state}
            )
            
            self.state.current_error = error_record
            self.state.error_history.append(error_record)
    
    def _check_answer(self, user_answer: str) -> bool:
        """检查答案是否正确（应该接入题库）"""
        # TODO: 接入题库系统
        return False
    
    def _update_state(self):
        """更新状态"""
        # 更新理解度
        if self.state.user_state == UserState.CORRECT:
            self.state.understanding_level = min(
                1.0, 
                self.state.understanding_level + 0.1
            )
            self.state.confusion_count = 0
        elif self.state.user_state == UserState.ERROR:
            self.state.understanding_level = max(
                0.0,
                self.state.understanding_level - 0.2
            )
```

---

## 5️⃣ Agent 主入口 (agent.py)

```python
import os
import json
from typing import Annotated
from langchain.agents import create_agent
from langchain_openai import ChatOpenAI
from langgraph.graph import MessagesState
from langgraph.graph.message import add_messages

from models.state import LearningState, AIRole
from models.error_types import ErrorClassifier
from models.feedback import FeedbackGenerator
from loops.learning_loop import LearningLoop

LLM_CONFIG = "config/llm_config.json"
MAX_MESSAGES = 40

def _windowed_messages(old, new):
    """滑动窗口: 只保留最近 MAX_MESSAGES 条消息"""
    return add_messages(old, new)[-MAX_MESSAGES:]

class AgentState(MessagesState):
    messages: Annotated[list, _windowed_messages]
    learning_state: LearningState = LearningState()

def build_agent():
    # 加载配置
    with open(LLM_CONFIG, 'r') as f:
        cfg = json.load(f)
    
    # 初始化 LLM
    api_key = os.getenv("COZE_WORKLOAD_IDENTITY_API_KEY")
    base_url = os.getenv("COZE_INTEGRATION_MODEL_BASE_URL")
    
    llm = ChatOpenAI(
        model=cfg['config'].get("model"),
        api_key=api_key,
        base_url=base_url,
        temperature=0.7,
        streaming=True,
        timeout=600,
    )
    
    # 初始化学习闭环
    learning_loop = LearningLoop(llm, LearningState())
    
    # 创建 Agent
    return create_agent(
        model=llm,
        system_prompt=cfg.get("sp"),
        tools=[],  # 可以添加额外的工具
        state_schema=AgentState,
    )

# 主循环
if __name__ == "__main__":
    agent = build_agent()
    
    print("🎓 数据结构学习助手已启动！")
    print("输入你的问题，或者输入 '退出' 结束。\n")
    
    while True:
        user_input = input("你: ")
        
        if user_input.lower() in ["退出", "exit", "quit"]:
            print("👋 再见！祝你学习愉快！")
            break
        
        # 执行学习闭环
        result = agent.invoke({"messages": [("user", user_input)]})
        
        # 输出 AI 响应
        for msg in result["messages"]:
            if hasattr(msg, "type") and msg.type == "ai":
                print(f"\n🤖 AI ({result.get('role', '讲解者').value}):")
                print(msg.content)
        
        print()
```

---

## 📋 评分自检清单

使用这个清单检查你的实现：

```markdown
### 1. 学习问题建模 (20分)
- [ ] 识别了真实的学习瓶颈
- [ ] 将问题形式化为可处理的格式
- [ ] 定义了触发条件

### 2. AI参与机制设计 (20分)
- [ ] 定义了至少2种AI角色
- [ ] 实现了角色切换逻辑
- [ ] 包含动态策略调整

### 3. 学习闭环完整性 (20分)
- [ ] 实现了讲解→尝试→反馈→强化
- [ ] 每环节都有具体代码
- [ ] 包含错误后的循环

### 4. 错误建模与反馈质量 (15分)
- [ ] 识别了计算错/理解错/方法错
- [ ] 针对不同错误给出不同反馈
- [ ] 反馈优于统一答案

### 5. 可扩展性 (10分)
- [ ] 从具体知识点抽象出模板
- [ ] 可以扩展到其他知识点

### 6. 实现质量 (10分)
- [ ] 代码可运行
- [ ] 结构清晰
- [ ] 逻辑完整

### 7. 表达与反思 (5分)
- [ ] 说明AI有效性
- [ ] 说明AI局限性
- [ ] 与传统学习对比
```

---

## 🚀 运行指南

### 1. 安装依赖

```bash
pip install langchain langchain-openai
```

### 2. 配置环境变量

```bash
export COZE_WORKLOAD_IDENTITY_API_KEY="your-api-key"
export COZE_INTEGRATION_MODEL_BASE_URL="your-base-url"
```

### 3. 运行

```bash
python agent.py
```

---

## 📚 扩展建议

1. **接入题库系统**：增加更多练习题
2. **接入记忆系统**：持久化学习进度
3. **增加可视化**：展示数据结构动画
4. **多语言支持**：支持Python/Java/C++代码示例
5. **学习分析**：生成学习报告和改进建议

---

*本模板基于「与AI共创-实践大作业评分标准」设计*
