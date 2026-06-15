# CHANGELOG

本 skill 遵循 Semantic Versioning 与 Keep a Changelog 规范。

---

## [1.0.0] - 2026-06-15

### Added
- 首个公开版本。
- META 层：`SKILL.md`、`CHANGELOG.md`、`GLOSSARY.md`、`README.md`、`LICENSE`、`.gitignore`。
- REFERENCES 层：`01-transform-to-prompt.md`（提示词转化 SOP）、`02-multi-channel-search.md`（多渠道搜索方法论）、`case-studies/case-rorolee.md`（完整解剖案例）。
- ASSETS 层：`templates/anatomy-report-template.md`（解剖报告模板）、`templates/prompt-output-template.md`（提示词输出模板）。
- 四步解剖流程：搜 → 剥 → 抽 → 转。
- 兼容性声明：Claude Skills / WorkBuddy / OpenClaw / Hermes / SkillHub 全平台可用。

### Design Principles
- 遵循 agentskills.io 开放规范，frontmatter 覆盖关键触发词。
- 三层架构（META / REFERENCES / ASSETS），按需加载降低 token 成本。
- 所有 SOP 产出物结构化，支持直接复用到 Agent 训练流程。
- 核心案例驱动：以 ROROLEE 解剖全流程为方法论证。

---

## [Unreleased]

### Planned
- 增加更多案例（不同品类：硬件/软件/SaaS/开源项目）。
- 补充中文产品的专用搜索策略。
- 增加竞品对比输出模板。
