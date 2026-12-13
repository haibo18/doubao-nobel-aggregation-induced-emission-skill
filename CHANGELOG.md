# Changelog / 变更日志

本项目遵循 [Semantic Versioning](https://semver.org/lang/zh-CN/)。
This project adheres to [Semantic Versioning](https://semver.org/).

## [0.1.0] - 2026-12-13 (Asia/Shanghai)

### 新增 / Added
- 建立聚集诱导发光（AIE，Aggregation-Induced Emission）与分子内运动受限（RIM）机制的开放命题课题仓库。
- Created the open-topic repository for Aggregation-Induced Emission (AIE) and the restriction of intramolecular motion (RIM) mechanism.
- 中文 README.md、英文 README.en.md（章节逐条对齐）。
- Chinese README.md and English README.en.md (section-aligned).
- Topic.Lean 开放命题 stub（`sorry`，未完成证明，云端未编译验证）。
- Topic.Lean open-statement stub (`sorry`, not proved, not compiled in the cloud).
- lakefile.toml、lean-toolchain（leanprover/lean4:v4.37.0-rc1）、.gitignore。
- lakefile.toml, lean-toolchain (leanprover/lean4:v4.37.0-rc1), .gitignore.

### 说明 / Notes
- 「有望获奖」是基于公开热度与影响力的选题判断，不构成获奖预测，不代表原创科研成果。
- "Winner-possible" is a topic-selection judgment based on public visibility and impact; it is NOT a prize prediction and does not represent original research.
- 云端无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过，`sorry` 不代表已完成证明。
- The cloud has no Lean toolchain or Mathlib cache; `lake build` is not guaranteed, and `sorry` does not mean a completed proof.
