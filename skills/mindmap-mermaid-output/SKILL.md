---
name: mindmap-mermaid-output
version: 1.0.0
description: "把思维导图结构输出为 Mermaid mindmap 或 flowchart。用户说要 Mermaid、放进飞书、渲染成图、输出可复制脑图代码时使用。需要飞书同步时继续调用 lark-mermaid-doc-render。"
---

# Mindmap Mermaid Output

目标：把经过整理的导图结构变成可复制、可渲染的 Mermaid。

## 选择图形

| 情况 | Mermaid 类型 |
|---|---|
| 主题-分支-子分支 | `mindmap` |
| 层级结构图/系统形态图 | `flowchart TB` |
| 流程和回改 | `flowchart LR` 或 `flowchart TD` |
| 方法调用链 | `flowchart TD` |

## Mindmap 输出格式

````markdown
```mermaid
mindmap
  root((中心主题))
    一级分支
      二级分支
      二级分支
    一级分支
      二级分支
```
````

## 中文 Mermaid 注意

- 节点文字尽量短。
- 不要在 mindmap 节点里写长句。
- 如节点含特殊符号，优先改写为普通中文。
- 复杂系统图用 `flowchart`，不要强行用 `mindmap`。

## 飞书融合

如果用户要放进飞书：

1. 生成包含 Mermaid 的 Markdown。
2. 使用 `lark-mermaid-doc-render`。
3. 同步后检查 `board_tokens`。
4. 告诉用户飞书是否已渲染成图形/画板块。

