# GitHub 开源项目补充：跨境电商 × AI 漫剧/真人剧

> 数据来源：GitHub REST API 实测拉取（`/search/repositories`、`/repos/{owner}/{repo}`）。
> 采集时间：**2026-12-18**。star 数、fork 数、最近推送、issue 数、license、归档状态均为当时真实值。
> star 数会随时间变化，选型前建议到项目主页再核一次。
> 配套文件：`AI_Agent推荐_跨境电商与AI短剧.md`（商业工具）、`Agent对比表_收费与口碑.md`（收费/口碑）。
> 本文件补的是**开源免费**维度——这些项目多数可自部署、无订阅费，是商业工具的平替或补充。

---

## 0. 一句话结论

GitHub 上有三个 **万星级** 项目，正好覆盖译配、短剧、字幕三大刚需：
- **VideoLingo**（★19.7k）Netflix 级字幕翻译 + 配音，出海译配首选
- **火宝短剧 huobao-drama**（★18.5k）一句话生成完整短剧，中文场景最活跃
- **OpenCreator**（★15.1k，原 KrillinAI）120+ 语言视频翻译配音

跨境电商方向最值得关注的是 **Skill 格式**项目（★1.6k–1.8k，MIT）——它们不是独立软件，而是给 AI Agent 装能力的技能包，**能直接装进 WorkBuddy / Claude Code / Cursor**，和本机多 AI 协作架构天然契合。

---

## 1. 出海译配 / 字幕配音（最成熟的开源赛道）

| 项目 | Star | Fork | 最近推送 | License | 归档 | 能力 | 部署 |
|---|---|---|---|---|---|---|---|
| **Huanshere/VideoLingo** | 19,691 | 2,179 | 2026-12-17 | Apache-2.0 | 否 | Netflix 级字幕切分/翻译/对齐/配音，一键全流程 | 本地/云，Python |
| **krillinai/OpenCreator** | 15,133 | 1,737 | 2026-12-15 | Apache-2.0 | 否 | 120+ 语言视频翻译与配音，原 KrillinAI | 本地，TypeScript |
| **buxuku/SmartSub** | 6,367 | 523 | 2026-12-10 | MIT | 否 | 视频转字幕/翻译/AI配音/声音克隆/烧录，离线 Whisper/FunASR | 桌面工具，全平台 GPU |
| **liuzhao1225/YouDub-Desktop** | 6,014 | 648 | — | Apache-2.0 | — | YouTube/B站视频本地化配音，语音识别+克隆 | 桌面，TypeScript |
| **JimLiu/baocut** | 1,997 | 213 | — | NOASSERTION* | — | AI 视频 agent，可编辑时间轴：转写/字幕/翻译/配音 | 桌面，TypeScript |
| **ThioJoe/Auto-Synced-Translated-Dubs** | 1,756 | 170 | — | AGPL-3.0 | — | 按字幕文件自动翻译 + AI 配音同步 | 本地，Python |

**选型建议：**
- 要**最完整、最活跃**→ VideoLingo（几乎每天更新，issue 30 个说明社区活跃但不失控）
- 要**多语种（100+）**→ OpenCreator
- 要**离线 + 声音克隆 + 桌面 GUI 小白友好**→ SmartSub
- ⚠️ AGPL-3.0（ThioJoe 那个）有传染性，商用二次开发要注意；NOASSERTION 表示 license 声明不规范，商用前看清仓库 LICENSE 文件。

> VideoLingo 生态还有衍生分支：`aidayang/VideoLingo-OneClick`（★106，免安装一键整合包）、`licorxj/VideoLingoFlow`（本地优先节点式工作台，支持多人协同）、`lost0427/NeoVideoLingo`（多用户认证 + 升级转录/分离模型）。想要免折腾可看 OneClick。

---

## 2. AI 短剧 / 漫剧生成（中文项目最活跃）

