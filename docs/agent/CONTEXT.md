# Agent 最小上下文

2026-10-20 确认项目名 CL-vision-workbench 并建立根 Git 仓库；本机目录现为 `E:\codex\CL-vision-workbench`，核验见[完成记录](../archive/2026-10-workbench-rename/RENAME_COMPLETION.md)与 HOSTS。H200 控制端路径说明已同步并回读校验；以下业务状态仍沿用原证据日期。

## 最近记录的短摘要

- 21 类冻结版本与候选评价各有适用范围。查[模型基线](topics/MODEL_BASELINE.md)及[知识库的候选记录](../class-21/knowledge/README.md)；地月两类的报告另见下文。
- 查 H200 就绪状态时按[运行环境的日期记录](../platform/02_H200训练测试推理与量化运行环境.md#h200-readiness)区分 ready、healthy 与当日资源；备份覆盖和未定位的旧快照查[备份入口](topics/BACKUPS.md)。
- 三仓提交、后续未提交的部署改动与恢复版本查[源码身份](topics/REPOSITORIES.md)。5090 在 10.21 已有部分步骤通过；进度、限定配置与取消项见[迁移清单](../platform/03_5090训练测试推理与量化运行环境.md)。

## 本次只读需要的一份

| 问题 | 入口 |
|---|---|
| 飞书任务要求什么、如何交回结论 | 从[团队知识与进度首页](https://jcnsicm0pivq.feishu.cn/wiki/EqLvwYKmfi9bMgkQfZncjb6snib)取得任务说明，按[接单与回填流程](../AGENT_GUIDE.md#task-handoff)核对输入 |
| 主机、服务地址和路径 | [HOSTS](topics/HOSTS.md) |
| 开发、运行、恢复源码区别 | [REPOSITORIES](topics/REPOSITORIES.md) |
| 固定模型身份与相关实验 | [MODEL_BASELINE](topics/MODEL_BASELINE.md) |
| 数据版本与预处理 | [知识库 02](../class-21/knowledge/02_21类目标数据与输入预处理.md) |
| 备份覆盖或恢复缺口 | [BACKUPS](topics/BACKUPS.md)，再选所需章节 |
| 执行步骤与验收 | [RUNBOOK](RUNBOOK.md)，只读对应任务卡 |
| 文档职责或事实冲突 | [来源表](../platform/SOURCES.md)、[待核对项](../platform/OPEN_QUESTIONS.md) |
| 本机路径、Git 跟踪范围与首次推送 | [HOSTS](topics/HOSTS.md)、[版本管理](../VERSION_CONTROL.md) |

本机是文档与证据目录，不是 H200 服务源码根仓库。21类当前报告原位保留；地球、月球两类材料见 [Earth_Moon](../Earth_Moon/README.md)。21类正式附件见 [outputs/class-21](../../outputs/class-21/README.md)；冻结包内旧路径按迁移映射解释。排除 work，不沿链接读取依赖，不加载全部历史或张量附件。共享主机与授权边界以根 AGENTS 为准。
