# CHANGELOG

所有显著变更都将记录在此文件中。

格式基于 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.0.0/)。

版本遵循语义化版本规范：0.0.x（探索期）→ 0.x.y（验证期）→ x.y.z（正式期）

---

## [Unreleased]

### 新增

- 初始化产品运营领域仓库，注册 20 个子模块：`apps/qtcloud-operation`、`packages/quanttide-operation-toolkit`、`examples/quanttide-operation-lab`、`data/` 十一项资产（context、journal、profile、intention、insight、roadmap、brochure、report、library、archive、history）、`docs/` 六项文档（tutorial、handbook、specification、gallery、essay、bylaw）
- 上下文按层级归位：当天日志入 `data/journal/default/`，课堂运营框架入 `data/profile/qtclass/index.md`，阶段规划入 `data/roadmap/intro/index.md`，运营云两端说明入 `apps/qtcloud-operation/src/{lite,studio}/AGENTS.md`；`data/context` 不再承载这五项
- `data/context` 收入创始人语境迁出的 operation 上下文：量潮课堂产品运营框架、运营云两端分工、阶段规划与当天日志
