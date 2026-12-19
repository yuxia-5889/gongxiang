# Agency Agents 生态：找到并保存到本地知识库

> 采集时间：2026-12-18　｜　来源：GitHub REST API 实测 + 仓库克隆
> 本地路径：`D:\学习经验\agency-agents\`（三个仓库均已 `--depth 1` 浅克隆）
> 一句话：**当前 GitHub 上最火的 AI Agent 角色库生态**。原版 ★176,852，348+ 个专家角色，MIT 协议；中文版 ★22,825，含 64 个中国市场原创智能体，且**明确支持 WorkBuddy 一键安装**。

---

## 1. 三个项目总览（实测数据）

| 项目 | Star | Fork | Issues | 创建 | 最近推送 | 协议 | 语言 | 定位 |
|---|---|---|---|---|---|---|---|---|
| **msitarzewski/agency-agents**（原版） | **176,852** | 28,919 | 303 | 2025-10-13 | 2026-12-03 | MIT | Shell | AI 代理机构：一整套专家角色，原创 |
| **jnMetaCode/agency-agents-zh**（中文版） | 22,825 | 3,631 | 4 | 2026-03-06 | 2026-12-17 | MIT | Shell | 277 个即插即用 AI 专家，含 64 个中国市场原创 |
| **jnMetaCode/agency-orchestrator**（编排器） | 2,568 | 344 | 12 | 2026-03-21 | 2026-12-17 | Apache-2.0 | TypeScript | 一句话组建 AI 专家团队，DAG 自动协作 |

> 三个都是**原创仓库**（非 fork 关系），但中文版与编排器同属 jnMetaCode，是配套生态。
> 原版 star 数极高（17.6 万），是当前 GitHub agent 方向的头部项目之一。

---

## 2. 它们是什么

### 原版 agency-agents
"一个完整的 AI 代理机构，触手可及"——每个 agent 是一个**独立的 Markdown 角色文件**，包含该专家的**人格、工作流程、经过验证的交付物**。从前端向导到 Reddit 社区运营、从创意注入到现实核查，覆盖 22 个部门。

### 中文版 agency-agents-zh ⭐（对你最有用）
在原版基础上做了中文本地化 + 中国市场增强：
- **277 个即插即用 AI 专家角色**，覆盖工程/设计/营销/金融等 20 个部门
- **64 个中国市场原创智能体**：小红书/抖音/微信/飞书/钉钉/Qt 上位机/机械设计
- 支持 **20 种 AI 工具**（Claude Code / Cursor / Copilot / **WorkBuddy** / CodeWhale / Hermes / DeerFlow / QwenPaw 等）
- 附带 `agency-orchestrator` 编排器，一句话让多位专家按 DAG 自动协作

### 编排器 agency-orchestrator
"一句话 → 你的一人公司 AI 专家团队 → 几分钟交付完整方案"：
- 276 中文 + 184 英文 + 5 种其他语言角色
- 零代码 YAML 定义工作流，自动验收核验
- Web Studio / 桌面 / Docker 全渠道
- **15 个 LLM 供应商，其中 11 个免 key**（含 WorkBuddy 的 `codebuddy-cli` provider）

---

## 3. 部门与角色分布（本地实测统计）

| 部门 | 中文版 md 数 | 原版 md 数 | 部门 | 中文版 md 数 | 原版 md 数 |
|---|---|---|---|---|---|
| engineering 工程 | 75 | 66 | game-development 游戏 | 21 | 21 |
| marketing 营销 | 44 | 37 | strategy 战略 | 16 | 16 |
| specialized 专项 | 64 | 59 | gis 地理信息 | 13 (含) | 13 |
| security 安全 | 12 | 12 | integrations 集成 | 13 | 19 |
| design 设计 | 11 | 10 | paid-media 付费媒体 | 7 | 7 |
| finance 金融 | 9 | 5 | sales 销售 | 9 | 9 |
| company 公司 | 7 | — | academic 学术 | 7 | 6 |
| hr 人力 | 2 | — | legal 法务 | 2 | — |
| **合计** | **368 md** | **325 md** | 部门数 | 28 | 22 |

> 中文版比原版多出的主要是 specialized（64 个中国市场原创）+ hr/legal/company 等部门。

---

## 4. 中国市场原创智能体（中文版独有，重点）

README 明确列出的原创方向：
- **平台运营**：小红书、抖音、微信公众号/视频号/小程序、B站、快手、微博、知乎
- **企业协作**：飞书、钉钉集成开发
- **工业/硬件**：Qt 上位机、机械设计
- **代表角色**：
  - 小红书运营专家 / 抖音策略师 / 中国电商运营专家（淘宝/拼多多/京东）
  - 中国市场本地化策略师（抖音/小红书/微信/B站全栈）
  - 多平台发布编排官（Wechsync 一键分发到知乎/小红书/公众号）
  - 飞书集成开发工程师 / 钉钉集成开发工程师
  - 会议效率专家（飞书/钉钉/腾讯会议 + OKR 周会）
  - 提示词工程师、中国财务分析师

> 这些角色文件在 `agency-agents-zh/<部门>/` 下，带 ⭐ 标记的是原创。

---

## 5. 安装方式（含 WorkBuddy）

### 中文版一键安装（推荐）
```bash
cd D:\学习经验\agency-agents\agency-agents-zh

