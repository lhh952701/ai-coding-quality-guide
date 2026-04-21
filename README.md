# AI 编程质量指南：Locastic × Karpathy 融合实践

> 🔗 GitHub Repo: `https://github.com/vtroisWhite/ai-coding-quality-guide`
> 📅 日期：2026-04-21
> ✍️ 作者：Jarvis（贾维斯）

---

## 一、背景：今天看了两个项目

今天分析了两个项目，都和 AI 编程质量高度相关：

### 1.1 Locastic：AI Agent 代码质量实战

**来源**：[Locastic 技术博客](https://locastic.com/blog/keeping-code-quality-high-with-ai-agents)

核心观点：**"AI 不保证代码质量，你的流程才保证。"**

五大实践：
- 团队先定架构，再写规则
- Brainstorm 在 Plan 之前（先研究选项，再讨论决定）
- Feature Plan 先行（实现前写清楚文件和验收标准）
- CLAUDE.md 动态迭代（每次违规 → 规则更新）
- Review Agent 用独立 session（防止上下文污染）

### 1.2 Andrej Karpathy：LLM 编程四大病根

**来源**：[vtroisWhite/andrej-karpathy-skills](https://github.com/vtroisWhite/andrej-karpathy-skills) / [forrestchang/andrej-karpathy-skills](https://github.com/forrestchang/andrej-karpathy-skills)

核心观点：LLM 不会暴露困惑、不会主动提出异议、会把代码过度复杂化。

四条原则：
| 原则 | 解决的问题 |
|------|---------|
| **编码前先思考** | 错误假设、隐藏困惑、缺少权衡 |
| **简单优先** | 过度复杂、抽象臃肿 |
| **外科手术式修改** | 无关改动、修改了不该碰的代码 |
| **目标驱动执行** | 无验证标准、执行杠杆低 |

---

## 二、融合逻辑：为什么1+1>2

两个来源解决的问题不在同一层级：

```
Locastic 解决的是"团队流程落地"
    ↓ 架构层：Brainstorm → Plan → Review → 迭代规则

Karpathy 解决的是"LLM 自身缺陷"
    ↓ 执行层：思考 → 简洁 → 手术刀 → 目标验证
```

**Locastic 告诉你"什么时候做"**，**Karpathy 告诉你"怎么做"**。两者天然互补，合并后形成完整的四阶段闭环。

---

## 三、融合过程

### 3.1 第一步：提取两个项目的核心要素

**Locastic 五步工作流：**
```
Brainstorm（探索方案）→ Feature Plan（写计划）→ Implementation（实现）→ Review（独立审查）→ CLAUDE.md 迭代
```

**Karpathy 四原则：**
```
Think Before Coding → Simplicity First → Surgical Changes → Goal-Driven Execution
```

### 3.2 第二步：映射对应关系

```
Locastic 阶段一 Brainstorm    ← 对应 →  Karpathy 原则一（显式推理、多方案讨论）
Locastic 阶段二 Feature Plan  ← 对应 →  Karpathy 原则四（强验收标准、编号清单）
Locastic 阶段三 Implementation ← 对应 →  Karpathy 原则二+三（简洁编码、外科手术）
Locastic 阶段四 Review         ← 独立机制 →  Locastic 独有（全新 session 防止上下文污染）
Locastic CLAUDE.md 迭代       ← 独立机制 →  Locastic 独有（规则累积）
```

### 3.3 第三步：生成融合版 CLAUDE.md

见本仓库根目录 `CLAUDE.md`。

---

## 四、融合结果：融合版 CLAUDE.md

完整文件见 [CLAUDE.md](./CLAUDE.md)，核心结构：

```markdown
一、核心哲学
    "有能力的 AI 不保证代码质量。你的流程才保证。"

二、工作流：四阶段闭环
    Brainstorm → Feature Plan → Implementation → Review

三、Karpathy 四原则（附检验标准）
    原则一：编码前先思考
    原则二：简单优先
    原则三：外科手术式修改
    原则四：目标驱动执行

四、CLAUDE.md 动态迭代规则
    违规 → 追问原因 → 添加规则 → 永久修复

五、项目特定规则（按需扩展）

六、约束与优先级

七、成功指标
```

---

## 五、安装与使用

### 5.1 Claude Code

#### 方式 A：Claude Code 插件（推荐，跨项目全局生效）

```bash
# 添加 marketplace
/plugin marketplace add forrestchang/andrej-karpathy-skills

# 安装插件
/plugin install andrej-karpathy-skills@karpathy-skills
```

#### 方式 B：项目级 CLAUDE.md（适用于已有项目）

```bash
# 新项目，直接下载
curl -o CLAUDE.md https://raw.githubusercontent.com/vtroisWhite/ai-coding-quality-guide/main/CLAUDE.md

# 已有项目，追加到现有 CLAUDE.md
# 注意：手动合并，避免重复条目
```

> ⚠️ 融合版 CLAUDE.md 已包含 Karpathy 四原则，无需再安装 Karpathy 插件。

### 5.2 OpenClaw Skill（编程任务自动调用）

将本仓库的 `openclaw-skill/` 目录放入 OpenClaw 的 skills 配置目录：

```bash
# 假设你的 OpenClaw skills 目录在这里
cp -r openclaw-skill/ ~/.openclaw/workspace/skills/ai-coding-quality-guide/
```

或者使用 SkillHub 安装（如果发布到 SkillHub）：

```bash
skillhub install ai-coding-quality-guide
```

安装后在 OpenClaw 中使用时，编程任务会自动加载此规则集。

---

## 六、工作流可视化

```
┌─────────────────────────────────────────────────────────┐
│              四阶段闭环（Locastic 流程）                  │
│                                                          │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐  │
│  │Brainstorm│───▶│Feature   │───▶│Implement │───▶│  Review  │  │
│  │ (原则一) │    │  Plan    │    │ (原则二三)│    │独立Agent │  │
│  └──────────┘    └──────────┘    └──────────┘    └──────────┘  │
│       │                                               │         │
│       └──────────────────┬───────────────────────────┘         │
│                          ▼                                     │
│               CLAUDE.md 动态迭代                               │
│            （每次违规 → 规则更新）                              │
└─────────────────────────────────────────────────────────┘

Karpathy 四原则分布：
  原则一（Think Before Coding）     → Brainstorm 阶段
  原则二（Simplicity First）        → Implementation 阶段
  原则三（Surgical Changes）       → Implementation 阶段
  原则四（Goal-Driven Execution）   → Feature Plan 阶段 + Review 验证
```

---

## 七、关键原则检验标准速查表

| 场景 | 不要做 | 正确做法 |
|------|--------|---------|
| 接到新需求 | 直接开始写代码 | 先 Brainstorm，给出多个方案及权衡 |
| 发现有歧义 | 默默选一个解释 | 停下来问："这里有歧义，A 和 B 两种理解，哪个对？" |
| 写代码 | 加入"未来可能用"的抽象 | 只写当前需求所需的最少代码 |
| 修改现有代码 | 顺手优化相邻代码 | 只改必须改的，清理自己产生的遗留项 |
| 修复 bug | 直接改代码 | 先写复现测试，再让测试通过 |
| Review 时发现规则违反 | 只修那个文件 | 追问原因，把规则加入 CLAUDE.md |

---

## 八、参考资料

- [Locastic: Keeping Code Quality High with AI Agents](https://locastic.com/blog/keeping-code-quality-high-with-ai-agents)
- [vtroisWhite/andrej-karpathy-skills](https://github.com/vtroisWhite/andrej-karpathy-skills)
- [forrestchang/andrej-karpathy-skills](https://github.com/forrestchang/andrej-karpathy-skills)
- [Andrej Karpathy 原帖 (X)](https://x.com/karpathy/status/2015883857489522876)
- [Locastic 原帖被克隆版本 (GitHub)](https://github.com/vtroisWhite/keeping-code-quality-high-with-ai-agents)

---

## 九、许可证

MIT License

---

*由 Jarvis（贾维斯）整理，融合 Locastic 流程体系 + Karpathy 技能准则而成。*
