# Ralph 使用手册（公司环境版）

本手册讲**如何在公司实际使用改造后的 Ralph**：从零开始把一个需求跑成代码，无人值守、支持 SVN、抗 API 繁忙、不撑爆 200k 上下文。

---

## 0. 一句话理解 Ralph

Ralph 是一个 **自动循环脚本**：你把需求拆成一串"用户故事"写进 `prd.json`，运行 `ralph.sh`，它就反复启动大模型，每轮做完一个故事、自动提交（SVN/Git 可选），直到全部做完自动停止。**中途 API 繁忙会自动重试，不用你盯着。**

```
你写需求 → prd.json → 运行 ralph.sh → 循环：做1个故事→检查→提交 → 全部done自动停
```

---

## 1. 环境准备（一次性）

### 1.1 必备工具
- **Git Bash 或 WSL**（脚本是 bash，**不能用 PowerShell/cmd 直接跑**）。
- **`claude` 命令行工具**，且已配置好指向**公司大模型 API** 的端点和密钥（通过公司提供的环境变量，如 `ANTHROPIC_BASE_URL` / `ANTHROPIC_API_KEY` 等——具体变量名以公司文档为准）。
- **版本控制客户端**：用 SVN 就装 `svn` 命令行；用 Git 就装 `git`；都不提交则无所谓。

### 1.2 验证 claude 能连上公司 API
在项目目录里先手动跑一次，确认不报错：
```bash
echo "你好，回一个字" | claude --dangerously-skip-permissions --print
```
能正常返回文字就说明 API 通了。若这里就报"繁忙/满载"，Ralph 也会自动重试，但至少要能偶尔连通。

### 1.3 目录约定
Ralph 的引擎全在 `.ralph/` 下。**Ralph 操作的目标项目 = 运行脚本时所在的工作目录**。也就是说：

```
你的目标项目/            ← 在这里运行脚本，Ralph 在这里改代码、在这里提交
├── .ralph/            ← 把整个 .ralph 文件夹拷进来
│   ├── ralph.sh
│   ├── CLAUDE.md      ← 智能体指令（别改，除非懂）
│   ├── prd.json       ← ★你要编辑的：需求清单
│   ├── progress.txt   ← 自动生成的进度日志
│   └── ...
├── src/               ← 你的实际代码
└── ...
```

> SVN 场景：**直接用你现有的、已配置好编译环境的工作副本**，把 `.ralph/` 拷进这个工作副本根目录后运行脚本即可。**不要为了跑 Ralph 去 `svn checkout` 新副本**——公司环境下重新拉副本会改变编译环境变量，务必在原有工作副本里操作。

---

## 2. 编写需求（核心步骤）

Ralph 的效果**完全取决于 `prd.json` 写得好不好**。有两种方式生成它。

### 方式 A：手写 prd.json（快速）
参考 `.ralph/prd.json.example`，结构如下：

```json
{
  "project": "订单导出功能",
  "branchName": "ralph/order-export",
  "description": "给后台增加订单批量导出 Excel 的能力",
  "userStories": [
    {
      "id": "US-001",
      "title": "新增导出接口的数据查询层",
      "description": "作为开发，我需要一个按条件查询订单的方法，供导出使用。",
      "acceptanceCriteria": [
        "新增 queryOrdersForExport(filter) 方法",
        "支持按时间范围、状态过滤",
        "Typecheck passes"
      ],
      "priority": 1,
      "passes": false,
      "notes": ""
    },
    {
      "id": "US-002",
      "title": "新增导出 Excel 的接口",
      "description": "作为用户，我要点击按钮下载订单 Excel。",
      "acceptanceCriteria": [
        "新增 POST /api/orders/export 接口",
        "返回 xlsx 文件流",
        "Typecheck passes"
      ],
      "priority": 2,
      "passes": false,
      "notes": ""
    }
  ]
}
```

