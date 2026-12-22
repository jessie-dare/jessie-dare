# 代谢图谱 · Metabolism Atlas

我用 Mermaid 和 Markdown 把糖、脂肪与氨基酸代谢画成一张可以查阅的网络。沿着箭头追踪碳骨架，点开反应就能查看反应式、碳收支和课件出处。

**[在线打开代谢图谱](https://jessie-dare.github.io/metabolism-flowcharts/)**　·　[项目仓库](https://github.com/jessie-dare/metabolism-flowcharts)　·　[下载交互版 HTML](https://github.com/jessie-dare/metabolism-flowcharts/raw/refs/heads/main/docs/index.html)　·　[使用说明](https://github.com/jessie-dare/metabolism-flowcharts/blob/main/renderer/README.md)

| [Flowcharts · 流程图渲染](https://jessie-dare.github.io/metabolism-flowcharts/) | [Markdown · 文档预览](https://jessie-dare.github.io/metabolism-flowcharts/#markdown) |
| --- | --- |
| 从 **5 张图、134 条连线** 看代谢途径如何衔接。 | 从 **73 个节点、64 篇反应说明** 查找底物、产物和酶。 |
| [代谢总览](https://github.com/jessie-dare/metabolism-flowcharts#map-1) · [糖酵解与糖异生](https://github.com/jessie-dare/metabolism-flowcharts#map-2) · [三羧酸循环与呼吸链](https://github.com/jessie-dare/metabolism-flowcharts#map-3) · [氨基酸代谢](https://github.com/jessie-dare/metabolism-flowcharts#map-4) · [脂肪代谢](https://github.com/jessie-dare/metabolism-flowcharts#map-5) | [按反应查阅](https://github.com/jessie-dare/metabolism-flowcharts/blob/main/edges/README.md) · [按节点查阅](https://github.com/jessie-dare/metabolism-flowcharts/blob/main/nodes/README.md) |

[![代谢图谱交互版截图，左侧选中顺乌头酸酶连线，右侧显示柠檬酸异构化的反应式和碳流说明](https://raw.githubusercontent.com/jessie-dare/metabolism-flowcharts/main/assets/atlas.png)](https://jessie-dare.github.io/metabolism-flowcharts/)

**柠檬酸变成异柠檬酸时，少了一个碳吗？** [R21 异构化](https://github.com/jessie-dare/metabolism-flowcharts/blob/main/edges/柠檬酸--异柠檬酸.md)保留全部六个碳，到下一步 [R22 氧化脱羧](https://github.com/jessie-dare/metabolism-flowcharts/blob/main/edges/异柠檬酸--α-酮戊二酸.md)才释放 CO₂。

在线版支持点击箭头查看反应、搜索酶名和缩放图谱。下载 HTML 后也可以离线阅读。
