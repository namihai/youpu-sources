---
title: "甲骨文AI研究开放资源索引（Open-Oracle）"
summary: "持续整理甲骨文识别、检索、缀合、释读等任务的研究论文、数据门户、代码和基准入口。"
canonical_url: "https://github.com/Yuliang-Liu/Open-Oracle"
publisher: "Yuliang-Liu（GitHub）"
modality: "multimodal"
access_level: "open"
tags: [古文字, 甲骨文, 研究资源导航, 语料库]
---

# 甲骨文AI研究开放资源索引（Open-Oracle）

如果想开展计算机辅助甲骨文研究，首先需要厘清研究目标：在完整拓片上定位字，与辨认已经裁出的字、寻找能够接合的甲骨残片、判断未释字的可能释读，是几种不同的问题，所需的数据和评价方法也不同。Open-Oracle 将这个领域中分散的论文、数据集、模型与代码入口按研究方向汇集起来，适合作为进入研究领域的索引，而不是一份单独的数据集。

在 [README](https://github.com/Yuliang-Liu/Open-Oracle) 中，近期研究与数据集及基准分别列出，并设立更详细的 [PAPERS.md](https://github.com/Yuliang-Liu/Open-Oracle/blob/main/PAPERS.md) 论文目录。以数据条目为例，HUST-OBC 指向已释与未释的单字图像；EVOBC 连接不同历史书体的字形；OBIMD 则包含完整拓片、摹本与阅读顺序。把它们放在同一研究地图中，能帮助读者快速判断哪些材料有可能回答自己的问题，而不会把规模不同的数据当成同一类型比较。

索引还纳入了基于既有语料的后续复核工作，例如 OBIMD 的独立标注审阅。此类工作可以用来追踪争议记录，但提出修订并不意味着数据原发布方已经接受了意见。读者需要进入相应发布页面，核对原始论文、追加说明和实际文件，并留意某些新研究可能仅有论文或预告，尚无公开数据。

## 获取与使用

- **版本：**README 自标最近更新为 2026-12-25，本次于 2026-12-30 读取核对。
- **内容：**[GitHub 研究目录](https://github.com/Yuliang-Liu/Open-Oracle)，[论文索引](https://github.com/Yuliang-Liu/Open-Oracle/blob/main/PAPERS.md)。此条目提供资源导航，不对应独立语料包；没有统一图像数量、下载体积或文件格式。
- **访问：**索引可以公开阅读，各链接上的论文、代码、数据文件是否实际开放，以及下载、引用、再分发或商用许可，应分别按原发布者的说明判断；索引未为第三方数据提供统一的再利用授权。
