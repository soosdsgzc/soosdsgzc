<div align="center">

<img alt="晴野方块" src="../assets/logos/qingye.svg" width="60">

# 晴野方块 · 什么时候该把任务收起来？

**产品复盘**　·　[电脑试玩 ↗](https://soosdsgzc.github.io/qingye/?v=00232cc86f01)　·　[项目说明](https://github.com/soosdsgzc/sunnyfield-blocks#readme)　·　[技术实现](https://github.com/soosdsgzc/sunnyfield-blocks/blob/main/docs/architecture.md)　·　[验收记录](https://github.com/soosdsgzc/sunnyfield-blocks/blob/main/docs/verification.md)<br>
<sub>项目更新于 2026-12-27 19:55（北京时间）</sub>

</div>


在湖边搭小屋，玩家有时候想知道还差几块木头，有时候只想看日出。任务卡在前一种时候是路标，到了后一种时候就会挡住风景。

![朝露原野的湖边，物品栏靠左下，目标在右上](../assets/projects/field.png)

## 把三件事分开放

| 玩家正在做什么 | 画面保留什么 | 如何验证 |
| --- | --- | --- |
| 对准地面，准备放方块 | 左下九格物品栏，中央留出准星周围的地面 | 滚轮选中物品，查看落点 |
| 沿着岸边散步 | 当前目标可以缩成一行 | 按 − 收起，按 + 或 = 恢复详情 |
| 潜入湖底 | 氧气槽出现在左上角 | 看见氧气下降后，按住空格浮上来 |

[对照收起后的任务卡](https://raw.githubusercontent.com/soosdsgzc/sunnyfield-blocks/main/docs/hud.png) · [查看水下氧气槽](https://raw.githubusercontent.com/soosdsgzc/sunnyfield-blocks/main/docs/dive.png)

## 离线以后，小屋还在吗

打开 HTML 能开始游戏。要接着上一次的建筑继续玩，还需要那个世界的进度。玩家从网页换到离线文件时，最容易误以为下载程序就能带走小屋。

![同入口从世界列表继续，换入口则导出和导入世界](https://raw.githubusercontent.com/soosdsgzc/sunnyfield-blocks/main/docs/workflow.svg)

所以暂停菜单把「保存世界」和「导出世界备份」分开，主菜单提供「导入世界」。导入后新世界带「导入」标记，原记录留在列表中，玩家有机会分别进去查看。

## 一个小改动怎样影响下一次打开

程序根据种子和地形版本恢复基础地形，再把玩家改动放回原来的坐标。旧存档升级时保留原有地形规则。想验证这一点，可以在区块边界搭一面墙，记下背包数量，保存、重开并从备份导入，检查墙两侧和物品。

[12 月 26 日版](https://github.com/soosdsgzc/sunnyfield-blocks/releases/tag/qingye-20261226) · [常用操作](https://github.com/soosdsgzc/sunnyfield-blocks#常用操作) · [真实导入结果](https://raw.githubusercontent.com/soosdsgzc/sunnyfield-blocks/main/docs/import.png)

当前版本面向电脑键鼠，单人本地游玩。浏览器之间没有云存档同步。

[查看完整操作动图](https://raw.githubusercontent.com/soosdsgzc/sunnyfield-blocks/main/docs/demo.gif) · [回到精选项目](../README.md)
