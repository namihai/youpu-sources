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

南宋临安的宫城在凤凰山哪一边？[作者的样例](https://github.com/tornadoboys/GEPR-LINAN/blob/main/supplementary/DATA_RECORD.md)保留了这么一句：「大内在凤皇山之东」。表里既标出「大内」和「凤皇山」，也标出谁在谁的东面。读者可以用它找文献里的相对位置，做一张每条关系都附原句的临安示意图。

## 数据怎么来的、下载到什么

- 训练、验证和同来源测试按书卷划分，文献包括《乾道临安志》《咸淳临安志》《梦粱录》《武林旧事》等；《舆地纪胜》卷一、卷二单独用于独立来源测试。
- 发布方统计 4,920 句，标注 24 类地理实体和 34 类关系，例如桥梁、园林、官署以及隶属、相邻、方位关系。
- 提供按句或段组织的 JSON、JSONL，以及类别表、来源映射和标注指南。
- 获取：从 [Zenodo 版本记录](https://zenodo.org/records/18974471) 下载 `GEPR-LINAN.zip`（约 2.2 MB），也可浏览[作者仓库](https://github.com/tornadoboys/GEPR-LINAN)。
- 许可：[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)，使用时注明作者和版本。

## 第一次打开这份数据

先挑一类关系做，例如方位。要的是能回看文字的示意图，一开始不用画精确地图：原句里的相对位置并不提供经纬度。

解压后先看 `LLM/` 下的句子版。每条的 `sentence` 是原句，`relations` 是标出来的关系，`doc_id` 可以在 `mappings/doc_meta.json` 里查到文档信息。把地名做成节点，方向做成带箭头的线，线上附原句和出处。碰上同名地物或不同书说法不一致，先分开保留，不要为了图好看就合成一个点。

## 什么时候需要再核实

如果目的是训练抽取工具，同来源测试与《舆地纪胜》的独立测试要分别报告。前者说明工具能处理相近的书，后者更接近读者换一本书还能不能用。更具体的字段和字符位置算法见[作者论文](https://www.nature.com/articles/s41597-026-07527-2)。

## 引用

Zhang, C., Zhong, F., Chen, Z., Wu, W., & Pan, D. (2026). *A dataset of geographic entities and relationships from Song Dynasty texts on Lin'an*. Zenodo. DOI: 10.5281/zenodo.18974471。
