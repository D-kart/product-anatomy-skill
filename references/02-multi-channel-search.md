# 产品解剖 · 多渠道信息抓取方法论

> 从公开信息源系统性抓取产品数据的标准流程。

---

## 信息源分类

### 第一优先 · 结构化数据端点
在访问官网文案之前，先找这些端点：

| 来源类型 | URL 模式 | 可获取内容 |
|---|---|---|
| Shopify 产品 JSON | `/products/*.json` | 完整产品描述、价格、SKU、变体 |
| Shopify 集合 JSON | `/collections/all/products.json` | 全部产品列表 |
| Shopify 页面 JSON | `/pages/*.json` | 页面内容 |
| Sitemap | `/sitemap.xml` | 全站页面/产品/集合映射 |
| robots.txt | `/robots.txt` | 站点结构线索、Agent 指引 |
| agents.md | `/agents.md` | 面向 AI Agent 的电商交互指引 |
| UCP Discovery | `/.well-known/ucp` | 电商协议能力声明 |

**策略**：先试 JSON 端点 → 再拉 sitemap → 最后看网页。

### 第二优先 · 社交媒体
| 平台 | 搜索方式 | 注意事项 |
|---|---|---|
| 小红书 | URL 短链 → 重定向 → 解析 SSR 状态 JSON | 需绕过 IP 风控，从 `__SETUP_SERVER_STATE__` 提取 |
| X / Twitter | 搜索产品名 + 公司名 | 关注创始人账号 |
| Reddit | `/search.json?q=产品名` | 用户反馈、未经过滤的评价 |
| LinkedIn | 搜索公司名 | 团队背景、招聘信息、融资动态 |

### 第三优先 · 众筹/发布平台
| 平台 | 适用场景 | 可获取内容 |
|---|---|---|
| Product Hunt | 海外发布 | 产品定位、用户评价、创始人回复 |
| Kickstarter | 众筹产品 | 详细产品故事、功能演示、定价策略 |
| Indiegogo | 众筹产品 | 同上 |

### 第四优先 · 辅助来源
- **官网文案**：品牌口号、定位陈述（alt 文本、meta description）。
- **视频转录**：从 YouTube/小红书视频中提取口播字幕。
- **技术文档**：帮助中心、开发者文档。

---

## 搜索关键词构建

针对不同搜索引擎和场景：

| 场景 | 关键词模板 |
|---|---|
| 产品基础信息 | `"{产品名}" "{公司名}" product` |
| 融资/众筹 | `"{产品名}" crowdfunding kickstarter pre-order` |
| 创始人视角 | `"{产品名}" founder "我们打造" OR "we built"` |
| 技术架构 | `"{产品名}" architecture OR "底层" OR "infrastructure"` |
| 用户评价 | `"{产品名}" review OR 体验 OR 测评` |

---

## 信息整理原则

### 逐字记录
- 社交媒体帖子正文 → 完整保存，不摘要。
- 视频口播 → 完整转录后再提取。
- 品牌口号/slogan → 同时保留原文和翻译。

### 标注来源
每条信息必须标注：来源 URL、获取时间、信息类型（营销文案/结构化数据/用户评论/创始人发言）。

### 矛盾处理
不同来源信息矛盾时：
- 优先采信结构化数据端点（JSON/API）。
- 其次采信创始人正式发言。
- 最后采信官网营销文案。
- 矛盾点记录在报告附注中。
