# GitHub Issues

需求、规格和任务统一记录在 [ATRI-KWAII/xiaodao-drive 的 Issues](https://github.com/ATRI-KWAII/xiaodao-drive/issues)。在仓库根目录运行 `gh`，从 Git 远程地址识别目标。每次会话首次建单前，先用 `gh repo view --json nameWithOwner` 核对仓库。目标不符时先向维护者确认。请勿向技能来源仓库提交项目任务。

## 常用操作

| 目的 | 命令 |
| --- | --- |
| 发布需求或任务 | `gh issue create --title "标题" --body-file "正文.md"` |
| 读取任务与讨论 | `gh issue view <n> --json number,title,body,labels,comments,state` |
| 列出待办 | `gh issue list --state open --json number,title,body,labels,comments`，可加 `--label` 筛选 |
| 补充说明 | `gh issue comment <n> --body "说明"` |
| 调整分诊标签 | `gh issue edit <n> --remove-label "旧标签" --add-label "新标签"` |
| 关闭任务 | 先用 `gh issue comment` 记录结论，再用 `gh issue close <n>` 关闭仍打开的任务 |

标签含义见 [分诊标签](./triage-labels.md)。项目由作者亲自练习 Go。标签只说明任务状态，代写或修改 Go 代码仍需作者明确提出。公开 Issue 中不粘贴登录配置、令牌或用户文件内容。

## 子任务与依赖

- 新建子任务时加 `--parent <父编号>`，已有任务用 `gh issue edit <父编号> --add-sub-issue <子编号>` 关联。
- 新建任务时加 `--blocked-by <前置编号>`，已有任务用 `gh issue edit <任务编号> --add-blocked-by <前置编号>` 添加依赖。
- 用 `gh api repos/ATRI-KWAII/xiaodao-drive/issues/<n> --jq '.issue_dependencies_summary.blocked_by'` 查询仍未关闭的前置任务数。所有前置任务关闭后才算解除阻塞。
- 若无法使用原生关联，在子任务正文开头写 `Part of #<父编号>`，在父任务里列出子任务清单。用 `Blocked by: #<编号>` 标注依赖，并逐项核对状态。

## Pull requests as a triage surface

**PRs as a request surface: no.**

Issue 与 PR 共用编号。遇到不明确的编号，先用 `gh pr view <n>` 核实类型。

## Wayfinder

使用 `/wayfinder` 时，以一个带 `wayfinder:map` 的 Issue 记录笔记、已做决定和待解问题。将具体任务关联为子任务，按类型使用 `wayfinder:research`、`wayfinder:prototype`、`wayfinder:grilling` 或 `wayfinder:task`。这些标签仅在启用该流程时按需创建。

按地图顺序选取首个未关闭、无人认领且已解除阻塞的子任务。认领时用 `gh issue edit <n> --add-assignee @me`。完成后评论并关闭任务，把结论摘要和链接写回地图。
