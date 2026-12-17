# 需求与任务管理

每项任务使用独立工作树。本仓采用自定义本地 Markdown 布局，以下路径取代 `to-spec`、`to-tickets` 等 Skills 的默认路径。

- 需求规格写入 `docs/.scratch/<feature-slug>/spec.md`，说明目标、范围和整体验收标准。
- 每个 Ticket 单独写入 `docs/.scratch/<feature-slug>/issues/<NN>-<slug>.md`，说明任务范围和验收条件。每个功能从 `01` 开始按依赖顺序编号，前置任务排在前面。
- 用 `Blocked by:` 列出前置任务的编号和标题。用 `Status:` 记录[分流标签](triage-labels.md)，仅表示任务如何分流。
- 需求和任务讨论追加到对应文件末尾的 `## Comments` 下。

发布时按需创建目录和文件。读取 Ticket 时，按路径读取，或按编号在对应功能的 `docs/.scratch/<feature-slug>/issues/` 中定位。
