---
title: omp 集成飞书 cli
published: 2026-11-30
description: 'omp 集成 lark-cli，AI 辅助使用飞书'
image: './HanZi-122361129-149599676_p0-花.png'
tags: ["omp"]
category: 'omp'
draft: false
slug: omp-config-lark-cli
---

# 飞书 CLI 接入文档：Agent 工具 + lark-cli + 配套 Skills

> 适用方案：OMP Agent（或其他支持 Bash 与 Skills 扫描的编码 Agent）+ 飞书官方 `lark-cli` + 飞书配套 Skills  
> 本文基于本次实际安装与排障过程整理。实际安装版本输出为 **25 个技能**，早期资料中的“19 个”以实际输出为准。

---

## 1. 方案概述

本方案不引入 MCP 桥接，直接让 Agent 通过 Bash 调用 `lark-cli` 操作飞书。配套 Skills 的作用是让 Agent 理解 `lark-cli` 的能力边界、命令用法和业务场景，而不是替代 CLI 本体。

**架构关系：**

```text
OMP Agent
  ├─ 执行 Bash 命令 → lark-cli → 飞书开放平台
  └─ 扫描 Skills 目录 → ~/.agents/skills/lark-* → 指导 Agent 正确使用 lark-cli
```

**适用场景：**

- 个人或团队在 Agent 对话中直接操作飞书文档、日历、消息、多维表格等。
- 快速验证飞书自动化能力，不额外维护 MCP Server。
- 后续如需更结构化的团队协作，再评估 MCP 桥接方案。

---

## 2. 前置条件

- 已安装 Node.js / npm，可执行 `npx`。
- 拥有飞书账号，并具备目标企业/应用的访问权限。
- 使用的 Agent 支持：
  - 执行 Shell / Bash 命令；
  - 扫描用户级 Skills 目录，或可配置 Skills 路径。
- 企业管理员未禁止 CLI 或相关应用凭证的使用。

---

## 3. 安装步骤

### 3.1 安装飞书 CLI

```bash
npm install -g @larksuite/cli
```

安装后验证：

```bash
lark-cli --version
```

### 3.2 安装配套 Skills

**推荐命令（本次实际验证成功）：**

```bash
npx skills add larksuite/cli -y -g
```

或：

```bash
npx -y skills add larksuite/cli -y -g
```

说明：

- `larksuite/cli` 对应仓库 `https://github.com/larksuite/cli.git`。
- `-g` 表示全局安装，技能落到 `~/.agents/skills/`。
- `-y` 表示自动确认安装。
- 实际输出显示：`Found 25 skills`、`Installing all 25 skills`、`79 agents`，并安装/链接到 Claude Code、Codex、Continue、GitHub Copilot、Hermes Agent、Junie、OpenCode、Zed 等 Agent 目录。
- 输出中 `Skipping PromptScript: no global skills directory` 属于正常跳过。

**不要直接使用以下命令：**

```bash
npx -y skills add https://open.feishu.cn --skill -y
```

本次执行报错：

```text
Error: [SKILLS_OPTION_REQUIRES_VALUE] --skill requires a skill name
```

原因是当前 `skills` CLI 要求 `--skill` 后必须跟具体技能名，`-y` 被误当作技能名。官方文档命令可能对应不同版本，团队统一使用 `larksuite/cli` 仓库方式更稳妥。

### 3.3 安装前审查建议

`-y` 会跳过确认。团队首次接入建议先不带 `-y` 执行，确认安装清单：

```bash
npx skills add larksuite/cli -g
```

确认无误后，再使用自动确认命令批量安装。

---

## 4. 安装产物与副作用

### 4.1 技能目录

全局安装后，技能源文件位于：

