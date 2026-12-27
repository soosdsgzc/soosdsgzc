<div align="center">

# 晴野方块

**带上绒尾狐，沿着湖边找一块空地，搭出第一间小屋。**

单人 3D 沙盒 · 电脑键鼠 · 本地存档

[在线试玩](https://soosdsgzc.github.io/qingye/?v=00232cc86f01) · [下载离线版](https://github.com/soosdsgzc/sunnyfield-blocks/releases/download/qingye-20261226/sunnyfield-20261226.html) · [项目源码](https://github.com/soosdsgzc/sunnyfield-blocks) · [返回主页](https://github.com/soosdsgzc)

<a href="https://soosdsgzc.github.io/qingye/?v=00232cc86f01"><img width="710" src="../assets/projects/field.png" alt="清晨的朝露原野，手持草地方块，左下方是九格物品栏，右上方显示采集进度"></a>

</div>

## [12 月 26 日版](https://github.com/soosdsgzc/sunnyfield-blocks/releases/tag/qingye-20261226) · 清爽界面

九格物品栏移到左下角，右上角显示时间、方位和任务。按 **−** 收起任务，按 **+** 或 **=** 展开。潜水时，氧气会出现在左上角。挖掘、放置和找路时，可以看清准星下方的地面。

<details>
<summary>看看任务收起后和潜水时的界面</summary>

收起任务后，右上角还会显示当前目标。按加号可以查看路线和进度。

![手持木剑与盾牌，右上角只留下一行采集目标](https://raw.githubusercontent.com/soosdsgzc/sunnyfield-blocks/main/docs/hud.png)

潜到水下，左上角多了一条氧气槽。按空格浮回水面。

![水下的气泡和左上角的氧气指示](https://raw.githubusercontent.com/soosdsgzc/sunnyfield-blocks/main/docs/dive.png)

</details>

## 第一次怎么玩

1. 在电脑浏览器里[打开游戏](https://soosdsgzc.github.io/qingye/?v=00232cc86f01)，点击「新建世界」。给冒险家起名，选择服装和伙伴。
2. 进入世界设置。第一次建议选「和平探索」，按下 1–9 或滚动鼠标滚轮切换物品。
3. 找一块平地，采集材料，放下第一排方块。给门留一个缺口，绕到屋外看看朝向。
4. 按 Esc 打开菜单，离开前检查存档。换浏览器、换设备或清理数据前先导出世界。

## 三种玩法

| 模式 | 适合想做的事 | 可以从这里开始 |
| --- | --- | --- |
| 和平探索 | 慢慢认识世界 | 带着伙伴散步，收集材料，搭出落脚点 |
| 生存冒险 | 在资源有限时做决定 | 留意体力与补给，安排外出和返程 |
| 自由创造 | 专心设计建筑 | 用无限材料试屋顶形状，飞到高处看整体布局 |

## 常用操作

| 操作 | 按键 |
| --- | --- |
| 移动和环顾 | W A S D 和鼠标 |
| 跳跃 | 空格 |
| 采集与放置 | 左键采集，右键放置或互动 |
| 选方块与背包 | 滚轮或数字 1–9，E 打开背包 |
| 切换视角 | V |
| 查看手记 | J |
| 收起或展开任务 | − 或 + |
| 暂停和设置 | Esc |

## 为什么做成单文件

游戏把渲染、纹理、声音和世界生成所需资源放进一个 HTML 文件。下载后可以在电脑浏览器里离线打开，无需注册。想把世界带走，还要另行导出存档。

**手机能玩吗？** 目前按键盘和鼠标设计，建议用电脑。移动端可以查看项目介绍。

**重新打开为什么没有上次的世界？** 世界存在当前浏览器里。电脑上的 HTML 和网站使用不同的存档空间。先在原入口导出世界，再从新入口的主菜单点「导入世界」。

**技术与许可**　使用 Three.js 渲染，借助 Web Worker 处理世界生成。[发布文件](https://github.com/soosdsgzc/sunnyfield-blocks/blob/main/index.html)内附第三方许可说明。
