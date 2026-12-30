---
title: "甲骨文特征演化数据集（EVOBC）"
summary: "按现代汉字标签关联甲骨文、金文、篆书、春秋文字、战国文字与隶书的古字形图像与索引。"
canonical_url: "https://github.com/RomanticGodVAN/character-Evolution-Dataset"
publisher: "Haisu Guan、Jinpeng Wan 等研究团队"
modality: "image"
access_level: "open"
tags: [甲骨文, 古文字演化, 汉字字形, 金文, 篆书, EVOBC]
---

# 甲骨文特征演化数据集（EVOBC）

甲骨文、金文和篆书中的“安”字，在形态上能看出怎样的联系？EVOBC 将来自不同古文字著录与数字资源的单字图像，以现代汉字类别为索引，方便跨书体寻找对应材料。它与单一时期的识别库不同，主要价值在于让同一字头的不同历史字形在同一数据结构下比较。

[研究团队论文](https://arxiv.org/abs/2401.12467)报告 229,170 张字形图片、13,714 个现代汉字类别，项目使用六种时期或书体标签。根据实际读取的[作者图像索引](https://raw.githubusercontent.com/RomanticGodVAN/character-Evolution-Dataset/main/List_of_EVOBC.json)，甲骨文 75,681 张、金文 47,314 张、篆书 13,434 张、春秋文字 9,131 张、战国文字 80,042 张、隶书 3,568 张。并非所有字都有完整历史链条，13,714 个索引条目只有 516 个覆盖全部六种标签，且 2 个索引条目无图像记录。

## 同一个字，在索引里怎样组织？

以“安”（ID `02363`）为例，索引中包含 55 张甲骨文、26 张金文、2 张篆书、6 张春秋文字、163 张战国文字及 1 张隶书记录。其中 `02363_Book_BI_1.png` 是标作金文的书籍来源样本。每个条目保存字头、编号和对应图像文件清单，图像还包含来源和时期编码；另有 `Key&Value.json` 建立编号与字头的对应。

同一个标签下的图片可以辅助观察字形差别，但图像数量与时间分布并不均衡；六种标签也有时间重叠，并不是严格连续且互斥的六个历史阶段。分类关联不能直接证明具体字形的演变路线或年代，研究者仍需查原始著录。

## 下载与使用

- **项目说明：**[GitHub](https://github.com/RomanticGodVAN/character-Evolution-Dataset)，[2024 年论文](https://arxiv.org/abs/2401.12467)；已读取作者图像索引（23.25 MB），未下载全量图像。
- **获取：**[Hugging Face](https://huggingface.co/datasets/HaisuGuan/EVOBC/tree/main)列不同语言命名的 Data-CN.zip（约 4.94 GB）和 Data-EN.zip（约 5.10 GB）。[Figshare v4](https://figshare.com/articles/figure/Data-EN_7z/24979983)另归档 Data-EN.7z；这是同一项目的相关归档，不等同于 HF ZIP，不应把文件体积或样本数相加。
- **许可：**作者 GitHub 和 Hugging Face 声明 CC BY-NC-SA 4.0；Figshare v4 标签为 CC BY 4.0。不同入口的说明有冲突，原书籍与网站图片的第三方权利亦须核查，不能据此保证商业再利用。
- **关联条目：**[EVOBC Figshare 归档](https://github.com/namihai/youpu-sources/blob/main/data/chinese-character-evolution-data.md)，不是新的独立数据集。
