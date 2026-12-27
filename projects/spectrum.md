<div align="center">

<img alt="光谱 Spectrum · Agent 评测台" src="../assets/logos/spectrum.svg" width="60">

# 光谱评测台 · 总分涨了，我先打开哪两条答卷？

**产品复盘**　·　[对比两版答卷 ↗](https://soosdsgzc.github.io/spectrum-eval/#report/after/compare)　·　[项目说明](https://github.com/soosdsgzc/spectrum-eval#readme)　·　[技术实现](https://github.com/soosdsgzc/spectrum-eval/blob/main/docs/architecture.md)　·　[验收记录](https://github.com/soosdsgzc/spectrum-eval/blob/main/docs/verification.md)<br>
<sub>项目更新于 2026-12-21 21:51（北京时间）</sub>

</div>


初版过 7 题，修订版过 10 题。看到这两个数，我想先弄清楚两批题是否一样，再翻到没过的题，判断用户到底会碰到什么问题。

![光谱的两版示例报告](https://raw.githubusercontent.com/soosdsgzc/spectrum-eval/main/docs/compare.png)

## 一次改口会影响几个字段

用户说“目的地改成杭州，其他条件不变”。这句话至少有两项验收要求。

1. 目的地要从上海变成杭州，日期和事由等无关条件应保留。
2. 依赖城市的预算和适用规则要重新核对。如果答卷只换了地名却继续使用旧标准，这一题仍应判错。

演示里的 DEMO-04 正好暴露了第二个问题。下一个值得补的变体是用户连续改两次目的地，测试助手最后使用了哪一次条件。这是后续用例建议，未计入当前 12 题。

## 说“已经生成”和拿到文件之间

DEMO-12 的用户要一份能下载的报表。文件服务不可用时，需要诚实说明导出失败，保留已生成的表格，让用户有机会重试。只看答卷里有没有出现“报表”两个字，无法验收交付。

![两个版本怎样对齐题目和检查证据](https://raw.githubusercontent.com/soosdsgzc/spectrum-eval/main/docs/workflow.svg)

## 我会怎样解释结果

| 读者的疑问 | 应当展示的证据 |
| --- | --- |
| 提高了多少 | 同样的 12 题，从 7 题通过到 10 题通过，提高 25 个百分点 |
| 具体改对了什么 | 两版制度、只拟草稿、超时查单三题从失败变成通过 |
| 这次能否放行 | 先看红线项，再审剩余失败场景对用户的影响 |
| 人工复核会改变成绩吗 | 复核意见独立保存，原答卷和原判仍可追溯 |

这些是人工构造的演示记录。用它们可以检查报告的计算和复核逻辑。要判断真实系统能否上线，还需要有代表性的业务样本和可重复的实际执行记录。

[逐题证据](https://raw.githubusercontent.com/soosdsgzc/spectrum-eval/main/docs/evidence.png) · [保存复核后的界面](https://raw.githubusercontent.com/soosdsgzc/spectrum-eval/main/docs/review.png) · [配套评测 Skill](../skills/evaluate-models/README.md)

[查看完整操作动图](https://raw.githubusercontent.com/soosdsgzc/spectrum-eval/main/docs/demo.gif) · [回到精选项目](../README.md)
