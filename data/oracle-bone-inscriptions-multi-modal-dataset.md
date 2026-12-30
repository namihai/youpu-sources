---
title: "多模态甲骨文数据集（OBIMD）"
summary: "10,077幅甲骨文拓片及像素对齐摹本，配有字符位置、字形层级、句组和阅读顺序标注。"
canonical_url: "https://huggingface.co/datasets/KLOBIP/OBIMD"
publisher: "KLOBIP / Key Laboratory of Oracle Bone Inscriptions Information Processing"
modality: "multimodal"
access_level: "open"
tags: [甲骨文, 古文字, 图像标注, 多模态, 商代]
---

# 多模态甲骨文数据集（OBIMD）

单独看一个刻痕，很难确定它到底是不是字；放回整片甲骨，结合旁边的刻辞、摹本和卜辞排列，却可能找到新的理解线索。OBIMD 正是为这一类问题而设计的：不把甲骨文仅看成若干孤立的小图，而是保留同一版拓片的图像、对应摹本及刻辞内部的组织关系。

据[2026 年 Scientific Data 数据论文](https://www.nature.com/articles/s41597-026-06967-0)，研究团队取自《甲骨文合集》的 9,913 幅拓片和《殷墟花园庄东地甲骨》的 164 幅拓片，共计 10,077 幅。以原拓片与出版摹本为依据重新绘制像素对齐的摹本，去除不适于字符识别的部分非文字线条，再经预标注、人工整理、专业复核等环节建立文字层级与句组。

## 从甲骨编号找到一笔刻痕

数据论文表 2 给出的实例中，目录编号 `H2` 对应 `h00002.jpg` 的两种图像；其中一个字符框位置是 `558,581,80,218`，在句组内排序号为 5。这样的标注使阅读者可以回到完整图像查看该字的位置，而不是只见裁下的单字。图像记录之下组织句组，再向下组织字符、边界框、主字和子字形等信息。

作者共报告 115,319 个边界框，其中 93,652 个字符框和 21,667 个缺字占位框；另有 21,941 个句组及 4,192 个非句子成分。缺字框并非实存字符，也不能当作 21,667 个已破解的文字。字符的 `Mark` 字段还把残损不可辨、尚有争议、仅见于拓片或仅见于摹本等情形分开。辅助目录提供主字与子字形的映射和现代汉字参考字，但参考字是检索辅助，并不代表最终释读结论。

对于研究卜辞布局、文字检测和阅读顺序的团队，OBIMD 能让算法与整版图像联系起来。不过摹本本身含有整理者的理解，不能代替原始拓片；算法标签也不是权威释文的替代物。

## 下载与使用

- **规模与格式：**[Hugging Face 文件列表](https://huggingface.co/datasets/KLOBIP/OBIMD/tree/main)显示约 858 MB，含 `data.json`（41.7 MB）、`facsimile.zip`（211 MB）、`rubbing.zip`（558 MB）及字形补充材料。已核文件目录、论文实例与 [LICENSE](https://huggingface.co/datasets/KLOBIP/OBIMD/blob/main/LICENSE)，未下载全部图片。
- **许可：**Hugging Face 数据页标注 CC BY 4.0；[作者的 GitHub 数据说明](https://github.com/libang1991/OBIMD#license)另称仅供学术研究，商业用途需特许。两个发布入口对再利用的说明不一致，不能把代码的 MIT 许可直接用于数据。商用、对外再分发及原拓片图像的权利应先核明。
