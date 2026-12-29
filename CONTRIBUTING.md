# 贡献指南

## 提交新成果

- 每项成果一个 JSON 文件，路径为 `results/<year>/<Result ID>.json`。
- Result ID 由 Math Registry 分配，格式为 `MR-<year>-<至少四位数字>`；不要在 PR 中复用已存在的 ID。
- 必填：`result.title / abstract / statement / domain / ai_involvement / authors`。
- 所有外部链接必须是合法的 http(s) URL；Lean 相关材料应固定到具体 Commit SHA。
- `verifications` 中的可信验证结论只能由受信 CI 或人工复核产生，提交者自述不能标记为已验证。

## 修改与撤销

- 修改成果时保留原 Result ID，并在 PR 描述中说明修改原因。
- 撤销公开请说明理由；系统会生成 Tombstone 变更，而不是抹掉历史。

## 自动检查

CI 会对 `results/**/*.json` 执行 JSON Schema 校验。合并后，网站 Webhook 还会再次校验并做重复检测，随后进入人工审核队列。
