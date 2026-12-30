# 文档规范

普通文件采用 YYYYMMDD__TYPE__OBJECT__TITLE.md。前三个双下划线划分字段，日期为首次创建日，更新时保留。示例 20261229__KN__Spark__多父节点展开.md。KN 知识、RL 规则、DC 决策、RC 记录、PL 计划。对象可写 YCZT.zx-portal。只为重要规则编号。

## 最小示例

```markdown
---
type: knowledge
created: 2026-12-29
status: active
---
# 多父节点展开

说明要解决的问题、适用条件和验证结果。引用可核对的来源。
```

普通文档不强制永久 ID。项目、仓库、需求沿用稳定 ID。不同公司分别解析。固定入口、物理表字段、原始附件、周期报告和临时速记允许例外。多份 README 使用含路径链接。

更新时检查同主题、原始依据、引用和文件版本。区分 temporary、active、review、archived。失效内容退出默认加载。规则候选 pending 不执行。以上状态词为试行约定。

PKB 项目 Agents/ 下的配置说明按客户端固定命名，如 ChatGPT.md、Codex.md。用 Git 追溯版本，不含本机路径或密钥。
