# 产品解剖.skill · product-anatomy

> 把任何一个 AI 产品的营销外壳剥掉，提取它的产品灵魂，变成你 Agent 的训练养分。

![version](https://img.shields.io/badge/version-1.0.0-blue)
![license](https://img.shields.io/badge/license-MIT-green)
![platforms](https://img.shields.io/badge/platforms-Claude%20%7C%20WorkBuddy%20%7C%20OpenClaw%20%7C%20Hermes%20%7C%20SkillHub-orange)
![made by](https://img.shields.io/badge/made%20by-OPC--Studio-black)

---

## 这是什么

`product-anatomy` 是一个符合 agentskills.io 开放规范的 AI Agent 技能包。
安装后，你的 Agent 将具备**系统性产品解剖**能力——从多渠道抓取信息，逐层剥离营销外壳，
提取产品属性、功能清单、底层架构概念，并识别真正打动用户的核心产品理念。

最终输出可以是：
- 结构化产品分析报告
- 可训练的 Agent 行为提示词
- 竞品分析输入
- 投资研究参考

## 它能做什么

| # | 能力 | 产出 |
|---|---|---|
| 1 | **多渠道信息抓取** | 原始资料包（JSON/社交媒体/口播转录） |
| 2 | **三层信息剥离** | 产品属性表 + 功能清单 + 架构概念列表 |
| 3 | **核心产品理念识别** | ≤3 个核心理念 + 原文证据 |
| 4 | **Agent 提示词转化** | 六段式可训练提示词 |

## 何时触发

> 解剖这个产品、产品拆解、产品深挖、分析这个产品、产品底层架构、产品理念提取、这个产品到底是什么、帮我看看这个产品……

## 四步解剖流程（搜 → 剥 → 抽 → 转）

```
搜（Multi-Channel Search）
  → 剥（Layer Stripping）
    → 抽（Core Extraction）
      → 转（Transformation）
```

## 快速上手

### 在 Claude / WorkBuddy 中使用
1. 下载 `product-anatomy-skill/` 文件夹，放入 `~/.claude/skills/` 或 `~/.workbuddy/skills/`。
2. 向 Agent 说：**"解剖这个产品"**，提供产品名/公司名/官网 URL。

### 在 OpenClaw / Hermes 中使用
1. 将 `product-anatomy-skill/` 放入 `skills/` 目录。
2. 通过 `skill_view` 查看 SKILL.md 加载。

### 在 SkillHub 中使用
1. 打包：`zip -r product-anatomy-skill.zip product-anatomy-skill/`
2. 登录 SkillHub，点击"上传 Skill"，选择 zip 文件。

## 目录结构（11 件文件 · 三层架构）

```
product-anatomy-skill/
├── SKILL.md                          # 主路由（必读）
├── CHANGELOG.md                      # 版本日志
├── GLOSSARY.md                       # 术语字典
├── README.md                         # GitHub 门面
├── LICENSE                           # MIT
├── .gitignore
├── assets/
│   └── templates/
│       ├── anatomy-report-template.md    # 解剖报告模板
│       └── prompt-output-template.md     # 提示词输出模板
└── references/
    ├── 01-transform-to-prompt.md         # 提示词转化 SOP
    ├── 02-multi-channel-search.md        # 多渠道搜索方法论
    └── case-studies/
        └── case-rorolee.md               # ROROLEE 完整解剖案例
```

## 五条设计哲学

1. **数据驱动，不依赖营销文案**：优先走结构化数据端点（JSON/API），再补社交媒体和口播。
2. **逐层剥离，不跳跃**：属性 → 功能 → 架构概念，每一步都基于上一步。
3. **区分真卖点与花瓶功能**：功能分三级（核心/增强/花瓶），理念要经得起"为什么打动我"的追问。
4. **去产品化，留灵魂**：转化提示词时剥离具体品牌和硬件特征，保留架构思想和行为模式。
5. **可复用**：解剖结果可以输出为多种格式（报告/提示词/竞品分析），适配不同下游场景。

## 兼容性

| 平台 | 状态 | 备注 |
|---|---|---|
| Claude Skills | ✅ | 遵循 agentskills.io 规范，frontmatter 覆盖触发词 |
| WorkBuddy | ✅ | 原生支持 |
| OpenClaw | ✅ | 通过 clawhub 兼容 |
| Hermes | ✅ | skill_view 加载 |
| SkillHub | ✅ | zip 上传 |
