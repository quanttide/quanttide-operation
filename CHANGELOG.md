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

### 变更

- 产品运营标准库发布 `go/v0.1.0`：Go 包按 `docs/specification` 实现「反馈」（id、content）与「用户故事」模型及 `Validate` 校验
- 标准库 TypeScript、Rust、Dart 包同样实现「反馈」「用户故事」模型，并发布 `typescript/v0.1.0`、`rust/v0.1.0`、`dart/v0.1.0`
- 运营云 provider 的反馈模型改用标准库 `quanttide_operation.Feedback`，移除 provider 内旧的 `title`、`description` 与审计字段模型
- 运营云 lite、cli、studio 分别引入标准库 v0.1.0（npm、crates 的 `quanttide-operation`，pub 的 `quanttide_operation`），反馈模型对齐 `id`／`content`
- 产品运营标准库按 `docs/specification` v0.1.1 为「反馈」「用户故事」增加审计属性（`created_by`、`updated_by`、`created_at`、`updated_at`），发布 `go/v0.1.1`、`typescript/v0.1.1`、`rust/v0.1.1`、`dart/v0.1.1`
- Python 包按 `docs/specification` v0.1.1 实现「反馈」「用户故事」模型，发布 `python/v0.1.0`（PyPI）
- 标准库主仓库发布 `v0.1.0`；各语言包版本独立，移除跨语言版本契约
- 产品运营标准库按 `docs/specification` v0.1.3 新增「用户故事地图」模型，发布 `python/v0.1.2`、`go/v0.1.3`、`rust/v0.1.3`、`typescript/v0.1.3`、`dart/v0.1.3`；标准库主仓库发布 `v0.1.3`
