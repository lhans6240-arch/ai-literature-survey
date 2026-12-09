# 📚 AI Literature Survey Skill（半自动AI 辅助系统性文献调研领航技能）

> 用“正规数据库保查全 + AI 搞提效”替代“许愿式零散要论文”——一套覆盖率透明、零幻觉、低记忆负担的五阶段文献调研 Agent Skill。

[![Agent Skills Standard](https://img.shields.io/badge/Standard-Agent%20Skills%20(SKILL.md)-blue)](./skills/ai-literature-survey/SKILL.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Platforms](https://img.shields.io/badge/Compatible-Antigravity%20%7C%20Codex%20%7C%20WorkBuddy%20%7C%20Doubao%20%7C%20Claude%20Code%20%7C%20Cursor-purple)](#-全平台安装指南)

---

## ✨ 为什么做这个 Skill？

很多同学/研究者用 AI 查文献时常踩 3 个坑：
1. **幻觉编论文**：直接让 AI “推荐 10 篇顶刊论文”，结果作者、年份、DOI 一半是拼凑的，而且Ai很喜欢找arXiv上未发表的论文（因为是免费的），参考性一般；
2. **漏检盲区大**：全靠关键词瞎撞，写完 Related Work 才发现漏了该领域最核心的一派方法；
3. **流程记不住**：不知道布尔检索式怎么写、导出什么字段、几十篇摘要怎么筛、十几篇 PDF 怎么横向对比；
4. **Ai不一定真正了解了你想调研的问题**：由于提示词的质量差距，如果直接许愿式输入问题，AI未必真正了解你的真实问题需求，需要多轮交流让Ai真正理解问题；
5. **许愿式文献调研不能提升自我能力**：Ai许愿式调研固然很迅速，但并不代表我们真正掌握了文献索引这项技能；通过这项半自动的skill，希望大家在找到对自己真正有帮助的文献同时，也掌握整个文献调研过程。

**`ai-literature-survey`** 把成熟的科研文献综述方法封装成一个**半自动的教练式单步领航 Skill**：
- 🗣️ **先聊透再动手**：用 2～3 轮通俗对话把模糊想法翻译成《调研需求确认单》；
- 🧭 **单步领航不刷屏**：每轮只推进一步，按钮级指引，不用背流程；
- 🔍 **数据库保查全**：同时支持校内库（WoS / Scopus / ScienceDirect / CNKI）与**免校园网免费库（OpenAlex / Lens.org）**；
- 🗂️ **自动建档 + Zotero 抓取**：本地 Agent 模式下可自动创建标准文件夹，并安全只读抓取本机 Zotero 分类里的新增 PDF（不锁库、支持 Win/macOS/Linux）；
- 🛡️ **零幻觉铁律**：所有初筛和精读严格基于用户导出的真实元数据与原文 PDF，任何额外线索均强制标注核实提醒；
- 🌐 **全平台自适应**：本地 Agent（Antigravity / Codex / WorkBuddy / Claude Code / Cursor / Gemini CLI）全部支持，云端对话平台（豆包等）降级为附件交互模式。

---

## 🗺️ 五阶段领航流程

```mermaid
flowchart LR
    S0["第 0 步<br/>多轮对话对齐<br/>输出《需求确认单》<br/>自动建标准目录"]
    S1["第 1 步<br/>选库与画地图<br/>生成3条布尔检索式<br/>锁定50~200篇底数"]
    S2["第 2 步<br/>导出全量元数据<br/>逐篇摘要AI打标<br/>输出筛选漏斗与P0"]
    S3["第 3 步<br/>Zotero抓PDF/上传<br/>6维度批量精读总表<br/>3~5篇母论文大白话深拆"]
    S4["第 4 步<br/>对照确认单盲区审计<br/>Cited by向前追新<br/>查漏补缺圆满收口"]

    S0 --> S1 --> S2 --> S3 --> S4
```

本地 Agent 模式下自动创建的标准工作目录：
```text
<主题简称>_文献调研/
├── 01_检索导出/        # 放 WoS / Scopus / OpenAlex / Lens / CNKI 导出的全量元数据
├── 02_精读PDF/         # 放 P0 必读全文 PDF（支持从本机 Zotero 自动抓取）
└── 03_总结笔记/        # 自动产出 初筛结果.md 与 精读总表.md
```

---

## 🚀 全平台安装指南

本仓库遵循开放 **Agent Skills 标准（`SKILL.md`）**，一份技能同时兼容主流桌面/CLI Agent 与云端对话平台：

| 平台 | 支持方式 | 安装目录 / 导入方式 |
| :--- | :--- | :--- |
| **Antigravity (AGY)** | 原生 `SKILL.md` | 复制 `skills/ai-literature-survey/` 到 `~/.gemini/config/skills/`（全局）或项目 `.gemini/skills/` |
| **OpenAI Codex CLI** | 原生 `SKILL.md` | 复制 `skills/ai-literature-survey/` 到 `~/.agents/skills/`（全局）或项目 `.agents/skills/`，在终端输入 `/skills` 验证 |
| **腾讯 WorkBuddy** | 原生 `SKILL.md` | 复制 `skills/ai-literature-survey/` 到 `~/.workbuddy/skills/`（全局）或项目 `.workbuddy/skills/`，重启/刷新客户端即可 |
| **豆包（Doubao）** | 技能文件夹导入 / 智能体人设 | **方式一（支持技能的工作台/PC版）**：进入「技能 · 连接器 · 伙伴」→「我的技能」→「上传技能」，直接拖入 `skills/ai-literature-survey/` 文件夹；<br>**方式二（网页版/App 自建智能体）**：直接复制 [`prompts/doubao_system_prompt.md`](./prompts/doubao_system_prompt.md) 粘贴到智能体「指令/人设」中 |
| **Claude Code** | 原生 `SKILL.md` | 复制 `skills/ai-literature-survey/` 到 `~/.claude/skills/` 或项目 `.claude/skills/` |
| **Cursor / Gemini CLI** | 原生 `SKILL.md` | 复制到 `.agents/skills/` 或对应客户端的 `skills/` 目录 |

### 一键命令行安装（本地 Agent 通用）

先克隆本仓库，再按你使用的平台复制目录即可：

#### Windows (PowerShell)
```powershell
git clone https://github.com/lhans6240-arch/ai-literature-survey.git
cd ai-literature-survey

# Antigravity（全局）
Copy-Item -Recurse -Force ".\skills\ai-literature-survey" "$HOME\.gemini\config\skills\"

# Codex CLI / 通用 .agents 标准（全局）
New-Item -ItemType Directory -Force "$HOME\.agents\skills" | Out-Null
Copy-Item -Recurse -Force ".\skills\ai-literature-survey" "$HOME\.agents\skills\"

# 腾讯 WorkBuddy（全局）
New-Item -ItemType Directory -Force "$HOME\.workbuddy\skills" | Out-Null
Copy-Item -Recurse -Force ".\skills\ai-literature-survey" "$HOME\.workbuddy\skills\"

# Claude Code（全局）
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse -Force ".\skills\ai-literature-survey" "$HOME\.claude\skills\"
```

#### macOS / Linux (Bash / Zsh)
```bash
git clone https://github.com/lhans6240-arch/ai-literature-survey.git
cd ai-literature-survey

# Antigravity（全局）
mkdir -p ~/.gemini/config/skills && cp -r ./skills/ai-literature-survey ~/.gemini/config/skills/

# Codex CLI / 通用 .agents 标准（全局）
mkdir -p ~/.agents/skills && cp -r ./skills/ai-literature-survey ~/.agents/skills/

# 腾讯 WorkBuddy（全局）
mkdir -p ~/.workbuddy/skills && cp -r ./skills/ai-literature-survey ~/.workbuddy/skills/

# Claude Code（全局）
mkdir -p ~/.claude/skills && cp -r ./skills/ai-literature-survey ~/.claude/skills/
```

---

## 💬 如何触发与使用？

安装完成后，打开对应 AI 工具，直接像正常聊天一样说：
- `帮我启动文献调研流程，我想系统调研 XXX 方向的论文`
- `我要写 XXX 领域的 Related Work，带我按标准流程找一遍文献`
- `请用 ai-literature-survey skill 带我做文献调研`

随后只需跟着 AI 的 **第 0 → 第 4 步** 回答选择题、粘贴检索式、导出文件即可。

---

## 📂 仓库目录说明

```text
ai-literature-survey/
├── README.md                            # 本文档（项目介绍与全平台安装指南）
├── LICENSE                              # MIT 开源协议
├── .gitignore                           # 防止误提交本地文献 PDF 与临时文件
├── skills/
│   └── ai-literature-survey/
│       └── SKILL.md                     # 核心 Agent Skill 文件（全平台通用）
├── prompts/
│   └── doubao_system_prompt.md          # 豆包网页版/App「创建智能体」即拷即用纯提示词版
└── examples/
    ├── sample_screening.md              # 第 2 步《初筛结果与漏斗统计》脱敏示例
    └── sample_reading_summary.md        # 第 3 步《精读总表》脱敏示例
```

---

## ⚠️ 隐私与学术规范说明

1. **Zotero 安全读取**：本 Skill 仅在用户明确要求时通过复制临时副本的方式只读查询 Zotero 本地 SQLite，绝不修改或锁死原数据库。
2. **版权合规**：请勿将受版权保护的论文 PDF 上传至公开 Git 仓库（`.gitignore` 已默认忽略 `.pdf` 文件）。
3. **学术诚信**：本 Skill 旨在大幅提升检索查全率与阅读整理效率，论文正式引用前请务必核对原文出处与页码。

---

## 🤝 欢迎共建

如果你在自己学科（理工、生医、社科、经管等）跑通了更好用的数据库导出技巧或精读维度模板，欢迎提 Issue / PR 一起完善！
