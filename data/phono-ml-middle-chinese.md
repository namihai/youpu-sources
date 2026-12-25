---
title: "PHONO-ML 中古汉语广韵音系拟音数据"
summary: "依据《广韵》音韵资料自动重建中古汉语拟音，以字—读音、字聚合和拟音聚合三张 CSV 发布。"
canonical_url: "https://github.com/alxdrdelaporte/PHONO-ML_database"
publisher: "Guillaume Jacques、Alexander Delaporte（CNRS CRLAO）"
modality: "tabular"
access_level: "open"
tags: [中古汉语, 广韵, 音韵学, 反切, CSV]
---

# PHONO-ML 中古汉语广韵音系拟音数据

如果希望知道《广韵》中哪些字被归入同一音节，而不只查询现代普通话读音，PHONO-ML 提供了一套可计算的中古汉语拟音表。研究者使用《广韵》资料，按 Baxter 和 Jacques 的规则生成转写结果。

实读匹配表可见“東”的拟音为 tuwng，反切是德紅，另列音韵地位，旁边“菄”也对应同一读音。数据有三种观察方式：字与读音逐对存储、按汉字聚合、按读音聚合。它们是同一批资料的三个索引，不能将三表记录数相加算作不同汉字。

适合中古音查询、诗文押韵研究的辅助资料以及历史语言学数据对照。作者只对相当一部分结果作过比照，自动生成的拟音仍可能有误；它并不是古人发音的录音，也不能代替训诂和版本考证。

## 下载与使用

- **规模：**103cd73 快照，26,224 字—拟音对，20,276 个汉字，3,880 个按拟音聚合的数据行。
- **格式与下载：**[原仓库](https://github.com/alxdrdelaporte/PHONO-ML_database) 三个 CSV，文件合计约 2.4 MB；[DOI 存档](https://doi.org/10.5281/zenodo.17349142)。
- **许可：**CC BY 4.0；生成规则依据和原字书版本详见 README。
