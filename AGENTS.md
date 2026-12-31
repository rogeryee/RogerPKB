# RogerPKB 统一入口

以本文件所在目录为根。路径均相对于本目录。

## 基础加载

在会话模式允许的范围内依次读取[接入协议](00-System/AgentProtocol.md)、[全局行为规则](01-Rules/Global.md)。识别任务类型与归属后按需加载。定位、查询或维护知识时才读目录规范。

## 管理规范

- [目录规范](00-System/Structure.md)说明分类、归属和项目退出。
- [文档规范](00-System/Standards.md)说明命名、元数据和维护方法。

## 任务导航

|任务|按需加载|
|---|---|
|知识查询、技术咨询|目录规范、适用技术规则、专题知识|
|对话采集 PKB:CAPTURE|接入协议、目录规范、文档规范、相应 Inbox 的重名检查|
|收件箱整理 PKB:ORGANIZE|接入协议、目录规范、文档规范、待整理笔记、已有专题和引用|
|明确指定的正式知识维护|目录规范、文档规范、目标及相近专题、相关引用|
|规则维护|目标规则及相关规则|
|项目分析|项目说明及相关知识|
|项目恢复|项目说明、STATE.md|
|项目开发|项目状态、规则、需求及技术方案|
|工作总结|工作事项、项目记录、已有报告|
|生活教育|适用教育规则及相关知识|

## RogerPKB 建设项目

仅在维护知识库自身时读取[当前进度](10-Work/Personal/Projects/PKB/STATE.md)及[项目说明](10-Work/Personal/Projects/PKB/README.md)。按需查看[决策](10-Work/Personal/Projects/PKB/Decisions.md)和[路线](10-Work/Personal/Projects/PKB/Roadmap.md)。

仅部署、迁移或核对配置时查看项目说明中的客户端配置源文件。