### 方式 B：用 /prd 和 /ralph 技能生成（推荐给复杂需求）
在 Claude Code 里：
1. `/prd` —— 输入功能描述，它会问你几个澄清问题，然后在 `tasks/` 生成一份 PRD 文档。
2. `/ralph` —— 把那份 PRD 转成规范的 `.ralph/prd.json`。

### 写好用户故事的 4 条铁律（决定成败）
1. **每个故事必须小到一轮能做完**（一个上下文窗口）。宁可拆多，不要贪大。一个故事 ≈ 一次提交。
2. **按依赖顺序排 `priority`**：数据结构/Schema → 后端逻辑 → 接口 → UI → 聚合统计。前面的先做。
3. **验收标准（acceptanceCriteria）必须可验证**：每个故事都写上 `"Typecheck passes"`（或你项目的检查命令）；UI 故事写上"在浏览器中验证"。
4. **`passes` 初始全为 `false`**。Ralph 只做 `false` 的，全 `true` 就停。做完的会被自动改成 `true`。

---

## 3. 运行 Ralph

在**目标项目根目录**（不是 `.ralph/` 里面）打开 Git Bash：

### 3.1 最常用命令

```bash
# 公司标准用法：SVN 提交，最多跑 20 轮
.ralph/ralph.sh --tool claude --vcs svn 20

# 只改代码、先不提交（自己 review 后手动 svn commit）
.ralph/ralph.sh --tool claude --vcs none 20

# 用 Git（默认），跑 10 轮
.ralph/ralph.sh --tool claude
```

### 3.2 全部参数速查

| 参数 | 环境变量 | 默认 | 作用 |
|---|---|---|---|
| `--tool claude` | — | `claude` | 用哪个大模型 CLI（公司用 claude） |
| `--vcs svn\|git\|none` | `RALPH_VCS` | `git` | 提交方式；**公司用 `svn`**；`none` 只改不提交 |
| `--max-retries N` | `RALPH_MAX_RETRIES` | `5` | 单轮 API 繁忙的最大重试次数 |
| `--retry-base-delay N` | `RALPH_RETRY_BASE` | `10` | 重试起始等待秒数（指数递增） |
| `--retry-max-delay N` | `RALPH_RETRY_MAX` | `300` | 重试等待上限秒数 |
| `--summarize-every N` | `RALPH_SUMMARIZE_EVERY` | `3` | 每 N 轮裁剪一次进度日志（防上下文爆）；`0`=不裁 |
| `--keep-entries N` | `RALPH_KEEP_ENTRIES` | `5` | 裁剪时保留最近几条记录 |
| 末尾的数字 | — | `10` | 最大迭代轮数 |

> **参数 vs 环境变量**：两者都设时，命令行参数优先。想固定公司配置，可在 `~/.bashrc` 里写 `export RALPH_VCS=svn`，之后就不用每次敲 `--vcs svn`。

### 3.3 针对"公司 API 特别繁忙"的推荐配置
```bash
# 更耐心地等 API：重试 8 次，最长单次等 10 分钟
.ralph/ralph.sh --tool claude --vcs svn --max-retries 8 --retry-max-delay 600 30
```

### 3.4 针对"200k 上下文容易满"的推荐配置
```bash
# 更激进地裁剪日志：每 2 轮裁一次，只留最近 3 条
.ralph/ralph.sh --tool claude --vcs svn --summarize-every 2 --keep-entries 3 20
```
被裁掉的完整日志不会丢，会存进 `.ralph/archive/`。

### 3.5 后台无人值守运行
```bash
# 挂后台跑，输出写到日志文件，关掉终端也不停
nohup .ralph/ralph.sh --tool claude --vcs svn 30 > ralph.out 2>&1 &

# 随时看进度
tail -f ralph.out
```

---

## 4. 运行时会看到什么

