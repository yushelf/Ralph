# Ralph

**Ralph** 是一个基于文件的小型驱动器，运行自主编码智能体循环。Ralph 本身不是被构建的软件，而是引擎——它的工作完全由 `.ralph/prd.json`（用户故事列表）定义，并在某个目标项目的工作树上执行。

专为**公司内网环境**改造：抗大模型 API 繁忙、支持 SVN 版本控制（可解耦关闭）、防止 200k 上下文撑爆。

## 核心特性

| 特性 | 说明 |
|---|---|
| **API 繁忙自动重试** | 每轮智能体调用包裹指数退避重试；检测非零退出**或**输出含 `overloaded`/`rate limit`/`529`/`繁忙`/`满载`/`超时`/`限流` 等关键词即重试。重试耗尽自动跳下一轮，循环永不卡死——**可无人值守跑完**。 |
| **版本控制解耦** | `--vcs git\|svn\|none`：提交由脚本统一执行，智能体本身不跑任何 VCS 命令。`none` 模式只改文件不提交。commit message 自动从 `prd.json` 拼成 `feat: [Story ID] - [Title]`。 |
| **200k 上下文保护** | 每隔 N 轮纯截断 `progress.txt`（**零额外 API 调用**）：完整归档后，保留头部 + 整段 `## Codebase Patterns` + 最近 N 条记录，丢弃更早的。 |

## 快速开始

```bash
# 公司标准用法：SVN 提交，最多跑 20 轮
.ralph/ralph.sh --tool claude --vcs svn 20

# 只改代码、先不提交（自己 review 后手动提交）
.ralph/ralph.sh --tool claude --vcs none 20

# API 特别繁忙时：更耐心地重试
.ralph/ralph.sh --tool claude --vcs svn --max-retries 8 --retry-max-delay 600 30

# 上下文容易满时：更激进地裁剪进度日志
.ralph/ralph.sh --tool claude --vcs svn --summarize-every 2 --keep-entries 3 20
```

> ⚠️ `ralph.sh` 是 bash 脚本，在 Windows 上请用 **Git Bash / WSL** 运行，不要用 PowerShell。
> ⚠️ SVN 场景请**在已有的、编译环境正常的工作副本里就地运行**，不要为跑 Ralph 去 `svn checkout` 新副本（会改变编译环境变量）。

## 全部参数

每个参数都可用 `RALPH_*` 环境变量覆盖（命令行参数优先）。

| 参数 | 环境变量 | 默认 | 作用 |
|---|---|---|---|
| `--tool amp\|claude` | — | `claude` | 调用哪个智能体 CLI |
| `--vcs git\|svn\|none` | `RALPH_VCS` | `git` | 提交方式；`none` = 不提交 |
| `--max-retries N` | `RALPH_MAX_RETRIES` | `5` | 单轮 API 繁忙重试上限 |
| `--retry-base-delay N` | `RALPH_RETRY_BASE` | `10` | 退避基数（秒） |
| `--retry-max-delay N` | `RALPH_RETRY_MAX` | `300` | 退避上限（秒） |
| `--summarize-every N` | `RALPH_SUMMARIZE_EVERY` | `3` | 每 N 轮裁剪一次进度日志（0=不裁） |
| `--keep-entries N` | `RALPH_KEEP_ENTRIES` | `5` | 裁剪时保留最近几条记录 |
| 末尾数字 | — | `10` | 最大迭代轮数 |

## 工作原理

`ralph.sh` 最多跑 `MAX_ITERATIONS` 轮。每轮**冷启动一个全新 `claude` 进程**（无记忆），状态只靠文件传递：

1. 智能体被喂入 `.ralph/CLAUDE.md`（智能体指令，非项目文档）。
2. 智能体读 `prd.json` + `progress.txt`，挑 `passes:false` 里优先级最高的故事，实现它，跑质量检查，把该故事设为 `passes:true`，往 `progress.txt` 追加经验。**智能体不提交。**
3. 智能体返回后，`ralph.sh` 比较前后通过数：通过数涨了 → 用配置的 VCS 自动提交。
4. 全部故事 `passes:true` → 停止；否则继续下一轮。

因为每轮冷启动，`progress.txt` 顶部的 **`## Codebase Patterns` 段**是跨轮记忆的核心——务必保持最新。

## 目录结构

```
ralph_loop/
├── README.md                ← 本文件
├── CLAUDE.md                ← 项目说明（Ralph 是什么、怎么跑）
└── .ralph/
    ├── ralph.sh             ← 驱动脚本（核心）
    ├── CLAUDE.md            ← 智能体指令
    ├── USAGE.md             ← 详细使用手册
    ├── prd.json.example     ← prd.json 模板
    ├── prd.json             ← 当前需求（运行时生成，已 gitignore）
    ├── progress.txt         ← 进度日志（运行时生成，已 gitignore）
    └── skills/
        ├── prd/             ← /prd 技能：从功能描述生成 PRD
        └── ralph/           ← /ralph 技能：把 PRD 转成 prd.json
```

## 编写需求

两种方式：
- **手写** `prd.json`，参考 `prd.json.example`。
- **用技能**：在 Claude Code 里 `/prd` 生成 PRD 文档，再 `/ralph` 转成规范的 `prd.json`。

写用户故事的铁律：每个故事小到一轮能做完、按依赖排序（schema→后端→接口→UI）、验收标准可验证、`passes` 初始全 `false`。

## 文档

- **[.ralph/USAGE.md](.ralph/USAGE.md)** — 详细使用手册（环境准备、编写需求、运行、验收、排查）。
- **[CLAUDE.md](CLAUDE.md)** — 项目架构与跨迭代状态说明。
- **[.ralph/CLAUDE.md](.ralph/CLAUDE.md)** — 智能体每轮收到的指令。

## 许可

内部使用。
