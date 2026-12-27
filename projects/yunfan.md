<div align="center">

<img alt="云帆 Work 3.0" src="../assets/logos/yunfan.svg" width="60">

# 云帆 Work · 用户只改了 20 元，为什么还要再确认？

**产品复盘**　·　[试用工作台 ↗](https://soosdsgzc.github.io/yunfan-work/)　·　[项目说明](https://github.com/soosdsgzc/yunfan-work#readme)　·　[技术实现](https://github.com/soosdsgzc/yunfan-work/blob/main/docs/architecture.md)　·　[验收记录](https://github.com/soosdsgzc/yunfan-work/blob/main/docs/verification.md)<br>
<sub>项目更新于 2026-12-27 19:30（北京时间）</sub>

</div>


我想让用户少填几遍表，又能在提交前回答两件事。系统把哪句话理解成了哪个字段？我现在同意的究竟是哪一份申请？

![一句行程拆成出差日期、交通和住宿预算](../assets/projects/yunfan-draft.png)

## 先把一句话拆开

“明天去上海两天，往返高铁 600 元，每晚 400 元，市内交通 120 元。”这句话里有三种不同的量。

| 原话 | 放进申请单 | 容易出的错 |
| --- | --- | --- |
| 两天 | 两个自然日，过夜一次 | 把住宿乘以二 |
| 往返 600 元 | 整段行程的交通预算 | 又把返程加一次 |
| 市内交通 120 元 | 行程总额 | 擅自当成每天 120 元 |

算出 1,120 元只是第一步。把原话和明细放在同一页，用户才能判断为什么是这个数。如果只说了时间和地点，先留空缺项，用户补完再办理。

## 取消之后留下什么

按下取消，最有用的是保住已填好的行程。最不该留下的是对旧金额的确认。将市内交通改成 100 元，合计变成 1,100 元，用户要看到新金额并重新确认。回执编号让他能在「我的单据」里找回这次结果。

![从起草、改价到重新确认和查回执](https://raw.githubusercontent.com/soosdsgzc/yunfan-work/main/docs/workflow.svg)

## 为什么报销还要再选一次原单

出差申请写的是预算，报销依据的是票据。演示中新提交的上海单只有模拟回执，杭州原单才处于已通过且可报销的状态。用户拿 360 元高铁票报销后，杭州单也会退出可选列表。这里把「能查到一张单」与「能拿它办理下一步」分开了。

## 我会怎么验收

先看改价前后是否只有一张 1,100 元的回执，再把旧确认、重复点击和重复票号分别跑一次。三个操作的原因不同，应当让用户知道该重新核对、查看已有单据，还是改掉重复票据。当前公开版验证了前端交互与本地规则，未接入真实审批。

[核对窗口](../assets/projects/yunfan-review.png) · [七项技能](../assets/projects/yunfan-skills.png) · [工作台全图](../assets/projects/yunfan.png)

[查看完整操作动图](https://raw.githubusercontent.com/soosdsgzc/yunfan-work/main/docs/demo.gif) · [回到精选项目](../README.md)
