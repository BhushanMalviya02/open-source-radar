# 4. 找到一个你能完成的 issue

一个好的新手 issue（good first issue）应该规模较小、描述清晰、可以复现，而且还没有其他人在做。最后这一点是大多数新手最容易浪费时间的地方。

## 去哪里找

- **本仓库的[问题索引](../../issues/README.md)** 和[网站](https://radar.tanbirramim.com/)：这里汇总了带有新手标签的开放 issue，并且已经过滤掉了已有指派人（assignee）或已关联开放 Pull Request 的 issue。
- **项目自身的 issue 列表**，按其新手标签进行筛选。
- **GitHub 搜索**，例如：

```text
is:issue is:open no:assignee -linked:pr label:"good first issue" language:python
```

`no:assignee` 会隐藏已指派给某人的 issue，`-linked:pr` 会隐藏已经关联了 Pull Request 的 issue。加上 `updated:>2026-06-01`（使用一个较近的日期）可以跳过陈旧的 issue。

## 你会看到的标签

| 标签 | 通常含义 |
| --- | --- |
| `good first issue`、`first-timers-only`、`beginner`、`E-easy` | 维护者认为新手可以完成，通常会提供一定指导 |
| `help wanted`、`PR welcome`、`up-for-grabs` | 维护者希望由其他人来解决；规模不一定小 |
| `bug`、`confirmed`、`has: repro` | 确实存在的缺陷；`confirmed` 表示维护者已经复现了该问题 |
| `needs-triage`、`needs-info`、`question` | 尚未就绪：问题本身还没有弄清楚 |
| `design`、`rfc`、`discussion`、`blocked` | 尚未准备好接收 Pull Request；仍有待决策 |

每个项目都有自己的标签定义。请到项目的 **Issues → Labels** 页面查看具体标签的说明。

## 已经有人在做了吗？

在写下第一行代码之前，先检查以下所有事项：

1. **Assignees（指派人）。** 如果已经指派了某人，说明这个 issue 已经被认领了。
2. **关联的 Pull Request。** 查看右侧边栏（"Development"）以及时间线中来自 PR 的 "linked a pull request" 或 "mentioned this issue" 事件。如果有开放的 PR，说明已经有人在做；如果是已关闭但未合并的 PR，可能意味着该方案被拒绝了，可以点进去看看原因。
3. **评论区。** 留意类似 "I'd like to work on this" 或 "working on it" 的评论。如果认领时间比较近（比如最近两周左右）且对方没有失联，建议换一个 issue。
4. **在开放的 Pull Request 中搜索**该 issue 编号或标题中的关键词。并不是每个 PR 都会正确关联对应的 issue。

如果认领时间已经很久，而且对方一直没有动静，通常可以礼貌地问一句："Hi @name, are you still working on this? If not, I'd be happy to pick it up."（你好 @name，你还在做这个吗？如果没有的话，我很乐意接手。）然后等几天看回复。

## 你能完成它吗？

诚实地评估一下。一个适合你的好新手 issue 应该满足：

- **有明确的预期行为。** 你能用一句话说清楚“本来应该怎样”。
- **可以复现。** issue 中提供了复现步骤、代码片段或报错命令。如果没有，先把它复现出来就是你的第一项任务——把复现过程发到评论区本身也是一种贡献。
- **改动范围局部可控。** 你大概能猜出涉及哪个文件或函数。可以在代码库里搜索 issue 中提到的报错信息或函数名。
- **不需要做设计决策。** 如果维护者还在讨论“应该怎么实现”，先等一等。
- **能在你的电脑上运行。** 如果你用的是 macOS，就避开仅限 Windows 的 bug；如果没有 GPU，就避开依赖 GPU 的 bug，以此类推。

## 快速评估 issue 规模的方法

在正式决定接手前，花 20 到 30 分钟做一下验证：

1. 克隆项目并完整跑一遍测试套件（第 5 章）。
2. 复现这个 bug，或者在代码里找到需要添加该功能的位置。
3. 找到对应模块现有的测试文件。

如果这三步都能顺利走通，这个 issue 的规模大概率比较合适。如果 30 分钟后依然毫无头绪，不妨换一个 issue，或者在 issue 下提出具体的问题（第 7 章）。

## 检查清单

- [ ] 没有指派人，没有关联的开放 PR，评论区近期也没有人认领。
- [ ] 我能用一句话说清楚预期的正确行为。
- [ ] 我已经复现了问题，或者明确知道改动应该加在哪里。
- [ ] 维护者对实现方案已经没有争论。

下一步：[一步步提交你的第一个 Pull Request](../05-first-pull-request.md)（英文）
