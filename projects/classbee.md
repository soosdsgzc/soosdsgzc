<div align="center">

# ClassBee · 伴学

**从一叠批改卷里，找出下一节课最值得讲的那道题。**

团队项目 · 全流程参与 · 中小学教师学情分析

[项目仓库](https://github.com/class-bee/ClassBee) · [使用说明](https://github.com/class-bee/ClassBee#readme) · [版本记录](https://github.com/class-bee/ClassBee/releases) · [返回主页](https://github.com/soosdsgzc)

<img width="710" src="../assets/projects/classbee.png" alt="ClassBee 标识和试卷、统计、课堂讲解三幅项目插画">

</div>

## 为什么从批改卷出发

老师已经在卷面上画过红叉、写过扣分。准备讲评时，还得重新统计哪一道错得最多、谁连续错了两次。ClassBee 把这些标记关联回题目，再按学生、题目和知识点组织起来。

我参与了团队从需求梳理、试卷处理到学情展示与验收的全过程。这里重点介绍其中一个产品判断：系统在什么地方需要停下来，给老师一次核对的机会。

## 一次讲评怎么准备

假设老师要讲一份分数练习。以下为虚构示例。

| 看到的现象 | 老师下一步可以做什么 |
| --- | --- |
| 第 4 题有 8 份错误记录 | 回到原题，看具体是通分、计算还是读题出了问题 |
| 同一学生两次在通分题失分 | 打开个人档案核对历史记录，安排针对性练习 |
| 一张卷子的姓名和学号不匹配 | 单独核对这张卷子，其他人的记录继续处理 |

同一个红叉可能靠近两道题。如果识别结果直接写入档案，后面整张统计表都会受影响。所以流程里保留了对照原卷、修改题号和确认归档的步骤。

## 快速体验

1. 从[团队仓库](https://github.com/class-bee/ClassBee)下载项目。只想看设计时，打开仓库里的 `竞演/Ink-Portfolio.html`。
2. 想试用工作台时，在项目目录按下方命令启动本机服务。
3. 选择示例班和示例卷，依次核对空白卷题号、批改标记和学生匹配结果。
4. 确认归档后，从班级总览进入一道错题，再打开学生档案。检查能否回到支持这条判断的原题。

```sh
git clone https://github.com/class-bee/ClassBee.git
cd ClassBee
./start.sh --open
```

## 环境与限制

| 需求 | 条件 |
| --- | --- |
| 浏览展示页 | 浏览器。部分演示资源需联网加载 |
| 启动本机工作台 | Python 3.9 或以上，默认地址为 `http://127.0.0.1:8765` |
| 完整试卷识别 | macOS、Xcode Command Line Tools 和端侧识别组件 |

**一定要接在线模型吗？** 可以先用内置示例。部分题型有本地规则。如需在线能力，应先核对将发送的内容和授权范围。

**如何保护学生资料？** 公开演示请用示例班和模拟试卷。不要把真实名单、手写卷面和本地档案提交到公开仓库。

[功能设计](https://github.com/class-bee/ClassBee/blob/main/docs/功能设计.md) · [验收记录](https://github.com/class-bee/ClassBee/blob/main/docs/验收记录.md) · [团队项目许可](../assets/projects/ClassBee-LICENSE.txt)

封面使用团队[展示页](https://github.com/class-bee/ClassBee/blob/main/竞演/Ink-Portfolio.html)中的标识与插画重新排版。
