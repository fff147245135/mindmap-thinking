# mindmap-thinking

一组用于“先想清楚，再画思维导图”的 Codex/Agent skills。

这不是单纯把文字缩成树状列表的工具，而是把思维导图当作结构化思考方法使用：先明确中心主题，再选择基础框架，发散信息，结构化梳理，检查逻辑，最后输出为 Markdown、Mermaid mindmap/flowchart，或同步到飞书文档。

## 能解决什么问题

- 想画思维导图，但不知道中心主题和一级分支怎么定。
- 有一堆会议、课程、书籍、项目材料，需要整理成清晰结构。
- 导图看起来很满，但逻辑混乱、分支重叠、层级不清。
- 需要把项目复盘、工作汇报、读书笔记、活动方案做成可展示导图。
- 希望把 Mermaid 思维导图放进飞书，并渲染成图形/画板块。

## Skill 结构

```text
mindmap-thinking/
├── SKILL.md
├── README.md
├── skills/
│   ├── mindmap-think-before-draw/
│   │   └── SKILL.md
│   ├── mindmap-structure-check/
│   │   └── SKILL.md
│   ├── mindmap-workplace-template/
│   │   └── SKILL.md
│   └── mindmap-mermaid-output/
│       └── SKILL.md
└── shared-references/
    ├── mindmap-logic-rules.md
    └── integration-points.md
```

## 主入口

`SKILL.md` 是总入口和路由器。

触发场景：

- “帮我画思维导图”
- “这个怎么拆成思维导图”
- “做脑图”
- “梳理逻辑”
- “用思维导图思考”
- “把这本书/项目/流程做成导图”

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

## 子 Skills

### mindmap-think-before-draw

画前思考。用于用户还没想清楚导图结构时。

能力：

- 定中心主题
- 选择基础思考框架
- 发散补充信息
- 结构化收束
- 输出导图骨架

### mindmap-structure-check

结构检查。用于检查导图、提纲、系统结构、目录是否逻辑清楚。

检查原则：

- 结论优先
- 以前启后
- 归类分组
- 逻辑排序

### mindmap-workplace-template

职场模板。用于快速生成常见场景的导图骨架。

内置场景：

- 工作汇报
- 项目复盘
- 活动方案
- 会议记录
- 读书笔记
- 加薪/晋升申请

### mindmap-mermaid-output

输出层。用于把导图结构转换成 Mermaid。

支持：

- `mindmap`
- `flowchart TB`
- `flowchart LR`
- 飞书同步前的 Markdown 代码块输出

如果要同步到飞书，可以继续接入 `lark-mermaid-doc-render` skill。

## 方法来源

本项目参考了《培养你的逻辑脑：人人都需要的思维导图课》中适合工具化的思维导图方法，并将其转述为原创操作规程。

核心沉淀：

- 画前 3 步：基础框架、发散思考、结构化梳理
- 结构检查 4 原则：结论优先、以前启后、归类分组、逻辑排序
- 6 种常用归类结构：时间、比较、线性、因果、范畴、评价

本仓库不复制书中长段原文，只保留可执行的方法框架。

## 可接入场景

见 `shared-references/integration-points.md`。

当前设计可接入：

- Markdown / Mermaid 文档发布流程
- 飞书、知识库、团队文档等图文沉淀场景
- 项目复盘、工作汇报、会议协作
- 内容策划、文章结构、脚本结构等内容生产场景
- 读书笔记、课程笔记、知识整理场景

## 示例：输出 Mermaid 思维导图

````markdown
```mermaid
mindmap
  root((项目复盘))
    初始目标
    实际过程
    主要产物
    关键问题
    修正动作
    可迁移经验
    下一阶段建议
```
````

## 安装

复制整个目录到你的 Codex/Agent skills 目录：

```bash
cp -R mindmap-thinking ~/.agents/skills/
```

如果希望子 skills 也能被顶层直接触发，可以把 `skills/*` 中的子目录复制或软链接到 `~/.agents/skills/`。

## 设计原则

- 不把长文简单缩短成树状列表。
- 不为了好看牺牲逻辑。
- 不把多个分类标准混在同一层级。
- 不在中心主题不清时硬画图。
- 输出要能服务判断、表达、执行或沉淀。
