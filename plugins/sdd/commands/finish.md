---
description: Close a verified feature and perform approved local Git operations.
argument-hint: "[feature directory] [delivery note]"
---

# Finish the Current Feature

用户指定或补充的信息：$ARGUMENTS

使用当前宿主已安装的 `spec-driven-development` skill。若无法按名称加载，先定位配套的 `SKILL.md`。

- 当前 feature 的 `validation.md` 已有执行结果。
- 阻塞失败项已修复，或用户明确接受残余风险。
- 未执行的检查不能标记为通过。

条件不满足时停止。

1. 根据 feature 分支的 Git 提交记录创建或更新 `CHANGELOG.md`。
2. 在 `specs/roadmap.md` 中把对应 phase 标记为 `✅`。
3. 核对 requirements、plan、validation、实现和 changelog。
4. 展示收尾 diff。根据仓库惯例识别主分支，列出适用的 Git 操作及其目标，包括拟提交的文件、提交信息、合并方向和拟删除的 feature 分支。
5. 执行每项 Git 操作前，单独说明即将执行的命令及其影响，等待用户明确确认该项操作。收到确认后执行，再进入下一项。通常按提交、切换到主分支、将 feature 分支合并到主分支、删除已合并的本地 feature 分支的顺序进行。用户跳过某项时，只有后续操作的前提仍满足才继续。

保留用户已有改动，只提交已确认的文件。遇到命令失败或合并冲突时，停止后续 Git 操作并报告当前状态。删除本地 feature 分支使用 `git branch -d`。本流程不执行 `git push`。
