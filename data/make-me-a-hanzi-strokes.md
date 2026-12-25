---
title: "Make Me a Hanzi 汉字结构与笔顺矢量数据"
summary: "常用繁简汉字的读音、部件分解、释义及逐笔 SVG 路径数据，支持笔顺和结构可视化。"
canonical_url: "https://github.com/skishore/makemeahanzi"
publisher: "Shaunak Kishore（Make Me a Hanzi）"
modality: "multimodal"
access_level: "open"
tags: [汉字, 笔顺, 部件, SVG, 汉字教育]
---

# Make Me a Hanzi 汉字结构与笔顺矢量数据

对于汉字学习者，认识一个字既意味着知道它怎么读、是什么意思，也意味着知道它由哪些部件组成、如何一笔一笔写出来。汉字字体通常只提供最后的轮廓，而 Make Me a Hanzi 把常用汉字的词典信息、部件结构与逐笔绘制所需的矢量路径整理成开放资料。它并不以书法风格为主要对象，更像是供数字汉字教育产品使用的一套基础素材。

## 两种数据，用一个汉字连接

发布者将主要资料分为 dictionary.txt 和 graphics.txt，实际读取每个文件均为逐行 JSON、9,574 条记录。前一份含拼音、释义、部首、部件分解和 etymology 等可选信息；后一份含 strokes 与 medians，分别保存逐笔的矢量轮廓及近似中轴坐标，用于描画和顺序展示。两者不是完全同类的数据，也采用不同许可证。

以“休”为例，dictionary.txt 中拼音为 xiū，结构标为 ⿰亻木，部首是亻；matches 数组中前两笔对应第一个部件，后四笔对应第二个部件。graphics.txt 中则保存了六条笔画轮廓与相应中轴。这不仅可以呈现最后的完整字形，还可以给不同部件着色、制作按笔顺逐步出现的练习，或者根据中轴设计描写轨迹。

该示例同时说明了几个字段之间的区别：部件分解表示字形的组合结构；笔画轮廓用于表现字形；中轴是为了描画而提供的几何路径，不能由此推断书写者实际的速度、提按或笔锋变化。

## 适合开发工具，但不是一部古文字史

这份资源适合汉字教学应用、部首检索、入门结构可视化以及笔顺演示。如果制作字形演变的历史专题，还需要不同年代的真实字形材料；如果制作书法教学工具，也不能将字体路径直接当作名家实际运笔过程。仓库中的 etymology（字源）说明更适合提供理解字形的提示，正式的古文字论证仍需核查字书与出土文献。

实际文件中个别字形未填拼音，数字化应用不能假设每个对象的字段都完整。尤其要注意两个文件的许可不同：在应用中分发字典或字形素材时，应分别遵守各自许可证，而不是套用一个统一许可。

## 下载与使用

- **规模和格式：**实读 dictionary.txt 与 graphics.txt 各 9,574 行 JSON，约 2.57 MB、30.78 MB；另有实验性的动画 SVG 压缩包。
- **入口：**[源仓库](https://github.com/skishore/makemeahanzi)，依汉字字段关联两表。
- **许可：**[COPYING](https://github.com/skishore/makemeahanzi/blob/master/COPYING) 规定 dictionary.txt 为 LGPL v3 或更新版本；graphics.txt 与动画 SVG 为 Arphic Public License。两者不得当成同一授权或直接视为 CC0。