| 项目 | Star | Fork | 最近推送 | License | 归档 | 能力 | 语言 |
|---|---|---|---|---|---|---|---|
| **chatfire-AI/huobao-drama**（火宝短剧） | 18,518 | 3,444 | 2026-12-18 | NOASSERTION* | 否 | 一句话生成完整短剧，剧本→成片全自动化，一站式 | TypeScript |
| **LingyiChen-AI/AIComicBuilder** | 2,021 | 338 | 2026-04-27 | Apache-2.0 | 否 | 剧本转全动画漫画视频（AI 漫剧生成） | TypeScript |
| **Anil-matcha/Open-AI-Micro-Drama-Generator** | 623 | 128 | — | NONE | — | 创意→完整短剧视频，开源微短剧生成 | Python |
| **yubowen123/AIYOU** | 141 | 51 | — | NOASSERTION* | — | AI 短剧平台，36 天 VibeCoding 搭建，概念→剧本→分镜→成片 | TypeScript |
| **bestaidrama/awesome-ai-drama-generators** | 100 | 19 | — | NONE | — | 精选清单：剧本/小说转剧集的工具目录 | 清单 |
| **cleversnail/AI-Comic-Video-Generator** | 25 | 4 | — | NONE | — | AI 漫剧平台：剧情→分镜→生图→生视频，各环节可自定义模型 API Key | TypeScript |

**选型建议：**
- **火宝短剧**是这条赛道绝对头部（★18.5k、fork 3.4k、当天还在更新），中文短剧场景首选，先看它的部署文档和模型配置要求。
- **AIComicBuilder** 适合漫剧方向，但注意最近推送是 4 月（2026-04-27），维护活跃度一般，fork 前先确认能跑通。
- 绝大多数项目 license 是 NOASSERTION / NONE——**个人学习/自用没问题，商用前必须逐个核对 LICENSE**，避免踩授权坑。
- 这些开源项目通常**不自带模型**，需要你自己配 API Key（即梦/可灵/Seedance 等），等于"免费框架 + 按量付费模型"，比商业平台的一站式收费便宜，但要自己折腾。

---

## 3. 跨境电商运营（Skill 格式，能直接装进 WorkBuddy ⭐）

> 这批不是独立软件，而是 **AI Agent Skills**——给 Claude Code / WorkBuddy / Cursor 装能力。
> 对本机已搭好的多 AI 协作架构，这类是**即插即用**的能力扩展，价值最高。

