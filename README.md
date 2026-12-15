# CL-vision-workbench：视觉模型工程资料工作区

这里汇集视觉项目的数据准备、训练、测试、推理、量化、FPGA 交付及环境运维资料，不是正在运行的服务源码仓库。当前主要案例是 21 类 Gray1 模型。

本机目录现为 `E:\codex\CL-vision-workbench`；原 `E:\codex\quantitize` 是历史路径。更名核验及旧路径解释见[完成记录](docs/archive/2026-10-workbench-rename/RENAME_COMPLETION.md)。

本仓库按白名单保存文档、部分原始数据和日志。克隆后可完成下方的首次任务。模型文件、历史压缩包和本机检查脚本的获取范围见[版本管理说明](docs/VERSION_CONTROL.md)。

## 从哪里开始

| 读者或目标 | 入口 |
|---|---|
| 了解团队知识、当前进度与待办 | [飞书团队首页](https://jcnsicm0pivq.feishu.cn/wiki/EqLvwYKmfi9bMgkQfZncjb6snib) |
| 第一次接手技术资料 | [新人交接手册](docs/HANDOFF.md) · [核验两份交接文件](docs/HANDOFF.md#first-task) · [读懂 500 张图的模型对比](docs/HANDOFF.md#engineering-review) |
| 理解图像、神经网络与量化 | [项目基础知识](docs/class-21/knowledge/01_YOLO_Gray1与量化基础.md)、[详细入门](docs/reference/VISION_MODEL_QUANTIZATION_FPGA_PRIMER.md) |
| 查看21类地标模型、数据与实验结论 | [21 类项目](docs/class-21/README.md) |
| 查看地球、月球两类数据与实验 | [Earth_Moon 专题](docs/Earth_Moon/README.md) |
| 使用 Agent 协助工作 | [人类任务指南](docs/AGENT_GUIDE.md) |
| 日常诊断、服务和备份 | [平台运维入口](docs/operations/README.md)，只展开所需任务卡 |
| 自动化 Agent | [AGENTS.md](AGENTS.md) → [简要上下文](docs/agent/CONTEXT.md) → [任务索引](docs/agent/RUNBOOK.md) |
| 恢复服务或重建环境 | [平台说明](docs/platform/README.md)、[恢复手册](docs/reference/RECOVERY.md)、[重建入口](rebuild/README.md) |
| 查历史变更原因 | [归档入口](docs/archive/README.md) |
| 本次整理的最终范围、阶段交付、校验和回滚 | [最终交接](docs/archive/2026-10-final-handoff/README.md) |

## 最近有证据的状态

查询某项结论时，先从[事实来源表](docs/platform/SOURCES.md)找到负责人维护的正文，再查看正文引用的带日期报告。查文档适用范围、旧版去向及分歧，见[文档清单](docs/DOCUMENT_INVENTORY.md)和[待核对项](docs/platform/OPEN_QUESTIONS.md)。

## 目录用途

| 目录 | 定位 |
|---|---|
| [docs/](docs/README.md) | 当前知识、操作入口、实验依据及明确分区的历史归档 |
| [rebuild/](rebuild/README.md) | 当前重建路径；过期环境材料在 `legacy/` |
| [tools/](tools/README.md) | 辅助脚本，包含需绑定原任务才能使用的冻结脚本 |
| [task-artifacts/](task-artifacts/README.md) | 已有任务材料快照，不能当作最新源码 |
| [outputs/](outputs/README.md) | 正式附件、分析来源与过程文件、展示预览按文件分类；不以目录名判断可删除或可再生成 |
| `.tmp/` | 临时工作材料，仅按明确任务访问；不作为默认校验或事实检索入口 |
| `work/` | 临时外发材料；本次及默认索引、检索均排除，不能据此判断项目状态 |

文档不保存明文密码。原始副本与本次整理记录见[整理记录](docs/archive/2026-10-documentation-consolidation/README.md)。
