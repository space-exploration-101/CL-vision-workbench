# 21 类 Gray1 项目

这里保存当前模型的知识、技术接口与实验依据。21 类指模型可识别的目标类别数；Gray1 指每个像素只有一个灰度值，而不是红绿蓝三个通道。模型同时输出目标框和两个位置点，因此称为 Pose 模型。

## 当前结论

冻结模型的身份、实验范围和原始依据见[模型基线](../agent/topics/MODEL_BASELINE.md)。引用结果前，先核对[数据说明](knowledge/02_21类目标数据与输入预处理.md)中的数据版本与点位语义，再核对[报告索引](reports/current/README.md)中的样本与统计口径。候选模型采用的评价约定和剩余业务问题单列于[知识库](knowledge/README.md)。

## 按问题阅读

| 目标 | 入口 |
|---|---|
| 不懂算法，先理解概念 | [知识库](knowledge/README.md)中的 01–03 |
| 查模型层、输入输出、FPGA 数据布局 | [架构](architecture/README.md) |
| 查某个结果的样本、指标、限制 | [实验报告](reports/README.md) |
| 查模型、测试结果、逐层参考等原始附件 | [正式附件](../../outputs/class-21/README.md) |
| 查镜像、NAS、恢复与 5090 TODO 计划 | [平台说明](../platform/README.md)中的 01–03 |
| 日常平台运维 | [平台 operations](../operations/README.md) |
| 模型相关任务与既有执行证据入口 | [专题 operations](operations/README.md) |
| Agent 只需固定模型/数据身份 | [模型基线](../agent/topics/MODEL_BASELINE.md) |
| 查 R-only 到 Gray1 的原因 | [历史实验](../archive/2026-09-class21-transition/HISTORICAL_TRANSITION_EXPERIMENTS.md)、[历史时间线](../archive/SEPTEMBER_CONTEXT.md) |

报告保留原实验口径；机器合同中的待确认项不能当成验收结果。冲突时先按同一模型、数据和环境的证据日期核对，不把计划或旧文件名当作现场事实。原始迁移过程见[原文归档](../archive/2026-09-class21-migration-source-docs/README.md)。