```text
~/.agents/skills/lark-approval
~/.agents/skills/lark-apps
~/.agents/skills/lark-attendance
~/.agents/skills/lark-base
~/.agents/skills/lark-calendar
~/.agents/skills/lark-contact
~/.agents/skills/lark-doc
~/.agents/skills/lark-drive
~/.agents/skills/lark-event
~/.agents/skills/lark-im
~/.agents/skills/lark-mail
~/.agents/skills/lark-markdown
~/.agents/skills/lark-meeting
~/.agents/skills/lark-note
~/.agents/skills/lark-okr
~/.agents/skills/lark-openapi-explorer
~/.agents/skills/lark-shared
~/.agents/skills/lark-sheets
~/.agents/skills/lark-skill-maker
~/.agents/skills/lark-slides
~/.agents/skills/lark-task
~/.agents/skills/lark-whiteboard
~/.agents/skills/lark-wiki
~/.agents/skills/lark-workflow-meeting-summary
~/.agents/skills/lark-workflow-standup-report
```

验证：

```bash
ls ~/.agents/skills/
find ~/.agents/skills -maxdepth 2 -name "SKILL.md"
```

### 4.2 符号链接机制

`skills` CLI 将源文件保存在 `~/.agents/skills`，再通过符号链接分发到部分 Agent 专属目录。实际输出中：

- universal 适配：Codex、GitHub Copilot、OpenCode、Zed、Amp 等；
- symlink 到：Claude Code、Continue、Hermes Agent、Junie。

**OMP 需要单独验证是否能扫描 `~/.agents/skills`。** 如果 OMP 未自动发现，可将其 Skills 目录配置到 `~/.agents/skills`，或将所需技能目录链接到 OMP 的扫描路径。

### 4.3 克隆仓库是否残留

不会。安装过程中 `Repository cloned` 只是临时步骤，`skills` CLI 会将仓库浅克隆到系统临时目录，复制技能文件到 `~/.agents/skills` 后，在 `finally` 逻辑中调用清理函数删除临时目录。

异常情况：如果安装进程被强制中断，临时目录可能残留，可手动清理系统临时目录中的相关克隆。正常安装无需处理。

### 4.4 安全评估结果

本次安装输出的安全评估中需重点关注：

| 技能 | 评估结果 |
| :--- | :--- |
| `lark-meeting` | Gen 标记 **Critical Risk** |
| `lark-note` | Snyk 标记 **High Risk** |
| `lark-apps` | Socket 3 alerts，Snyk Med Risk |
| 多个技能 | Snyk 标记 Med Risk |

安装完成提示明确：**技能以完整 Agent 权限运行，使用前应审查。** 建议团队：

1. 抽查 `SKILL.md` 及技能内附脚本；
2. 对 `lark-meeting`、`lark-note`、`lark-apps` 重点审查；
3. 不需要的技能可从 Agent 扫描目录移除或禁用；
4. 不要在未审查情况下让高权限 Agent 自动执行全部技能。

---

## 5. 飞书授权配置

### 5.1 初始化应用凭证

```bash
lark-cli config init --new
```

该步骤通常需要用户协助完成浏览器授权或填写应用凭证。Agent 可以启动命令，但人工需配合完成确认。注意不要将 App Secret 等凭证提交到代码仓库。

### 5.2 登录授权

```bash
lark-cli auth login --recommend
```

命令会生成授权链接。Agent 可提取链接发给用户，用户在浏览器完成飞书 OAuth 授权。这是整个流程中必须人工介入的环节。

### 5.3 验证登录状态

```bash
lark-cli auth status
```

状态正常即完成基础接入。

---

## 6. 在 OMP Agent 中使用

完成安装与授权后，在 OMP 对话中直接用自然语言下达任务，Agent 会转化为 `lark-cli` 命令执行。

**示例：**

```text
用 lark-cli 帮我创建一个飞书文档，标题是“周会纪要”，内容先写三段占位。
```

```text
查一下我今天的飞书日程，按时间排序。
```

```text
读取这个多维表格链接的字段结构，然后新增一条记录。
```

**建议：**

