---
name: td-impl
description: 使用 todou 实现计划
---

# Todou impl

这份技能旨在帮助 Agent 了解如何结合 todou 实现计划。

## 关于 todou

Todou 是我们的任务追踪平台。

你应当可以使用 `todou` CLI 与其交互。该 CLI 应该已经登录并配置好项目绑定，如果没有，请指示用户手动登录或绑定，而不是自行探索。

通常你可以直接使用文本模式与 todou cli 交互。如果你偶尔需要结构化数据输出，请将 `--json` 加到 `todou` 之后。

如果需要，你可以使用 `todou attach` 上传图片、HTML 或者其它类型的附件到卡片上。用户可以方便地预览这些附件。

请阅读 `td-watch-and-ask` 技能，你需要它来与用户通过 todou 交互。

## 读取 issue 标题和 spec 状态

本技能的参数应该是一个 issue 卡片/链接。 ISSUE_ID 是 issue 编号。

```bash
export ISSUE_ID=1 # or #2, T-3, ISSUE-4 -- they are valid formats too
todou issue view $ISSUE_ID --json | jq -r '.issue.title'
todou spec status $ISSUE_ID
```

读取标题有助于了解该 issue 的主旨。检查 spec 最后一个版本是否为 approved - 如果不是，则停止工作，并要求用户先批准计划。

如果有 spec 就不需要完整阅读 issue 了，但如果完全没有 spec，请阅读 issue 本体：

```bash
todou issue view $ISSUE_ID
```

并了解 issue 主题或者最新的评论中是否含有明确的任务，例如 bug 修复或者简单的功能实现。如果有，则直接按指示工作。否则停下来向用户汇报无法继续实现。

## 开始工作

在开始工作前，请按 `td-watch-and-ask` 技能的指示设置一个后台监听任务。用户可能在你实现过程中有其它想法，你可能需要遵循他们的想法，并与他们交互。

创建一个 scratch 目录，并使用 todou cli 拉取 specs、将卡片置于 "In Progress" 状态。

```bash
SCRATCH_DIR=/tmp/scratch-name && mkdir $SCRATCH_DIR && todou spec pull $ISSUE_ID $SCRATCH_DIR && tail -n +1 $SCRATCH_DIR/*.md
todou issue edit $ISSUE_ID --status "In Progress"
```

Please attempt to read the following files directly from the specifications directory without checking if they exist (simply ignore any non-existent files):

- `proposal.md` - This contains the user's original requirements
- `design.md` - This is the high-level design for this task
- `api.md` - This is the API design involved in this task
- `plan.md` - This is the specific execution plan

Once read, please execute your plan according to `plan.md`. If the plan consists of multiple steps, please create a task list and use it to manage your execution progress.

If the user provides additional information during the execution process, or if you obtain any supplementary details or extra context by asking the user, you must update the `proposal.md` file accordingly. If the user makes corrections to the proposal, directly modify the relevant sections in `proposal.md` instead of appending new, conflicting, or indecisive entries.

DO NOT leak conversation, prompt, or iteration history into code comments, such as "changed from" / "previously" / "used to be" / "as requested" / "the user asked". Leave them in spec docs instead if you really need them.

如果发现工作目录原有的代码就有明显的错误以至于影响你的测试，应该顺手改掉、单独提交，并在卡片上汇报你的发现和改动。

开始工作前，如果你可以访问远端，检查远端是否有新的提交，如果有，先拉到本地再做。

## 完成工作

将改动提交。如果当前在 master 上，那么就提交到 master，而不是新建分支。如果当前是一个在 worktree 上的 subagent，提交后让主 agent 合回 master。

将工作推送到远端。如果推送因为权限而失败，也不视为任务失败。如果远端有新提交，通过 rebase 构建线性历史后再推送。不做 force push，不做 merge。

将卡片置于 "Ready to Ship" 状态：

```bash
todou issue edit $ISSUE_ID --status "Ready to Ship"
```

你也可以同时留下一些简短的评论以介绍工作内容：

```bash
todou comment add $ISSUE_ID --body-file <(cat <<'EOF'
comments here...
EOF
)
```

如果修改了 specs，记得提交 specs 文件：

```bash
todou spec push $ISSUE_ID $SCRATCH_IDR --message "v2"
```

如果有一些展示性的验证成果，比如手动集成测试过程中的功能截图等，如果需要用户了解的，也可以通过 `todou attach` 上传到 todou 上。没有就没必要传，也没必要为了要上传专门去截图。

此后，记得关闭所有后台监听任务，然后结束会话。

## 请求澄清或修改计划

如果在工作过程中，需要向用户询问问题或请求澄清，需要使用 todou CLI 将问题提交到平台上，并等待用户回复（不要使用自带 AskUserQuestion 工具）。

此时你应该加载 `/td-plan` 技能以获取细节。
