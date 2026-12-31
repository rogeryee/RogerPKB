# RogerPKB 建设项目

|项目属性|内容|
|---|---|
|正式项目名称|RogerPKB|
|项目逻辑 ID|PKB|
|英文类型|Personal Knowledge Base|
|Obsidian Vault 名称|RogerPKB|
|工具工程|pkb-tools，尚未建设|

目标是让 Codex、PI 和 DeepSeek Harness 从同一组文件恢复知识、规则与工作进度。先用本项目验证交接，再用业财中台验证需求到 SQL 或 PySpark 的追溯。

两个验证场景：

- E 场景：使用知识库管理 RogerPKB 自身。
- C 场景：使用业财中台验证实际业务开发。

当前处于 Phase 1：最小知识库建设与 Codex 验证。V0.1 个人知识管理闭环已通过，下一接入端为 DeepSeek Harness。当前仅启用个人项目，C 场景尚未开展。

[进度](STATE.md) · [决策](Decisions.md) · [路线](Roadmap.md) · [知识库首页](../../../../README.md)

执行规范以 [Global](../../../../01-Rules/Global.md) 和 [Standards](../../../../00-System/Standards.md) 为准。设计文档保存在交付包 Phase0 中，不能据此推断功能已上线。

## 配置迁移

[ChatGPT](Agents/ChatGPT.md) · [Codex](Agents/Codex.md)

仅部署、恢复和比较配置时读取。源文件与运行配置有差异时，由用户选择同步方向。PI 与 DeepSeek Harness 在实际接入时再建立。
