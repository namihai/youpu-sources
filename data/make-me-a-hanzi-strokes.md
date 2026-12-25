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

一张汉字图片能告诉我们它长什么样，却不一定能告诉我们每一笔该怎么写、哪个部件属于哪里。Make Me a Hanzi 将词典数据和笔画轮廓分为两个文件，用相同汉字键关联起来。

实际读取“休”的字典记录，可见拼音、部首亻、结构“⿰亻木”及笔画对应部件的信息；图形文件则给出 6 条笔画路径和各自的中轴坐标。因而不仅能画完整的字，也可以按笔顺显示、单独高亮部件。这里的轮廓来自字体数据，不是书法家的真实运笔轨迹。

它适合汉字教学、字形拆解与笔顺动画；对于古文字演变、书法笔墨质感和地区间笔顺规范差异，需要其他经过针对性整理的资料。

## 下载与使用

- **规模和格式：**实读 dictionary.txt 与 graphics.txt 各 9,574 行 JSON，约 2.57 MB、30.78 MB；另有实验性的动画 SVG 压缩包。
- **入口：**[源仓库](https://github.com/skishore/makemeahanzi)，依汉字字段关联两表。
- **许可：**[COPYING](https://github.com/skishore/makemeahanzi/blob/master/COPYING) 规定 dictionary.txt 为 LGPL v3 或更新版本；graphics.txt 与动画 SVG 为 Arphic Public License。两者不得当成同一授权或直接视为 CC0。
