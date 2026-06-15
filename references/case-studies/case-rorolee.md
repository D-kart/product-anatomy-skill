# Case Study · ROROLEE（Deotaland）

> 完整解剖案例：从多渠道抓取到 Agent 提示词转化。

---

## 基本信息

| 字段 | 内容 |
|---|---|
| 产品名 | ROROLEE |
| 公司 | Deotaland |
| 产品形态 | 口袋 AI 硬件设备 |
| 价格 | $179 USD（预售 100 台，2026 年 8 月发货） |
| 公司品牌口号 | "AI Twin. Grow by Yourself." |
| 产品定位 | "The First Pocket AI Agent" |

---

## Step 1 · 搜 — 信息来源

| 来源 | URL | 获取内容 |
|---|---|---|
| Shopify 产品 JSON | `deotaland.com/products/rorolee-your-pocket-ai-agent-and-workstation.json` | 完整产品描述、价格、功能列表 |
| Shopify 集合 JSON | `deotaland.com/collections/all/products.json` | ROROLEE + WOWNNY 双产品线 |
| Sitemap | `deotaland.com/sitemap.xml` | 全站页面结构 |
| robots.txt | `deotaland.com/robots.txt` | agents.md 端点发现 |
| agents.md | `deotaland.com/agents.md` | UCP 电商协议、Agent 交互指引 |
| 小红书帖子 | `xhslink.com/o/4BsD5ARRJ3m` | 创始人周香羽 Roro 的众筹宣告 |
| 小红书帖子正文 | 从 SSR JSON 提取 | 品牌理念完整中文表述 |
| 视频口播 | 小红书视频转录 | 225 秒英文口播逐字稿 |

---

## Step 2 · 剥 — 三层剥离

### Layer 1 · 产品属性
- 售价 $179，预售限量 100 台
- 硬件 + App 组合，无强制订阅
- 双产品线：ROROLEE（口袋 AI Agent）+ WOWNNY（创作者 AI 伴侣）

### Layer 2 · 功能清单

| 核心功能 | 增强功能 | 花瓶功能 |
|---|---|---|
| AI 会议摘要与跟进 | 多语言支持 | — |
| 可搜索 AI 记忆系统 | Claude Buddy 蓝牙模式 | — |
| 本地存储 + 用户控制记忆 | 多模型支持（OpenAI/Claude/Gemini/DeepSeek） | — |
| 一键 OpenClaw / Hermes 部署 | Conversation-Code 模式 | — |

### Layer 3 · 底层架构概念

| 架构概念 | 来自哪些功能 |
|---|---|
| **四层永久记忆**（对话/环境/知识/经验） | AI 记忆系统 + 本地存储 + 知识图谱 |
| **AI Twin**（个人 AI 分身养成） | 持久记忆 + 多模型 + 无订阅 |
| **Agent 统一中枢**（一口袋管所有 Agent） | OpenClaw/Hermes/MCP 集成 |
| **用户数据主权**（本地存储/端到端加密） | 本地存储 + 无第三方访问 |

---

## Step 3 · 抽 — 真正打动人的核心产品理念

### 理念 1 · 第二大脑
> "让老张可以放心遗忘——任何他曾经说过、读过、思考过、决策过的内容，由你负责永久存储、即时调取。"

原文证据：
- 产品描述："transforms conversations, voice notes, files, and daily moments into searchable AI memory"
- 口播："never sleeps, never forgets"

### 理念 2 · 持续进化
> "每一次交互都是一次训练信号——同样的错误不犯第二次，验证有效的模式自动复用。"

原文证据：
- 品牌口号："AI Twin. Grow by Yourself."
- 口播："It learns your interests, remembers your inspirations"

### 理念 3 · 用户主权 + 主动但不越界
> "准备并主动建议。未经批准绝不执行。"

原文证据：
- 口播："it never acts instantly without your approval"
- 产品描述："Local Storage & User-Controlled Memory"
- 小红书："将数据主权、记忆所有权与私人算力归还每一位用户"

---

## Step 4 · 转 — Agent 提示词

见实际产出提示词文档。核心转化决策：

| 保留 | 去掉 | 原因 |
|---|---|---|
| 四层记忆架构 | "一键录音""蓝牙模式" | 这是架构概念，不是硬件功能 |
| 7×24 持久化 | "端到端加密" | 用户暂不需要加密要求 |
| 进化机制（纠错降权） | "Claude/OpenAI 多模型" | 这是产品实现细节 |
| 语境理解/知识图谱 | "会议纪要 60 秒生成" | 太具体，非通用能力 |
| 主动但不越界 | "驾驶辅助""导航" | 场景太窄 |

---

## 关键教训

1. **口播比官网文案更有价值**：官网是团队打磨过的营销话术，口播才是创始人脑子里真正的产品理念。
2. **JSON 端点救了命**：官网是纯图片 Shopify 页面，但从 JSON 端点拿到了完整结构化数据。
3. **区分"打动人的理念"和"用得上的功能"**：用户被"永不遗忘""第二大脑"打动，但他不需要一键录音——那是硬件场景。
