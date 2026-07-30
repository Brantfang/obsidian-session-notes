# 笔记类型与 Frontmatter

所有新笔记都生成与主题一致的标题和文件名。Frontmatter 只保留有意义的字段；日期使用 `YYYY-MM-DD`。更新既有笔记时，保留用户自定义字段，不为套模板而重写全部属性。

## 选择顺序

1. 优先服从用户明确指定的笔记类型。
2. 用户指定主笔记及知识点并要求深入讲解时，使用知识笔记的 `deep-dive` 子类型。
3. 内容以可复用概念和解释为主时，使用知识笔记。
4. 内容以可执行步骤、前提和排错为主时，使用操作指南。
5. 内容包含选项权衡、明确结论和影响时，使用决策记录。
6. 内容跨越多个问题且重点是保留一次会话的进展和结论时，使用会话日志。
7. 两种类型同样合理且会显著影响结构时，先询问用户；否则选择最有利于长期复用的一种。

## 会话日志

适用于记录一次讨论的主题、进展、结论和后续事项。

```yaml
---
title: 笔记标题
type: session-log
status: growing
created: YYYY-MM-DD
updated: YYYY-MM-DD
topics: []
tags: []
source: ai-session
---
```

正文可以按主题组织，不必严格按消息时间线复述。没有实际后续事项时不要创建空的待办章节。

## 知识笔记

适用于解释一个相对稳定、可以被其他笔记引用的概念或主题。

```yaml
---
title: 笔记标题
type: knowledge
status: growing
created: YYYY-MM-DD
updated: YYYY-MM-DD
aliases: []
related: []
tags: []
source: ai-session
---
```

使用概念定义、原理、边界和实践等自然章节。只有内容经过充分核验且趋于稳定时才将 `status` 改为 `evergreen`。

### 深入笔记

```yaml
---
title: 笔记标题
type: knowledge
subtype: deep-dive
status: growing
created: YYYY-MM-DD
updated: YYYY-MM-DD
parent: "[[主笔记#知识点标题]]"
related: []
tags: []
source: ai-session
---
```

必须确认主笔记真实存在。无法确认知识点标题时使用 `parent: "[[主笔记]]"`，不要虚构标题。

## 操作指南

适用于安装、配置、迁移、排错或其他可重复执行的任务。

```yaml
---
title: 笔记标题
type: how-to
status: growing
created: YYYY-MM-DD
updated: YYYY-MM-DD
platforms: []
related: []
tags: []
source: ai-session
---
```

正文应说明目标、前提、步骤、验证方法和常见问题。只有实际执行或有可靠证据验证步骤后，才使用 `status: verified`。

## 决策记录

适用于记录为什么选择某个方案，以及替代方案、约束和影响。

```yaml
---
title: 笔记标题
type: decision
status: proposed
date: YYYY-MM-DD
created: YYYY-MM-DD
updated: YYYY-MM-DD
related: []
tags: []
source: ai-session
---
```

正文应覆盖背景、约束、备选方案、决策、理由和影响。只有用户或会话明确作出决定时才使用 `status: accepted`；被新决策替代时可使用 `status: superseded` 并链接替代记录。

## 更新属性

- 初次创建时令 `created` 与 `updated` 相同。
- 后续只有实质内容变化时才修改 `updated`。
- 不改变既有 `created`。
- 合并 `tags`、`aliases`、`related`、`topics` 和 `platforms`，保持语义去重。
- 不自动更改既有 `type` 或文件名；内容范围已不匹配时先询问用户。
