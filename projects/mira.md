<div align="center">

<img src="../assets/logos/mira.svg" width="74" alt="映造 MIRA">

# 映造 · 只改了一罐面霜的阴影，要重发 40 张图吗？

**产品复盘**　·　[实景试摆 ↗](https://soosdsgzc.github.io/mira/)　·　[项目说明](https://github.com/soosdsgzc/mira#readme)　·　[技术实现](https://github.com/soosdsgzc/mira/blob/main/docs/architecture.md)　·　[验收记录](https://github.com/soosdsgzc/mira/blob/main/docs/verification.md)<br>
<sub>项目更新于 2026-12-29 20:16（北京时间）</sub>

</div>

运营手里已经有 20 款商品的方图和竖版。现在只想把一张面霜图的阴影调淡。再发一个装着 40 张图的压缩包，对方得先判断哪张变了，再确认其他图还能不能用。

我把这个问题拆成两次判断。**哪几张需要人重新看？看完以后，哪几个文件需要替换？**

## 先看松枝挡住了什么

[打开试摆页](https://soosdsgzc.github.io/mira/)，把香氛换成栖木面霜，选「竖版 3:4」，把罐子往右下拖一段。同一枝松针，放在高瓶旁边能衬托瓶身，挪到矮罐前却可能遮住标签。

![面霜被拖到右下方，画布标出底部压线和松枝遮挡标签的位置](https://raw.githubusercontent.com/soosdsgzc/mira/main/docs/warning.png)

这时要给用户一个能立刻试的动作。点「落回摆放线」，看看提醒是否消失。也可以移开前景，保留自己选的构图。保护框只说明这里值得检查，最终能不能看清，还是要看图。

## 为什么先看六张

高瓶看上沿，矮罐看标签，礼盒看边角。每种外形做方图和竖版各一张，就能同时看到换商品和换画幅带来的影响。比如竖版看起来舒服的留白，换成方图可能已经挤到瓶盖了。

![三种外形各有方图和竖版，六张试样并排对照](https://raw.githubusercontent.com/soosdsgzc/mira/main/docs/proof.png)

在线版在这一步就可以下载选中的 JPG。本机工作台还会等人确认这组试样，再把同一套布景用到余下 17 款，逐张检查另外 34 张。

## 从 40 张到 1 张

这次用练习商品做了一个对照。先让 40 张全部通过，保存完整包。接着从审稿台打开栖木面霜的**方图**，只把「这张的阴影」从 89% 调到 49%。

| 观察点 | 这次看到了什么 |
| --- | --- |
| 谁要重新看图 | 39 张保留通过状态。只有面霜方图需要复审，同款竖版不受影响 |
| 对方要替换什么 | 补发包只含一张 JPG，以及清单和替换说明。沿用原文件夹和文件名 |
| 原来的文件还在吗 | 从交付记录重下第一次完整包，两次下载逐字节一致 |

![交付记录保留原完整包和单张补发包](https://raw.githubusercontent.com/soosdsgzc/mira/main/docs/delivery.png)

重新审核是为了确认画面，补发是为了让接收方拿到正确的文件。调整保护框后可能需要重新看图，但如果导出的 JPG 和文件路径都没变，运营就无须替换。反过来，即使像素没变，货号改了，文件放在哪里也得写进清单。

[查看完整工作流](https://raw.githubusercontent.com/soosdsgzc/mira/main/docs/workflow.svg)　·　[在本机复现交付](https://github.com/soosdsgzc/mira#快速开始)　·　[下载离线试摆包](https://github.com/soosdsgzc/mira/releases/download/v0.7.0/MIRA-0.7.0-offline.zip)