# 自动检测已安装的工具，一键安装
./scripts/install.sh

# 指定安装到 WorkBuddy（腾讯）⭐
./scripts/install.sh --tool workbuddy

# 其他工具
./scripts/install.sh --tool claude-code      # Claude Code
./scripts/install.sh --tool cursor           # Cursor
./scripts/install.sh --tool openclaw         # OpenClaw
```

**关键提示**：Claude Code 和 GitHub Copilot 可直接装（原生 `.md`）；**其他工具（含 WorkBuddy）需先运行 `./scripts/convert.sh` 转换格式**，再安装。

### 各工具安装位置
| 工具 | 安装位置 | 类型 |
|---|---|---|
| **WorkBuddy (腾讯)** | `~/.workbuddy/skills/` | 全局，需转换 |
| Claude Code | `~/.claude/agents/` | 全局，直接复制 |
| Cursor | `.cursor/rules/` | 项目级，需转换 |
| Copilot | 原生 | 直接复制 |
| CodeWhale (原 DeepSeek-TUI) | `~/.codewhale/skills/` | 全局，需转换 |
| Hermes Agent | `~/.hermes/skills/` | 全局，需转换 |
| DeerFlow 2.0 (字节) | `skills/custom/` | 项目级，需转换 |
| QwenPaw (阿里) | `~/.qwenpaw/skill_pool/` | 全局，需转换 |

### 手动安装（Claude Code 示例）
```bash
# 复制所有 agent 到 Claude Code 目录
cp -r <部门目录>/*.md ~/.claude/agents/

# 在某个 agent 中激活
/agent <agent-name>
```

### 编排器安装（agency-orchestrator）
- 需 Node.js（本机已装 v22.23.4）
- 支持 `provider: "codebuddy-cli"` 直接用 WorkBuddy/CodeBuddy 会员，**不额外配 key**
- 也支持 11 种免 key 方式：claude-code / copilot-cli / codex-cli / antigravity-cli / ollama 等
- 详细见 `agency-orchestrator/README.md` 的集成指南

---

## 6. 与本机架构的契合点（重点）

这批资源与之前搭的多 AI 协作体系高度契合：

1. **角色库 = 现成的"专业能力包"**：277 个专家角色可直接挂到 `multi_ai_team` 调度器上，作为各模型的角色设定（把 agent md 内容作为 system prompt 注入）。
2. **WorkBuddy 原生支持**：中文版有 `--tool workbuddy` 一键安装，装完即可在 WorkBuddy 里调用。
3. **编排器 = 更强的 DAG 协作**：`agency-orchestrator` 支持零代码 YAML 定义多 agent 工作流 + 自动验收，比手写的 `orchestrator.py` 更完整；且支持 `codebuddy-cli` provider 用本机 WorkBuddy 会员，零额外成本。
4. **免 key 路线**：编排器支持 11 种免 key provider（含本机已有的 Claude Code、WorkBuddy），契合"免费算力"思路。

> ⚠️ 注意：本次**仅下载 + 分析，未安装/启用**任何 agent 或编排器。装 277 个角色会显著增加加载负担，建议按需挑选（如只装营销/电商相关的 10-20 个）。

---

## 7. 风险与注意事项

1. **star 数极高但需自验**：原版 17.6 万星是现象级，但 agent 质量参差不齐，角色文件是 prompt 而非可执行代码，效果取决于底层模型。
2. **协议差异**：原版/中文版 MIT（可商用），编排器 **Apache-2.0**（可商用，但注意专利条款）。
3. **中国市场原创角色**：来自第三方中文版（jnMetaCode），非原版官方，平台规则类内容需自行核实时效性。
4. **编排器 gemini-cli provider 已停服**：README 明确 Google 2026-06-18 停掉 Gemini CLI，仅企业版可用，改用 Antigravity CLI。
5. **安全**：agent 文件是 markdown prompt，安装前扫一眼内容；第三方市场下载的 agent 可能有提示词注入风险。

---

## 8. 采集方法（可复用）

```powershell
$headers = @{ 'User-Agent'='WorkBuddy-Research'; 'Accept'='application/vnd.github+json' }
# 搜索
Invoke-RestMethod -Uri ('https://api.github.com/search/repositories?q=' + [uri]::EscapeDataString('agency agent') + '&sort=stars&order=desc&per_page=8') -Headers $headers
# 详情（含 star/fork/issues/created/pushed/license/fork关系）
Invoke-RestMethod -Uri 'https://api.github.com/repos/owner/repo' -Headers $headers
# 克隆
& 'C:\Program Files\Git\cmd\git.exe' clone --depth 1 https://github.com/owner/repo <目标路径>
```

> 本机经验：PowerShell 里 clone 时用 `| Out-Null` 屏蔽 git 进度输出，可避免中文路径乱码误报和 stderr 报错干扰。
