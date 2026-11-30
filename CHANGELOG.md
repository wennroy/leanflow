# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/) and this project adheres to
[Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.4.0] - 2026-11-30

### Added
- `plan` 和 `execute` 支持独立的 `--goal` 模式，保存可观察的目标与证据；规划仍只出方案，执行可从未达成的条件续跑。

### Changed
- **BREAKING:** 新建任务未选档固定用 `general`，不再继承项目默认。显式选档改用 `general`、`poc`、`reviewed` 或 `strict`；旧五档仅在恢复或显式导入时保留原约定。新档位按验收行为而非档位决定是否跑 E2E。
- **BREAKING:** 项目级 `default` 设置已退役；导入旧 plan 须显式指定原档位，以免降低未完成任务的验收要求。
