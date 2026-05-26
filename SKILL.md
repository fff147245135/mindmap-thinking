---
name: mindmap-thinking
version: 1.0.0
description: "思维导图方法主入口。基于《培养你的逻辑脑：人人都需要的思维导图课》的可迁移方法，把用户的想法、会议、书籍、项目、系统、课程或汇报内容转成逻辑清晰的思维导图。用户说“帮我画思维导图”“这个怎么拆成思维导图”“做脑图”“梳理逻辑”“用思维导图思考”“把这本书/项目/流程做成导图”时使用，并按需要路由到子 skills。"
metadata:
  source_reference: "《培养你的逻辑脑：人人都需要的思维导图课》方法框架，已转述为原创操作规程，不复制书中长段原文。"
---

# Mindmap Thinking

这是思维导图方法的主入口，设计思路参考 `cheat-on-content`：

```text
主 skill = 总协议 + 路由器
子 skill = 具体动作
shared references = 共用判断标准
```

本 skill 的核心不是“把文字排成树”，而是帮助用户先想清楚，再画出来。

## 核心方法

思维导图用于职场/项目/内容生产时，重点不是记忆，而是思考、整理、表达和执行。

默认工作流：

```text
明确中心主题
  -> 选择基础思考框架
  -> 发散补充信息
  -> 结构化梳理
  -> 检查逻辑
  -> 输出导图
  -> 如需汇报，转成 Mermaid/飞书图形块
```

## 路由表

| 用户说 | 调用 |
|---|---|
| “帮我想怎么画这个思维导图” / “先帮我梳理思路” | `mindmap-think-before-draw` |
| “这个导图逻辑乱不乱” / “帮我检查结构” | `mindmap-structure-check` |
| “年终总结/工作汇报/活动方案/会议记录/读书笔记怎么画” | `mindmap-workplace-template` |
| “输出 Mermaid” / “放进飞书” / “飞书里显示思维导图” | `mindmap-mermaid-output`，必要时再用 `lark-mermaid-doc-render` |

## 子 skills

- `skills/mindmap-think-before-draw/SKILL.md`
- `skills/mindmap-structure-check/SKILL.md`
- `skills/mindmap-workplace-template/SKILL.md`
- `skills/mindmap-mermaid-output/SKILL.md`

## 共享参考

- `shared-references/mindmap-logic-rules.md`：画前 3 步、结构检查 4 原则、6 种常用归类结构。
- `shared-references/integration-points.md`：与飞书 Mermaid、短剧多 Agent、IP 自媒体、cheat-on-content 的融合方式。

Codex 中如果子 skill 已被安装为顶层 skill，也可以直接触发同名 skill。

## 输出原则

默认输出三部分：

```text
1. 思考骨架：中心主题、一层分支、二层分支
2. 逻辑说明：为什么这样分、每个分支承担什么功能
3. 可视化版本：Markdown 层级或 Mermaid mindmap
```

如果用户要放到飞书，输出 Mermaid fenced block，并调用/提示 `lark-mermaid-doc-render` 的飞书同步流程。

## 不做什么

- 不把长文简单缩短成树状列表。
- 不为了好看而牺牲逻辑。
- 不把多个分类标准混在同一层级。
- 不在没有中心主题时硬画图。
- 不复制书中大段原文；只使用已转述的方法框架。
