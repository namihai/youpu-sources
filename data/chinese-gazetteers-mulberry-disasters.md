---
title: "中国地方志桑灾记录数据集"
summary: "从中国地方志中整理的桑树灾害记录，保留灾因、时间、地点、推断坐标和原书页码。"
canonical_url: "https://zenodo.org/records/6591409"
publisher: "Shih-Pei Chen、Qun Che、Dagmar Schäfer"
modality: "tabular"
access_level: "open"
tags: ["地方志", "桑蚕", "农业史", "灾害史", "历史地理", "XLSX", "CC BY 4.0"]
---

# 中国地方志桑灾记录数据集

**研究地方如何记灾，先把「灾害发生在哪里」和「哪部方志把它写进去了」分开。** 同一条桑灾可能在不同书、不同版次被抄录；记录密集的地方也可能只是留下了更多方志。数据的价值在于能把地图上的点追回书页，从而区分灾害史与记载史。

## 数据怎么来的、下载到什么

- 作者从约 4,000 部中国地方志组成的数字资料库抽取材料。v1.0 工作簿的 DATA 页有 404 条数据行，含纪年原文、折算年月、原文地名、推断地理信息、灾因、书名版本和来源页码。
- [Zenodo 发布页](https://zenodo.org/records/6591409) 直接提供约 108.6 kB 的 XLSX，数据包标注 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)；原资料库及扫描件另查权利。

## 从一条记录开始

用 `DATA` 页先筛一个短时段和一种灾因，保留原纪年、原地名、书名版本及页码。做两张表：一张按书与页保留原始记载，便于看编纂和转抄；另一张把疑似同一事件按时间、地点和原文归组，未能确认的候选地点单列。两张表得出的地域排序如果不同，先回查来源，不要用地图颜色深浅推断实际灾害频率。无同口径的方志覆盖量作为分母，也不宜比较地区「发生率」。

这条读法可与[作者研究论文](https://www.cambridge.org/core/journals/journal-of-chinese-history/article/what-is-local-knowledge-digital-humanities-and-yuan-dynasty-disasters-in-imperial-chinas-local-gazetteers/1B81A9D09D16DBCA91D0732C8804506A)互证：论文指出，多版镇江方志没有记录当地桑灾，但元代《至顺镇江志》明明记有种桑，税目也能为蚕桑生产提供旁证。这个例子说明：「知道当地种桑」与「知道当地没有桑灾」是两件事，更不能把没有记载的地方填成零。

## 使用边界

适合研究地方志如何记载丝业相关灾害，不是全国桑灾普查。工作表可见同一原始记录对应不同候选地名和坐标的情况，404 行不能直接当作 404 场独立灾害。做空间汇总前，应按原始记录 ID 和去重字段检查同源条目，并标清推断坐标。

## 引用

Chen, S.-P., Che, Q., & Schäfer, D. (2022). *Mulberry Disasters in Chinese Local Gazetteers* (v1.0). Zenodo. DOI: 10.5281/zenodo.6591409。
