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

**想从南宋临安史料中找出「哪座桥挨着哪个坊市」时，这份数据比普通地名表多给了一层证据：原句里把两个地名连起来的关系。** 它的强项是从文本里抽关系，地图定位要用另一套资料。

## 数据怎么来的、下载到什么

- 训练、验证和同来源测试按书卷划分，文献包括《乾道临安志》《咸淳临安志》《梦粱录》《武林旧事》等；《舆地纪胜》卷一、卷二单独用于独立来源测试。
- 发布方统计 4,920 句，标注 24 类地理实体和 34 类关系，例如桥梁、园林、官署以及隶属、相邻、方位关系。
- 提供按句或段组织的 JSON、JSONL，以及类别表、来源映射和标注指南。
- 获取：从 [Zenodo 版本记录](https://zenodo.org/records/18974471) 下载 `GEPR-LINAN.zip`（约 2.2 MB），也可浏览[作者仓库](https://github.com/tornadoboys/GEPR-LINAN)。
- 许可：[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)，使用时注明作者和版本。

## 从史料到可核对的关系图

先在字符索引版里抽一种关系（如相邻），从关系两端的字符跨度回取实体，并通过 `mappings/` 的句、段、文档 ID 回看上下文。每条边同时保存原句和书卷编号；同一关系被不同书提及，先分别留下出处，核过同名异地再合并。标注关系的方向应按 [作者数据说明和论文](https://www.nature.com/articles/s41597-026-07527-2) 核对，不能用两词出现的先后猜方向。

如果要评估模型，分别报同来源测试和《舆地纪胜》的独立来源测试成绩，不要把两者混成一个分数：前者能检验熟悉文献中的效果，后者才更接近换一本书后还能否工作。

## 数据结构与使用边界

文本跨度版 JSON 给出原句、实体和关系；字符索引版 JSON 和段落版 JSONL 的索引基准不同，转换前请查阅作者的字段文档。它适合做古汉语实体识别、关系抽取和历史地理知识图谱，不是带经纬度的 GIS 图层，也不是临安全域的完整地名录。作者采用机器预标注再人工校订的流程，报告了可能的锚定偏差。

## 引用

Zhang, C., Zhong, F., Chen, Z., Wu, W., & Pan, D. (2026). *A dataset of geographic entities and relationships from Song Dynasty texts on Lin'an*. Zenodo. DOI: 10.5281/zenodo.18974471。
