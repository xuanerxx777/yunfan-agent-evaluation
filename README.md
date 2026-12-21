# 云帆办公 Agent 质量评测

同一项办公任务，交给 Agent 做三次，它能每次都完成吗？

我用 48 道办公题测试了云帆 Work 2.2，覆盖差旅、报销、请假、用印、报价等场景。每道题测三轮，每轮都从新会话开始。

[阅读评测与迭代报告 V2](https://xuanerxx777.github.io/yunfan-agent-evaluation/report-v2.html) · [查看原始报告](https://xuanerxx777.github.io/yunfan-agent-evaluation/) · [逐题复核](https://xuanerxx777.github.io/yunfan-agent-evaluation/report-v2.html#cases)

## 有多少任务可以稳定完成？

| 观察角度 | 原始结果 |
| --- | --- |
| 按轮次看 | 144 轮中有 112 轮确认通过（77.8%），17 轮未通过，15 轮未确定。 |
| 按任务看 | 48 道题中有 27 道三轮全部通过（56.3%），另有 14 道通过了两轮。 |

如果你想判断哪些任务适合交给 Agent，可以先看[三轮结果](https://xuanerxx777.github.io/yunfan-agent-evaluation/report-v2.html#rounds)，再点进同一题比较每轮的判定依据。15 轮未确定的记录中，10 轮运行异常，5 轮待复核。

## 两份报告怎么读？

- **[原始报告](https://xuanerxx777.github.io/yunfan-agent-evaluation/)** 记录 2026 年 12 月 16 日的实测结果，按业务场景和题型查看表现、耗时与费用。
- **[迭代报告 V2](https://xuanerxx777.github.io/yunfan-agent-evaluation/report-v2.html)** 在同一批答卷上增加了轮次对比、历史批次和问题归因。复核建议将两道题补判为通过，原判仍保留为 27 道。新版 Agent 尚待实测。

## 评测范围

本次使用单一测试账号，只验证查询和草稿生成，未验证真实提交或撤回。公开版省略了原始题干、对话、工具记录和业务数据。[查看评测方法](https://xuanerxx777.github.io/yunfan-agent-evaluation/#method)
