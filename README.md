# math-registry-data

Math Registry 的公开数学成果数据仓库。这里保存**已公开的**成果记录及其完整修改历史；网站业务数据库是唯一写入入口，本仓库通过受控发布与 PR 导入两条通道更新。

## 目录

- `schema/`：JSON Schema，PR 必须通过的格式校验。
- `results/<year>/MR-<year>-<nnnn>.json`：每项成果一个文件，含 artifacts、events、verifications、relations。
- `relations/relations.json`：已接受的成果关系汇总。
- `snapshots/manifest.json`：公共快照指针与版本信息。
- `CHANGELOG.md`：按数据集版本记录的变更说明。

## 数据语义

- Result ID 永久稳定，不因仓库迁移、论文更新、Lean 证明替换或关系调整而改变。
- 撤销公开的成果会保留撤销记录（Tombstone），不会从历史中无痕消失。
- `dataset_version` 是单调递增的公共数据版本，与 Git Commit SHA 分别记录。
- 演示数据（`is_demo = true`）只用于功能演示，不构成数学主张。

## 通过 Pull Request 贡献

1. Fork 本仓库并新增/修改 `results/<year>/` 下的 JSON 文件。
2. 本地或 CI 运行 Schema 校验（见 `.github/workflows/validate.yml`）。
3. 提交 PR。合并后 Webhook 会把变更送入 Math Registry 的**候选队列**，仍需站内审核后才会进入公共数据库与本地副本。

私有笔记、个人收藏等用户本地数据永远不应提交到本仓库。
