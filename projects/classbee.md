<div align="center">

<img src="../assets/logos/classbee.svg" width="86" alt="小伴">

# 小伴 ClassBee · 教师工作台

**讲评课只有十分钟，先讲哪道题？**

团队项目　·　全流程参与　·　教师工作台 UI v24

[教师工作台](https://soosdsgzc.github.io/classbee/)　·　**[在线演示 ↗](https://soosdsgzc.github.io/classbee/#sample)**　·　[下载离线演示 ZIP](https://raw.githubusercontent.com/class-bee/ClassBee/14d728ae036b584f8095b64f45a52691dac66876/%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC/%E5%B0%8F%E4%BC%B4ClassBee-%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC.zip)　·　[版本说明](https://github.com/class-bee/ClassBee/releases/tag/classbee-ui-v24)　·　[团队仓库](https://github.com/class-bee/ClassBee)　·　[返回主页](https://github.com/soosdsgzc)

</div>

![教师工作台上有八个班级、近期试卷、成绩趋势和待办事项](../assets/projects/classbee-main.png)

老师打开工作台，先看见四年级（1）班的平均分 **81.8**，旁边还有 **3 份待复核**。这两个数字放在一起，老师才能判断现在的统计覆盖了多少人。

我参与了从需求梳理、试卷处理到学情展示与验收的全过程。设计里有个取舍值得单独讲。老师一次要处理几十张卷子，逐张点击很慢，全部自动确认又容易把错认的分数写进学生档案。我们把需要判断的卷子单独列出来。

## 用六份示例卷试一次

从[在线演示](https://soosdsgzc.github.io/classbee/#sample)进入「录入试卷」，点「体验示例卷（6 份）」即可开始。在线版只用虚构数据，关闭了文件导入和扫码传图。识别过程为模拟，伴学助手使用预设回答，刷新即可重置。

想离线体验，可下载上方团队原版 ZIP，解压后在浏览器打开 `小伴ClassBee-最新版本.html`。下方实机图来自基于 v24 的在线演示。

### 01　从工作台录入试卷

从工作台进入时，先选「录入试卷」，再核对班级与试卷名称。体验这批示例卷无需提供学生资料。

![选择班级、考试日期、试卷名称和内置示例卷](../assets/projects/classbee-input.png)

### 02　把时间留给异常卷

这批卷子有 **2 份异常、4 份可批量确认**。点开第一份异常卷，第 7 题问「3.05 米合多少厘米」，学生写了 350。对照原卷，正确答案是 305 厘米。老师可以先处理无异常的四份，再逐题核实另外两份。

![六份随堂练习的复核界面，卷面和异常名单并排](../assets/projects/classbee-check.png)

### 03　为讲评课选一道题

回到工作台，点「问问小伴」。这里切换到已有的**第四单元综合测试**。示例班共 42 人，已确认 39 人。问「哪道题最需要讲解？」，小伴指出第 7 题有 17 人答错，建议用米尺讲清小数与单位换算。老师可以据此准备一段具体的演示。

![问问小伴给出第七题的错题人数、知识点、讲解建议与均分的统计范围](../assets/projects/classbee-ask.png)

## 继续了解

| 想看什么 | 从哪里开始 |
| --- | --- |
| 工作台交互 | [v24 发布说明](https://github.com/class-bee/ClassBee/releases/tag/classbee-ui-v24)，可离线打开 |
| 试卷识别与本机服务 | [团队仓库的启动说明](https://github.com/class-bee/ClassBee#readme)，完整识别需要相应的本机环境 |
| 产品与验收 | [功能设计](https://github.com/class-bee/ClassBee/blob/main/docs/功能设计.md) · [验收记录](https://github.com/class-bee/ClassBee/blob/main/docs/验收记录.md) |

界面和蜜蜂标识来自团队发布的 [ClassBee UI v24](https://github.com/class-bee/ClassBee/releases/tag/classbee-ui-v24) · [项目许可](../assets/projects/ClassBee-LICENSE.txt)
