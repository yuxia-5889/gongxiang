# 学习经验库索引（供智能体快速读取）

知识文件（同目录）：
1. `环境安装与踩坑经验.md` —— 本机环境、安装、踩坑
2. `AI_Agent推荐_跨境电商与AI短剧.md` —— 跨境电商 / AI 漫剧真人剧 Agent 选型（功能、价格、场景）
3. `Agent对比表_收费与口碑.md` —— 上面这些工具的免费档/收费档 + 第三方评分 + 真实用户吐槽
4. `GitHub开源项目_跨境电商与AI短剧.md` —— 开源免费平替（GitHub 实测 star/活跃度/license），含可直接装 WorkBuddy 的 Skill 类项目
5. `agency-agents/知识库_agency-agents.md` —— 当前 GitHub 最火 Agent 角色库生态（原版 17.6 万星 + 中文 277 角色 + DAG 编排器），含 WorkBuddy 安装法

## 智能体读取协议
1. 遇到本机环境、安装、网络、终端、Git/Python/Node/Claude Code 相关问题，**先读主文件**。
2. 遇到**跨境电商、选品、Listing、TikTok Shop、AI 漫剧、AI 短剧、视频生成、短剧出海、译配**等问题，读 `AI_Agent推荐_跨境电商与AI短剧.md`。
3. 按下面关键词定位章节，避免重复踩坑。

## 关键词 → 章节
| 关键词 | 章节 |
|---|---|
| 网络不通、测连通性、HTTP:000、超时 | 0.1（Bash 沙箱隔离，用 PowerShell） |
| 证书警告、NODE_EXTRA_CA_CERTS、claude -p 超时 | 0.2 |
| 命令被拦截、删除失败、安全策略 | 0.3 |
| 镜像源、装包慢、pip/npm 源 | 1 |
| 已装什么、版本、工具位置 | 2 |
| 静默安装、下载 exe、加 PATH | 3 |
| git 证书吊销、CRYPT_E_NO_REVOCATION_CHECK | 4.1 |
| GitHub 认证、PAT、push 失败、账号密码 | 4.2 |
| 空仓库、refspec、默认分支删不掉 | 4.4 |
| Claude 崩溃、卡住、429、insufficient balance | 5.3（查会话记录定位） |
| Claude 配置、Moonshot、中转 | 5.2 |
| 飞书、官网动态下载、package_info API | 9.1 |
| WMIC 被拦截、Program Blacklist、安装似失败 | 9.3（先验证安装结果） |
| 仿冒下载站、feishuf.com.cn | 9.4 |
| 代理 IP、IPIPGO、海外 IP | 6 |
| 中文路径乱码、执行策略 | 7 |

### AI Agent 推荐文件（AI_Agent推荐_跨境电商与AI短剧.md）
| 关键词 | 章节 |
|---|---|
| 跨境电商 Agent、选品、卖家精灵、Sorftime、Helium 10 | 0 + 1.1/1.2 |
| Listing、客服、广告投放、ERP、独立站、店匠、领星、优麦云 MCP | 1.1/1.2 |
| 按团队规模选工具组合、抄作业 | 1.3 |
| AI 漫剧、AI 短剧、画布平台、小云雀、万兴剧厂、纳逗Pro、泡漫 | 2.1/2.2 |
| 视频模型、即梦、可灵、海螺、Vidu、Sora、Seedance、一致性 | 2.3/2.4 |
| 短剧出海、译配、多语言配音、Oiiyao、天工配音台、VideoLingo | 2.5 |
| 带货短剧、电商×短剧、Virbo AI、AI广告剧 | 3 |
| 接 WorkBuddy/Claude Code、MCP 型工具、TapNow、自动化流水线 | 4 |
| 短剧不回本、IP 版权、AI 生成标识、计费坑 | 5 |

### 收费与口碑对比文件（Agent对比表_收费与口碑.md）
| 关键词 | 章节 |
|---|---|
| 免费档、收费档、价格对比、白嫖 | 1–4 各表「免费档/收费档」列 |
| 用户评价、口碑、吐槽、G2/Capterra/Trustpilot 评分 | 1–4 各表「口碑/真实评价」列 |
| 评分分裂、Helium 10 计费坑、涨价、退款 | 5.1 |
| 免费能用到什么程度 | 5.2 |
| 98.7% 不回本、爆款率、AI 剧本不能用 | 5.3 |

### GitHub 开源项目文件（GitHub开源项目_跨境电商与AI短剧.md）
| 关键词 | 章节 |
|---|---|
| 开源免费、自部署、平替、不花钱 | 0 + 5（和商业工具对照） |
| 译配、字幕、配音、VideoLingo、OpenCreator、SmartSub | 1 |
| 短剧生成、火宝短剧、huobao-drama、AIComicBuilder、漫剧 | 2 |
| Skill、装进 WorkBuddy、Agent 工具箱、电商运营 SOP | 3 |
| TikTok Shop 铺货、带货视频自动化 | 4 |
| license、NOASSERTION、AGPL、商用授权、star 快照 | 6 |
| GitHub API 拉取数据、PowerShell 查 star/活跃度 | 7 |

### 已下载的 Skill 仓库（skills/安装与分析表格.md）
| 关键词 | 章节 |
|---|---|
| 下载的 skill 在哪、skill 对比表格 | 1（核心对比表） |
| 视觉文案、详情页、商品图、五维自审 | 2① |
| 跨境运营工具箱、Shopee 巴西、Mercado Livre、不编数据 | 2② |
| 147/52 个技能、eCommerce-Skills、Amazon-Skills | 2③④ |
| 怎么装进 WorkBuddy/Claude、skill 安装命令 | 4 |
| 选哪个 skill、选型建议 | 5 |

### Agency Agents 生态（agency-agents/知识库_agency-agents.md）
| 关键词 | 章节 |
|---|---|
| agency agent、AI 专家角色、一人公司、虚拟员工 | 1–2（三项目总览） |
| 下载到哪、本地路径、clone | 顶部 + 1 |
| 277 个角色、部门分布、368/325 md | 3 |
| 中国市场原创、小红书/抖音/飞书/钉钉 agent | 4 |
| 安装、install.sh、WorkBuddy 一键装、convert.sh | 5 |
| 接多 AI 协作、编排器、codebuddy-cli、免 key | 6 |
| star、license、Apache-2.0、gemini-cli 停服 | 7 |

## 一句话铁律
- 测网络/装包/验证 → 用 **PowerShell**，别用 Bash 沙箱下结论。
- pip 源用**阿里云**，npm 用**淘宝**，别用清华 pip（返回空列表）。
- git 推送报证书吊销错 → `git config --global http.schannelCheckRevoke false`。
- Claude 出问题 → 查 `~/.claude/projects/.../*.jsonl` 里的 `api_error`，别猜。
