# 小伴 ClassBee · 界面演示与本机识别

[返回项目](../classbee.md) · [核对六份示例卷](verification.md) · [团队仓库](https://github.com/class-bee/ClassBee)

## 这两条路径如何区分

```mermaid
flowchart TD
    subgraph Demo[公开界面演示]
        D[内置六份虚构试卷] --> M[模拟识别和预置疑点]
        M --> U[复核名单]
        U --> B[批量确认四份]
        U --> F[对照原卷逐份确认两份]
        B --> A[只汇总已确认记录]
        F --> A
        A --> G[随堂练习的学情分析]
    end
    subgraph Local[团队本机工作台]
        T[空白卷与班级名单] --> K[核对题号和知识点]
        P[批改卷照片] --> O[本机识别与名单匹配]
        K --> R[对齐原题和批改位置]
        O --> R
        R --> H[教师复核后归档]
        H --> L[逐题统计与学生记录]
    end
```

在线页面不会把示例卷送到团队服务。想看离线界面，请使用 [UI v24 发布包](https://github.com/class-bee/ClassBee/releases/tag/classbee-ui-v24)。需要识别组件时，再按团队仓库的本机步骤启动。

## 公开演示怎样处理一批试卷

| 环节 | 输入与处理 | 输出与约束 |
| --- | --- | --- |
| 入口 | `#sample` 直接进入录入界面，保留默认班级和空白试卷名 | 以「随堂练习」新建一批示例卷 |
| 模拟识别 | 在页面内生成六份虚构记录，前两份附带不同疑点 | 每份仍需确认，异常和低分分开记录 |
| 批量操作 | 只选择无异常的待核记录 | 本例四份可归档，异常卷留在列表里 |
| 人工复核 | 对着试卷检查总分、标记与错题位置 | 逐张确认，随堂练习的待复核数量减少 |
| 汇总 | 按本次试卷中已确认的记录统计 | 显示参与份数、平均分、优秀率、及格率和错题分布 |

[在线版文件](https://github.com/soosdsgzc/soosdsgzc.github.io/tree/main/classbee) 包含工作台和示例界面。内嵌前端使用 React，页面限制外部数据连接，状态保留在当前页面中。刷新后回到初始演示。在线入口关闭文件与扫码导入。

## 团队本机代码怎么读

以下链接指向团队主分支，用于了解真实本机流程的职责。主分支与 v24 离线 UI 分别维护。

| 模块 | 代码位置 | 需要解决的问题 |
| --- | --- | --- |
| 本机服务 | [start.sh](https://github.com/class-bee/ClassBee/blob/main/start.sh) · [server.py](https://github.com/class-bee/ClassBee/blob/main/server.py) | 在本机启动 Python 服务并提供页面和接口 |
| 题目与试卷 | [static](https://github.com/class-bee/ClassBee/tree/main/static) | 提供网页、模板与示例试卷 |
| 图像识别 | [native](https://github.com/class-bee/ClassBee/tree/main/native) | 通过 Swift 和 Apple Vision 读取卷面信息 |
| 身份关联 | [roster.py](https://github.com/class-bee/ClassBee/blob/main/roster.py) | 维护名单，与识别出的姓名和学号核对 |
| 错题与归档 | [backend](https://github.com/class-bee/ClassBee/tree/main/backend) · [contracts](https://github.com/class-bee/ClassBee/tree/main/contracts) | 将批改标记与原题关联，约束结构化结果 |
| 学情数据 | [learning.py](https://github.com/class-bee/ClassBee/blob/main/learning.py) | 汇总知识点和已归档学习记录 |

名字、学号不一致或照片模糊时，老师需要核对原图。在线演示中两张带标记的卷子用于体验人工复核，并没有通过这条本机识别路径。

## 版本依据

界面以 [classbee-ui-v24](https://github.com/class-bee/ClassBee/releases/tag/classbee-ui-v24) 为准，对应 [14d728a](https://github.com/class-bee/ClassBee/commit/14d728ae036b584f8095b64f45a52691dac66876)。本机运行和测试以[团队 README](https://github.com/class-bee/ClassBee#readme)为准。请只用内置样例复现本文。
