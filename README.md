# Obsidian Session Notes

`session-to-obsidian` 是一个个人风格优先、可以公开复用的 Agent Skill。它把当前 AI Agent 会话中模型实际可见的上下文整理为结构化 Obsidian 笔记，也可以根据后续对话持续完善、纠错和去重已经生成的笔记。

## 主要能力

- 自动选择会话日志、知识笔记、操作指南或决策记录。
- 根据当前上下文生成可独立阅读的正文，而不是逐条复制聊天记录。
- 将用户问题拆分、去重，并在文末生成折叠的问答摘要。
- 搜索 Vault 中已有笔记、别名和标题，建立有效的 Obsidian Wikilink。
- 通过指定路径或当前会话中的最近目标持续维护同一篇笔记。
- 根据后续对话修正旧结论，保留用户内容，并保证无新信息时不重复写入。
- 为主笔记中的知识点创建单独的 deep-dive 深入笔记。
- 必要时查询官方或一手来源核验事实，同时避免泄露私人上下文。

## 工作边界

这里的“当前会话”是用户正在使用的 AI Agent 会话，“可见上下文”是模型在当前轮次实际能够看到的信息。技能不会自行读取 Claude Code 或 Codex 的完整历史数据库、Session 文件或 Rollout 日志。

当上下文被压缩、会话结束或 Agent 重启后，技能可能无法继续识别“刚才的笔记”。此时需要重新给出笔记路径或 Wikilink。重新指定后，Agent 必须先读取磁盘上的完整笔记并以它为累计内容基准；早期对话不再可见，不代表可以删除笔记中的原有内容。只有用户明确要求删除，或当前可靠信息明确证明旧内容错误、过时或已被替代时，才能移除相应内容。

## Vault 与工作目录

建议从 Obsidian Vault 根目录启动 Claude Code、Codex 或其他 Agent。Vault 根目录通常包含 `.obsidian/` 配置目录；当当前工作目录可以唯一确认为 Vault 根目录时，Agent 可以据此定位 Vault，不需要每次询问。

以下情况必须先询问用户要使用的 Vault、保存目录或目标笔记，不得自行猜测：

- 当前工作目录不在 Vault 中，或无法确认哪个目录是 Vault 根目录。
- 当前环境可以访问多个 Vault，且用户没有明确指定其中一个。
- 用户只给出笔记名称，但存在多个同名笔记。
- 新笔记的保存目录无法从用户要求、当前目录或既有笔记结构中唯一确定。

用户明确提供的绝对路径、Vault 相对路径或 Wikilink 始终优先于工作目录推断。技能不会自动创建 Obsidian Vault。

## 依赖

本项目负责总结、写作规范、笔记类型选择、准确性检查和增量维护。Obsidian Markdown 语法与文件编辑由独立的 [`obsidian-markdown`](https://github.com/kepano/obsidian-skills/tree/main/skills/obsidian-markdown) 技能负责。

两个项目作者不同，本仓库没有复制或捆绑第三方技能。使用前需要同时安装：

- 本仓库的 `session-to-obsidian`
- `kepano/obsidian-skills` 中的 `obsidian-markdown`

## 安装

### 使用 npx skills

```sh
npx skills add https://github.com/Brantfang/obsidian-session-notes
npx skills add https://github.com/kepano/obsidian-skills
```

### Claude Code Marketplace

先安装本项目：

```text
/plugin marketplace add Brantfang/obsidian-session-notes
/plugin install obsidian-session-notes@obsidian-session-notes
```

再安装 Obsidian 技能：

```text
/plugin marketplace add kepano/obsidian-skills
/plugin install obsidian@obsidian-skills
```

安装后重新启动或重新加载 Claude Code 会话，使技能能够被发现。

### Codex 手动安装

1. 克隆本仓库。
2. 将 `skills/session-to-obsidian` 复制到 Codex 技能目录，通常是 `~/.codex/skills/session-to-obsidian`。
3. 从 `kepano/obsidian-skills` 安装 `skills/obsidian-markdown` 到同一技能目录。
4. 重新启动 Codex 会话。

## 使用示例

初次生成：

```text
使用 $session-to-obsidian，根据上述所有内容生成一篇 Obsidian 笔记，保存到我的 Vault。
```

继续完善当前会话中最近生成的笔记：

```text
使用 $session-to-obsidian，根据后续对话继续完善刚才的笔记。
```

明确指定目标：

```text
使用 $session-to-obsidian，更新 [[Obsidian/同步与备份]]，合并当前会话的新内容并修正旧结论。
```

创建深入笔记：

```text
使用 $session-to-obsidian，把当前会话整理成 [[Obsidian 基础#Vault 结构]] 的深入讲解笔记。
```

## 个性化写作风格

默认风格来自作者的个人笔记习惯，集中定义在 [`WRITING_STANDARD.md`](skills/session-to-obsidian/references/WRITING_STANDARD.md)。公开使用者可以修改这一个文件来调整：

- 正文组织与表达方式
- 问答摘要格式
- 链接密度和关联策略
- 增量更新、纠错与去重规则
- 准确性核验偏好

笔记类型及 Frontmatter 模板位于 [`NOTE_TYPES.md`](skills/session-to-obsidian/references/NOTE_TYPES.md)。建议 Fork 后修改规范文件，不要把私人 Vault 路径或敏感信息提交到公开仓库。

## 当前限制

- 不直接解析会话导出文件、内部 Session 存储或 Rollout 日志。
- 不建立持久状态数据库，因此无法保证跨会话记住最近目标。
- 上下文压缩后可能需要用户重新指定目标，但不会因此删除目标笔记中未被否定的既有内容。
- 默认一次维护一篇主笔记。
- 不自动创建 Vault、目录体系或不存在的关联笔记。
- Agent Skills 没有通用的技能依赖声明，本技能通过工作流明确要求调用 `obsidian-markdown`。

## 本地开发注意

本仓库可以放在另一个 Git 仓库目录中独立开发。此时外层仓库会把整个目录显示为未跟踪项目；不要在外层仓库中暂存它，应在本仓库目录内单独提交和推送。

## 许可证

[MIT](LICENSE) © 2026 Brantfang
