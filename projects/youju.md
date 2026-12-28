<div align="center">

<img alt="NOEMA 有据 · 任务核对台" src="../assets/logos/youju.svg" width="60">

# 有据 · 一句「应该能赶上」，能写进排期吗？

**产品复盘**　·　[核对两条原话 ↗](https://soosdsgzc.github.io/youju/)　·　[项目说明](https://github.com/soosdsgzc/youju#readme)　·　[技术实现](https://github.com/soosdsgzc/youju/blob/main/docs/architecture.md)　·　[验收记录](https://github.com/soosdsgzc/youju/blob/main/docs/verification.md)<br>
<sub>项目更新于 2026-12-28 20:09（北京时间）</sub>

</div>

客户已经听到了一个日期，任务表里却写着「未定」。接手的人要弄清楚，哪句话需要向客户更正，哪些改动可以写进任务表。

[打开有据](https://soosdsgzc.github.io/youju/)，用 4 项任务和 6 条群聊消息试一次交接。所有人名和资料均为虚构。

## 先看两条原话

销售在 9 月 16 日 09:20 说，客户希望 18 日上线，自己也说过「应该能赶上」。40 分钟后，项目负责人明确说，本期依然不做邀请审批。只看最后一条消息，团队知道了范围，却容易忘记客户还在等。

![两条原话放在一起，销售说应该能赶上，负责人要求更正时间承诺](https://raw.githubusercontent.com/soosdsgzc/youju/main/docs/evidence.png)

我把这件事放在变更卡片前面。点「起草客户回复」，草稿先更正此前的说法，再说明具体时间等排期确认。内部依据可以回看，复制草稿时会留在工作台里。任务表里的截止日仍然是「未定」。

## 哪些字段应该一起确认？

同一批消息里，账单导出改由周宁接手，交付日顺延到 19 日。这两个字段来自同一条交接指令。只改一个，下一位同事可能会在错误的日期催办，或者去找正在休假的人。

![一张卡片同时列出责任人和交付日的变化，能确认、修改、暂缓或否决](https://raw.githubusercontent.com/soosdsgzc/youju/main/docs/handoff.png)

| 试一次 | 看哪里 |
| --- | --- |
| 确认交接，再撤销 | 周宁和 19 日一起恢复为林川和 18 日，待处理数回到 3 |
| 开发自测通过，客服还没验过 | 进展单独核对，保留「跨页总额仍待核实」这一条件 |
| 对某条变更拿不准 | 暂缓并写明原因，原值保留。下一位接手的人能看到还缺什么 |

## 交接后还找得到依据吗？

处理完 3 条建议，下载任务表和变更说明。打开 CSV，前六列是工作安排，第七列是核对记录。把这份表交给本地版重新读入，接手的人还能查到已读消息、决定和未解决的风险。

[看交接汇报](https://raw.githubusercontent.com/soosdsgzc/youju/main/docs/report.png)　·　[查看原始任务表](https://github.com/soosdsgzc/youju/blob/main/frontend/public/examples/tasks.csv)　·　[查看本地运行方法](https://github.com/soosdsgzc/youju#快速开始)

> 在线演示使用预存分析和示例问答，修改、撤销和导出在浏览器内完成。刷新后重置，不连接真实群聊、不调用模型，也不会向客户发送消息。