- 首次使用先让 Agent 执行只读操作，如查询日程、读取文档、列出群聊。
- 涉及写入、发送消息、修改多维表格时，要求 Agent 先展示将要执行的命令或变更内容，确认后再执行。
- 复杂多步骤任务可要求 Agent 分步执行并逐步验证。

---

## 7. 验收清单

- [ ] `lark-cli --version` 正常输出版本。
- [ ] `ls ~/.agents/skills/` 可见 25 个 `lark-*` 技能目录。
- [ ] `find ~/.agents/skills -maxdepth 2 -name "SKILL.md"` 能找到技能入口文件。
- [ ] OMP 能扫描到 `~/.agents/skills`，或已完成目录链接/配置。
- [ ] `lark-cli config init --new` 已完成应用凭证配置。
- [ ] `lark-cli auth login --recommend` 已完成浏览器授权。
- [ ] `lark-cli auth status` 显示已登录。
- [ ] 在 OMP 中完成一次只读飞书操作验证。
- [ ] 已完成高风险技能审查与团队安全确认。

---

## 8. 常见问题

### Q1：安装 Skills 报 `--skill requires a skill name`

使用：

```bash
npx skills add larksuite/cli -y -g
```

不要使用 `--skill -y` 这种缺少技能名的写法。

### Q2：技能装到哪里？

使用 `-g` 时安装到 `~/.agents/skills/`。不加 `-g` 时默认安装到当前项目的 `.agents/skills/`。

### Q3：OMP 没有识别技能怎么办？

先确认 OMP 是否支持扫描 `~/.agents/skills`。若不支持，将所需 `lark-*` 技能目录链接或复制到 OMP 配置的 Skills 目录。不要重复安装多份，优先使用符号链接。

### Q4：克隆的仓库会不会占空间？

不会。正常安装完成后临时克隆目录会被清理。强制中断时可能有临时残留。

### Q5：能否只安装部分技能？

可以。`--skill` 后跟具体技能名可指定安装单个技能。但本次使用 `larksuite/cli` 全量安装，实际安装了 25 个技能。团队如只需文档、日历等能力，可按需裁剪。

### Q6：是否需要 MCP 桥接？

本方案不需要。直接 Bash 调用 CLI 已可工作。若后续出现文本输出解析不稳定、复杂多步骤协作频繁出错，再评估 `lark-mcp-bridge` 等 MCP 方案。

---

## 9. 安全与合规注意事项

1. **全局安装影响面大**：`-g` 安装的技能对所有支持该目录的 Agent 会话可见，需纳入团队终端安全基线。
2. **`-y` 跳过确认**：批量安装方便但失去安装前检查机会，首次接入应人工预览。
3. **技能以完整 Agent 权限运行**：审查 `SKILL.md` 和脚本，重点关注 Critical / High Risk 技能。
4. **凭证与授权最小化**：应用凭证、OAuth 授权按最小权限原则配置，不提交敏感信息。
5. **写入操作需确认**：发消息、改文档、写多维表格等操作建议要求 Agent 先展示命令或变更摘要。
6. **企业管理员管控**：确认企业是否允许 CLI 访问、是否限制应用创建与授权范围。

---

## 10. 附：命令速查

```bash
# 安装 CLI
npm install -g @larksuite/cli

# 安装配套 Skills（全局，自动确认）
npx skills add larksuite/cli -y -g

# 预览安装（不带 -y）
npx skills add larksuite/cli -g

# 验证技能目录
ls ~/.agents/skills/
find ~/.agents/skills -maxdepth 2 -name "SKILL.md"

# 初始化应用凭证
lark-cli config init --new

# 登录授权
lark-cli auth login --recommend

# 验证登录
lark-cli auth status
```

---

**结论：** 本方案已走通“OMP Agent + lark-cli + 配套 Skills”的接入路径。核心是使用 `larksuite/cli` 仓库正确安装 Skills，完成飞书授权，并在 OMP 中验证技能扫描与 CLI 调用。团队落地前应重点完成高风险技能审查和写入操作确认机制。
