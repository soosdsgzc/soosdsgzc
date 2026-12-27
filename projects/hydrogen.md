<div align="center">

<img alt="氢研 · 氢能可研报告工作台" src="../assets/logos/hydrogen.svg" width="60">

# 氢研 · 看到 6/9，我应该等，还是点继续？

**产品复盘**　·　[从第七章继续 ↗](https://soosdsgzc.github.io/hydrogen-report/?report=erdos)　·　[项目说明](https://github.com/soosdsgzc/hydrogen-report#readme)　·　[技术实现](https://github.com/soosdsgzc/hydrogen-report/blob/main/docs/architecture.md)　·　[验收记录](https://github.com/soosdsgzc/hydrogen-report/blob/main/docs/verification.md)<br>
<sub>项目更新于 2026-12-27 20:12（北京时间）</sub>

</div>


报告写到第六章，下次打开时，最先需要知道的是有没有任务还在运行，以及原来写好的内容会不会被重写。

![鄂尔多斯示例显示保留前六章，继续生成剩余三章](https://raw.githubusercontent.com/soosdsgzc/hydrogen-report/main/docs/resume.png)

## 同一个进度，两个动作

如果第七章已经在生成，用户需要看见当前处理的是「财务评价」。如果没有任务在执行，工作台需要明确告诉用户已有六章完成，并提供「继续生成剩余 3 章」。只给一个百分比，会让人不知道接下来该做什么。

![新建、续写与指定章节重做的流程](https://raw.githubusercontent.com/soosdsgzc/hydrogen-report/main/docs/workflow.svg)

## 把决定放在合适的时刻

| 时刻 | 用户决定什么 | 页面如何回应 |
| --- | --- | --- |
| 新建 | 需求里的地点、路线和规模是否读对 | 没有提供的客户信息保留为待补充 |
| 大纲确认前 | 如何组织九章、哪一节放在前面 | 可以修改标题、移动小节、先保存再确认 |
| 正文生成中 | 是否需要等待或切回工作台 | 逐章显示进度，已有任务时阻止重复启动 |
| 全文完成后 | 哪一章需要重做，何时交付 | 指定单章更新，九章齐全后提供 Word |

## 我用文件验收最后一步

在大纲里把第一章的一个小节改名并移动位置，下载后直接在 Word 里找它。再对照续写前后的第六章，确认原文保留、后面按顺序接上三章。单纯出现下载提示还不足以说明文件可用。

[编辑大纲](https://raw.githubusercontent.com/soosdsgzc/hydrogen-report/main/docs/outline.png) · [导出界面](https://raw.githubusercontent.com/soosdsgzc/hydrogen-report/main/docs/export.png) · [下载鄂尔多斯示例工作稿](https://soosdsgzc.github.io/assets/work/hydrogen-sample.docx)

公开版使用本地模板，文档只演示编制和交付流程。内容不用于工程论证或投资决策。

[查看完整操作动图](https://raw.githubusercontent.com/soosdsgzc/hydrogen-report/main/docs/demo.gif) · [回到精选项目](../README.md)