每轮输出类似：
```
===============================================================
  Ralph Iteration 3 of 20 (claude)
===============================================================
  API busy/overloaded (exit=1). Retry 1/5 in 10s...   ← 遇到繁忙自动退避重试
  ... (智能体实现故事的过程) ...
Progress: 3/8 stories passing                          ← 当前进度
  [svn] committed: feat: US-003 - 新增导出接口          ← 脚本自动提交
Iteration 3 complete. Continuing...
```

全部完成时：
```
Ralph completed all tasks! (8/8 stories passing)
Completed at iteration 6 of 20
```

---

## 5. 结果验收

1. **看提交历史**：
   - SVN：`svn log -l 10`，应看到一串 `feat: US-xxx - 标题`。
   - Git：`git log --oneline`。
   - `none` 模式：`svn status` / `git status` 看改动，自己 review 后手动提交。
2. **看进度日志**：`.ralph/progress.txt`
   - 顶部 `## Codebase Patterns` 段是跨轮沉淀的项目知识。
   - 下面是每个故事的实现记录与"给后续迭代的经验"。
3. **看运行日志**：`.ralph/run.log`，每行一条：迭代号、耗时、通过数、原因（`iteration`/`retry`/`api-failed`/`stuck`/`completed`）。
4. **跑项目自己的检查**：typecheck / lint / test / 手动点一遍功能，别只信"passes: true"。

---

## 6. 常见问题排查

| 现象 | 原因 & 处理 |
|---|---|
| `Invalid vcs 'xxx'` | `--vcs` 只能填 `git`/`svn`/`none`。 |
| 一直打印 `Retry x/5` 然后 `api-failed` | 公司 API 持续满载。已自动跳到下一轮，不会卡死。可调大 `--max-retries`/`--retry-max-delay`，或换低峰时段跑。 |
| `svn commit failed` 告警 | 多为"本轮无改动"或 SVN 网络/权限问题。检查 `svn status`、`svn info` 和账号权限。**不会中断循环。** |
| 连续 3 轮进度不动，提示 `stuck` | 某个故事太大或有障碍。停下来看 `progress.txt` 最新记录，手动把这个故事拆小，或在 `notes` 里补提示。 |
| 上下文还是感觉快满 | 调小 `--keep-entries`、`--summarize-every`；更根本的是**把用户故事拆得更小**。 |
| 想换一个全新功能重跑 | 改 `prd.json` 里的 `branchName`，脚本会自动把上一轮的 `prd.json`+`progress.txt` 归档到 `.ralph/archive/日期-功能名/`，并重置进度日志。 |
| 智能体自己跑去 commit 了 | 不应发生——`.ralph/CLAUDE.md` 已明确禁止。若发生，检查该文件是否被改动过。 |

---

## 7. 一次完整流程示例（SVN + 无人值守）

```bash
# 1. 进入你【已有的】工作副本（不要新拉副本，避免编译环境变量被改变）
cd /path/to/your-existing-working-copy

# 2. 把改造好的 .ralph 放进来
cp -r /path/to/.ralph .

# 3. 编辑需求（手写或用 /prd + /ralph）
vim .ralph/prd.json      # 写好 userStories，passes 全 false

# 4. 固定公司配置（可选，写一次）
echo 'export RALPH_VCS=svn' >> ~/.bashrc && source ~/.bashrc

# 5. 后台开跑，30 轮，日志落盘
nohup .ralph/ralph.sh --tool claude --max-retries 8 --retry-max-delay 600 30 \
      > ralph.out 2>&1 &

# 6. 观察
tail -f ralph.out
cat .ralph/run.log

# 7. 完成后验收
svn log -l 20
cat .ralph/progress.txt
# 跑项目测试、手动验功能
```

---

## 8. 记住这几点就够了

- **写小故事**：单轮做得完，是 Ralph 成功的第一前提。
- **`--vcs svn`** 用 SVN，**`--vcs none`** 只改不提交。
- **API 繁忙不用管**，脚本自动重试+跳轮，适合挂后台。
- **上下文靠自动裁剪**保护，故事越小越安全。
- **验收别只看 `passes:true`**，一定要跑自己项目的检查。
