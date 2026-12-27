<div align="center">

<img src="../assets/logos/classbee.svg" alt="小伴 ClassBee · 教师工作台" width="76">

# 小伴 ClassBee

**教师工作台里有一张满分卷，为什么还要复核？**

<img src="../assets/projects/classbee-stack.svg" width="428" alt="UI v24 · HTML · JavaScript · 6 samples"><br>
<sub>项目更新于 2026-12-18 16:09（北京时间）</sub>

**[体验六份示例卷 ↗](https://soosdsgzc.github.io/classbee/#sample)** · [工作流程](#工作流程) · [设计取舍](#设计取舍)<br>
[技术实现](#技术实现) · [快速开始](#快速开始) · [团队发布版](https://github.com/class-bee/ClassBee/releases/tag/classbee-ui-v24)

</div>

## 操作演示

[进入「录入试卷」](https://soosdsgzc.github.io/classbee/#sample)，保留四年级（1）班，点「体验示例卷（6 份）」。先批量确认 4 份，再看另外 2 份。第二张异常卷显示 **100 分、0 道错题**，提示却要求老师核对错题标记。

[![录入六份示例卷，批量确认四份，逐张核实两份异常卷，再看第七题的错误率](../assets/projects/classbee-demo.gif)](https://soosdsgzc.github.io/classbee/#sample)

[工作台](../assets/projects/classbee-main.png) · [录入试卷](../assets/projects/classbee-input.png) · [对照原卷](../assets/projects/classbee-check.png)<br>
[满分异常卷](../assets/projects/classbee-flag.png) · [学情结果](../assets/projects/classbee-result.png) · [手机版](../assets/projects/classbee-mobile.png)

> 团队项目。我参与了从需求梳理、试卷复核到学情展示与验收的全过程。画面来自基于团队 **UI v24** 的公开演示。班级、试卷和分数均为虚构，识别过程为模拟，助手使用预设回答。在线入口关闭文件导入和扫码传图。

## 工作流程

![六份示例卷分为四份正常卷和两份异常卷，分别批量和逐张确认，最后只用六份已确认卷统计学情](../assets/projects/classbee-workflow.svg)

### 从 0 份确认到 6 份确认

| 操作 | 已确认 | 异常待核 | 老师要判断什么 |
| --- | ---: | ---: | --- |
| 进入随堂练习的复核页 | 0 | 2 | 这次录入了哪六张卷，哪些带标记 |
| 「批量确认正常卷（4）」→「确认归档」 | 4 | 2 | 弹窗只包含四份，另两份留在队列中 |
| 选「异常」，看第一张，再点「确认并复核下一份」 | 5 | 1 | 手写总分是否清楚，标记的错题能否在原卷找到 |
| 第二张核实后点「确认复核」 | 6 | 0 | 即使满分也要对照卷面，核实是否漏标错题 |

以上计数只看这次的「随堂练习」。侧栏还有其他试卷的待办，处理完这 6 份，侧栏数字仍可能大于零。

## 设计取舍

### 满分和识别可靠是两件事

第一张卷提示「手写总分不清晰」。点第 7 题，可以定位到“3.05 米合多少厘米”。学生写了 350，正确结果是 305 厘米。**总分是否读清**和**哪道题做错了**要分别检查。

第二张卷标着 100 分、0 道错题，同时提示「请核对错题标记」。如果只挑低分卷检查，这一份就会被跳过。工作台让老师批量处理无标记的卷子，把需要判断的保留在复核队列中。

<details>
<summary>展开对照两份不同原因的异常卷</summary>

![一张手写总分有疑问的示例卷，卷面与待核对的错题并排](../assets/projects/classbee-check.png)

![一张满分示例卷仍然需要老师检查批改标记](../assets/projects/classbee-flag.png)

</details>

### 讲评课先讲哪道题

六份全部确认后，工作台转到「学情分析」。第 7 题有 3 人答错，第 6 题有 2 人答错。第一条建议是用米尺演示 1 米等于 100 厘米，再分开换算 3 米和 0.05 米。

![随堂练习的学情分析，已确认六份，平均分 83.3，第七题错误率 50%](../assets/projects/classbee-result.png)

**为什么班级卡片上还会看到 81.8 分？** 先看试卷名与已确认份数。两次测验的分母不同。

| 试卷 | 已确认 / 班级人数 | 平均分 | 第 7 题答错人数 |
| --- | ---: | ---: | ---: |
| 新录入的随堂练习 | 6 / 42 | 83.3 | 3 / 6，即 50% |
| 内置第四单元综合测试 | 39 / 42 | 81.8 | 17 / 39，约 44% |

在[初始工作台](https://soosdsgzc.github.io/classbee/)点「问问小伴」，查看第四单元综合测试的讲评建议。[查看助手回答](../assets/projects/classbee-ask.png) · [核算统计口径](classbee/verification.md)

## 技术实现

| 运行方式 | 技术路径 | 能验证什么 |
| --- | --- | --- |
| [个人在线演示](https://soosdsgzc.github.io/classbee/#sample) | React 19、内嵌 JavaScript、浏览器页面状态 | 内置卷、批量确认、异常复核、已确认卷统计。刷新重置 |
| [团队 UI v24](https://github.com/class-bee/ClassBee/releases/tag/classbee-ui-v24) | 解压后打开离线 HTML | 本次工作台界面与交互，演示数据和预设回答 |
| [团队源码](https://github.com/class-bee/ClassBee#readme) | Python 本机服务、Swift、Apple Vision、前端页面 | 本机环境下的试卷识别、名单关联、复核与归档 |

UI v24 是一次界面发布，未替换团队本机服务。识别组件和归档逻辑的代码入口见[技术详解与两条数据流](classbee/architecture.md)。

<details>
<summary>目录结构 · 团队本机工作台源码</summary>

```text
ClassBee/
├── start.sh / server.py          本机启动与 HTTP 服务
├── static/                       工作台网页与示例
├── native/                       Swift 识别组件
├── backend/                      错题关联与归档
├── contracts/                    结构化结果约束
├── roster.py / learning.py       班级名单与学情统计
├── tests/                        团队测试
└── docs/                         团队设计与验收记录
```

</details>

## 快速开始

1. **只体验流程**　直接打开[六份示例卷](https://soosdsgzc.github.io/classbee/#sample)，无需账户、密钥或学生资料。
2. **离线看界面**　下载[团队发布的 ZIP](https://raw.githubusercontent.com/class-bee/ClassBee/14d728ae036b584f8095b64f45a52691dac66876/%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC/%E5%B0%8F%E4%BC%B4ClassBee-%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC.zip)，解压后打开 `小伴ClassBee-最新版本.html`。
3. **运行本机识别**　跟随[团队启动说明](https://github.com/class-bee/ClassBee#readme)。本机服务要求 Python 3.9 或更高版本，完整识别需要 macOS 和 Xcode Command Line Tools。建议先用内置示例。

## 验收与来源

本页核对的是公开演示从录入到学情分析的操作结果。样例中的异常数量、均分和错误率只描述这两批试卷，不能用于推算真实识别准确率。

[操作验收与计算](classbee/verification.md) · [团队功能设计](https://github.com/class-bee/ClassBee/blob/main/docs/功能设计.md) · [团队验收记录](https://github.com/class-bee/ClassBee/blob/main/docs/验收记录.md) · [界面与标识许可](../assets/projects/ClassBee-LICENSE.txt) · [返回主页](../README.md)
