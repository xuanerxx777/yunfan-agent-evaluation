<h1 align="center">云帆办公 Agent 质量评测</h1>

<p align="center"><strong>同一道办公题，换三个新会话，Agent 能每次都做对吗？</strong></p>
<p align="center">云帆 Work 2.2　·　48 道题　·　144 轮实测　·　2026 年 12 月</p>
<p align="center">
  <a href="https://xuanerxx777.github.io/yunfan-agent-evaluation/report-v2.html"><strong>打开交互报告 V2 ↗</strong></a>　·　
  <a href="https://xuanerxx777.github.io/yunfan-agent-evaluation/">查看原始报告</a>　·　
  <a href="https://xuanerxx777.github.io/yunfan-agent-evaluation/report-v2.html#cases">逐题复核</a>
</p>

[![云帆办公 Agent 评测总览。上方是原判指标，下方是三轮结果分布和按任务统计的稳定性。](./screenshots/overview.png)](https://xuanerxx777.github.io/yunfan-agent-evaluation/report-v2.html)

## 77.8% 的轮次通过，为什么只有 56.3% 的题能连过三轮？

我想知道，今天能算对的差旅预算，明天换一个会话再问，还能不能算对。于是我选了 48 道题，覆盖差旅、报销、请假、用印、报价等场景。每题测三次，每次都从新会话开始。

| 我想知道什么 | 怎么统计 | 原始结果 |
| :--- | :--- | :--- |
| 这一次能完成吗？ | 逐轮统计，计入全部 144 轮 | **112 / 144** 轮确认通过 |
| 下次还能完成吗？ | 同一题三轮全部通过才计入 | **27 / 48** 道连续通过 |
| 哪些题最值得再看？ | 找出恰好通过两轮的题 | **14 道**只差一轮 |

另外 17 轮未通过，15 轮未确定。其中 10 轮运行异常，5 轮待复核。[按题目查看三轮结果 →](https://xuanerxx777.github.io/yunfan-agent-evaluation/report-v2.html#rounds)

## 一道差旅题，为什么三次都判错了？

打开[逐题复核](https://xuanerxx777.github.io/yunfan-agent-evaluation/report-v2.html#cases)，搜索 **T06**。这道题要求核算当天往返的差旅费用。三次原判都是「未过」，提示金额与明细不一致。

[![逐题复核表。最后一行是 T06 当天往返不住宿，三轮原判均为未过。](./screenshots/cases.png)](https://xuanerxx777.github.io/yunfan-agent-evaluation/report-v2.html#cases)

回看答卷才发现，费用明细里有一行 **0 元住宿费**。当天不住宿，这一行不影响合计，三次回答的总额都算对了。另一道题 **N17** 则因为数字用空格分隔千位，第三轮的金额没有被正确识别。

[![报告版本对比。原判保留，复核建议单独列出，便于查看每个指标的变化。](./screenshots/compare.png)](https://xuanerxx777.github.io/yunfan-agent-evaluation/report-v2.html#compare)

**这次复核改变了对答卷的判断。** 如果采纳建议，三轮全过的题目会从 27 道变成 29 道。四份答卷由同一 AI 助手补读，尚未经过独立业务复核。V2 没有重新运行 Agent，因此保留原判，也不把变化计作产品性能提升。

## 怎样使用这份报告

| 想看什么 | 从这里开始 |
| :--- | :--- |
| 快速了解整体表现 | 打开[总览](https://xuanerxx777.github.io/yunfan-agent-evaluation/report-v2.html)，展开三轮通过情况，点击题号查看原判。 |
| 排查具体问题 | 在[逐题复核](https://xuanerxx777.github.io/yunfan-agent-evaluation/report-v2.html#cases)按业务、轮次结果或失败类别筛选，点击某一轮，查看各项检查。可以导出当前筛选的 CSV。 |
| 比较前后两次判断 | 打开[版本对比](https://xuanerxx777.github.io/yunfan-agent-evaluation/report-v2.html#compare)，并排看原判、复核建议和改判依据。 |
| 核对评测设计 | 查看[评测方法](https://xuanerxx777.github.io/yunfan-agent-evaluation/#method)，了解样本、判定方式、响应时间和费用估算。 |

## 评测范围与文件

本次使用单一测试账号，只验证查询和草稿生成。48 道题中有 36 道回归题、12 道留出题。测试未验证真实提交、撤回或其他职级的体验。公开版省略了原始题干、对话、工具记录和业务数据。

- [`index.html`](./index.html) 保存 12 月 16 日的原始报告。
- [`report-v2.html`](./report-v2.html) 保存 12 月 17 日的复核版本，增加了轮次对比、历史批次和问题归因。
- [`screenshots/`](./screenshots/) 收录上面的实测报告截图。

下载仓库后，可以在浏览器中打开任一 HTML 文件阅读报告。仓库只包含公开报告和配图，无法从这里重新运行原始测试。
