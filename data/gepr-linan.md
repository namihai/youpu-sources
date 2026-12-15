---
title: "南宋临安地理实体与关系标注数据集（GEPR-LINAN）"
summary: "以宋代临安相关古籍为基础，提供地理实体和空间、语义关系的古汉语标注。"
canonical_url: "https://doi.org/10.5281/zenodo.18974471"
publisher: "Chi Zhang、Fengchen Zhong、Zuohui Chen、Wei Wu、Debao Pan"
modality: "text"
access_level: "open"
tags: ["南宋", "杭州", "临安", "古籍", "历史地理", "命名实体识别", "关系抽取", "CC BY 4.0"]
---

# 南宋临安地理实体与关系标注数据集（GEPR-LINAN）

## 要点

- 覆盖《乾道临安志》《咸淳临安志》《梦粱录》《武林旧事》等文献；另将《舆地纪胜》相关卷作为独立测试来源。
- 发布方统计 4,920 句，标注 24 类地理实体和 34 类关系，例如桥梁、园林、官署以及隶属、相邻、方位关系。
- 提供按句或段组织的 JSON、JSONL，以及类别表、来源映射和标注指南。
- 获取：从 [Zenodo 版本记录](https://zenodo.org/records/18974471) 下载 `GEPR-LINAN.zip`（约 2.2 MB），也可浏览[作者仓库](https://github.com/tornadoboys/GEPR-LINAN)。
- 许可：[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)，使用时注明作者和版本。

## 数据结构与使用边界

文本跨度版 JSON 给出原句、实体和关系；字符索引版 JSON 和段落版 JSONL 的索引基准不同，转换前请查阅作者的字段文档。它适合做古汉语实体识别、关系抽取和历史地理知识图谱，不是带经纬度的 GIS 图层，也不是临安全域的完整地名录。作者采用机器预标注再人工校订的流程，报告了可能的锚定偏差。

## 引用

Zhang, C., Zhong, F., Chen, Z., Wu, W., & Pan, D. (2026). *A dataset of geographic entities and relationships from Song Dynasty texts on Lin'an*. Zenodo. DOI: 10.5281/zenodo.18974471。