| 项目 | Star | Fork | 最近推送 | License | 能力 |
|---|---|---|---|---|---|
| **feichanggege/ecommerce-visual-copywriting-skill** | 1,806 | 208 | 2026-12-16 | MIT | 电商视觉文案设计 SOP，让小白一键做资深设计级商品图，明确兼容 Claude/Codex/Cursor/**Workbuddy** |
| **nexscope-ai/eCommerce-Skills** | 1,734 | 234 | 2026-12-04 | MIT | 电商 Skills 合集：选品调研、营销自动化、供应链优化 |
| **heqiangdiao-wq/AI-Cross-Border-Ecommerce-Agent-Toolkit** | 1,646 | 1,191 | 2026-10-18 | MIT | 跨境电商运营智能体工具箱：把运营 SOP 拆成 7 个可复用 Agent 工作流，含 prompt/模板/真实案例 |
| **nexscope-ai/Amazon-Skills** | 973 | 162 | — | MIT | 亚马逊卖家免费 AI skills：关键词调研、竞品分析、listing 优化 |
| **beikeshop/beikeshop** | 2,006 | 433 | — | NOASSERTION* | 免费开源 Laravel 电商建站平台，多语言（独立站方向，非 Skill） |

**重点推荐：**
- **AI-Cross-Border-Ecommerce-Agent-Toolkit** —— fork 高达 1,191（说明被大量复用/二次开发），7 大 Agent 工作流是现成的跨境电商 SOP，MIT 协议可商用，最贴合"多 Agent 分工"思路。
- **ecommerce-visual-copywriting-skill** —— 仓库描述里**明确点名兼容 WorkBuddy**，本机可直接装，做商品图/视觉文案。
- **nexscope-ai** 一家的 `eCommerce-Skills` + `Amazon-Skills` 配套用，覆盖通用电商 + 亚马逊专项。

> 注意：`AI-Cross-Border-...Toolkit` 最近推送 2026-10-18，相对其他稍旧，但 MIT + 高 fork 说明稳定可用，属于"完成度高、更新放缓"类型。

---

## 4. TikTok Shop / 短视频带货自动化（新兴，star 不多但方向对口）

| 项目 | Star | 最近推送 | 能力 |
|---|---|---|---|
| **Vanszs/Tiktok-Agentic-Video** | 57 | 2026-12-14 | 多 Agent 系统：生成→制作→发布 TikTok Shop 联盟带货视频 |
| **jonji886/tiktok-light-listing** | 3 | 2026-12-12 | AI Agent Skill：TikTok Shop 跨境铺货六段链路（选品/1688采集/认领/图片本地化/定价/发布回查） |
| **thaytiensy/tiktok-agent-studio** | 0 | 2026-11-25 | 5-Agent TikTok Shop & Affiliate 自动化平台 |

**判断：** 这批 star 极低（个位数到几十），是**很新的实验性项目**，别当生产工具用。但 `tiktok-light-listing` 的"六段链路"设计和你之前关注的跨境铺货场景高度吻合，值得 star 收藏跟踪，等它成熟。

---

## 5. 与商业工具的对照（开源能省什么钱）

| 需求 | 商业工具（见对比表） | 开源平替（本文件） | 省下的钱 |
|---|---|---|---|
| 视频出海译配 | 天工配音台 ¥2/分钟、Oiiyao | VideoLingo / OpenCreator / SmartSub | 配音费，只剩模型 API 成本 |
| 短剧生成 | 小云雀 ¥39/次、万兴剧厂 ¥100/次、纳逗Pro ¥110 | 火宝短剧 / AIComicBuilder | 平台单次费，只剩模型 API 成本 |
| 电商运营 SOP | 领星 ERP、妙手、卖家精灵 | AI-Cross-Border Toolkit + eCommerce-Skills | 订阅费（部分） |
| 商品图/视觉文案 | 各类 AI 设计工具 | ecommerce-visual-copywriting-skill | 订阅费 |
| 亚马逊 listing | Helium 10 $130/月 | Amazon-Skills | 部分调研/文案环节 |

**核心权衡：** 开源方案省的是"平台订阅/单次费"，代价是**自己部署 + 自己配模型 API Key + 自己排障**。模型调用费（可灵/即梦/Seedance 等）省不掉。适合有一定动手能力、量大的用户；纯小白用商业一站式更省事。

---

## 6. 数据可靠性与风险提示

1. **star 数是快照**：2026-12-18 拉取，会变动，选型前到主页复核。
2. **license 不规范普遍**：短剧/漫剧类大量 NOASSERTION / NONE（项目没写清或声明混合），**个人学习无妨，商用前必查 LICENSE 文件**；译配类多为 Apache-2.0 / MIT，商用友好。
3. **AGPL-3.0 有传染性**：ThioJoe 那个项目若二次开发并对外提供服务，需开源自己的代码。
4. **火宝短剧 license 是 NOASSERTION**：★18.5k 但授权状态不明，商用前务必读仓库 LICENSE 或联系作者。
5. **"能跑通"要自验**：开源框架通常依赖特定模型 API 和环境，star 高≠开箱即用；先看 issues 和部署文档。
6. **Skill 类项目装 WorkBuddy**：按各仓库 README 的 Skill 安装说明操作，装前看清它调用哪些外部 API、有没有费用。

---

## 7. 采集方法（可复用）

拉 GitHub 真实数据必须用 **PowerShell 真实环境**，Bash 沙箱访问 GitHub 是假象（见主文件 0.1）。核心命令：

```powershell
$headers = @{ 'User-Agent'='WorkBuddy-Research'; 'Accept'='application/vnd.github+json' }
# 搜索
Invoke-RestMethod -Uri ('https://api.github.com/search/repositories?q=' + [uri]::EscapeDataString('关键词') + '&sort=stars&order=desc&per_page=6') -Headers $headers
# 单项目活跃度（含 pushed_at / archived / open_issues_count）
Invoke-RestMethod -Uri 'https://api.github.com/repos/owner/repo' -Headers $headers
```

关键字段：`stargazers_count`（热度）、`forks_count`（复用度）、`pushed_at`（活跃度）、`archived`（是否归档）、`open_issues_count`（社区反馈）、`license.spdx_id`（授权）。
