---
title: "近现代中国历史地名与坐标主数据集（MCGD）"
summary: "汇集历史文献中的地名、异名、旧式罗马字转写与地理坐标，供近现代中国地名匹配。"
canonical_url: "https://zenodo.org/records/22094815"
publisher: "Christian Henriot（Aix-Marseille University／ENP-China）"
modality: "geospatial"
access_level: "open"
tags: ["历史地理", "地名", "地方史", "坐标", "旧式罗马字转写", "CC BY 4.0"]
---

# 近现代中国历史地名与坐标主数据集（MCGD）

**遇到近代外文报刊里的旧式地名拼写，MCGD 最有价值的是给出中文候选和坐标线索。** 它适合做地名消歧；如果问题是某一年的州县边界，应另查相应年份的历史 GIS。

## 数据怎么来的、下载到什么

- 主表整理中文地名、拼音、历史转写、省份、经纬度和内部地名／地点标识。
- 2026 年 8 月 25 日发布的 v13 CSV（不含表头）实测有 472,446 条记录，不等同独立地点数量；新增于早期版本后的 Code 字段区分中文标准名、异名、拼音和其他转写。
- 获取：[Zenodo 版本记录](https://zenodo.org/records/22094815) 提供 `MCGD_Data2026_08_25.csv`（约 32.0 MB），无需申请。
- 许可：该 Zenodo 版本标注 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)；引用时保留具体版本，并查看发布者对于第三方来源的说明。

## 从旧报刊地名到地图点

先保留原拼写、出版日期和上下文省份，用 CSV 的名称及 `Code` 找候选；并列保存 `NameID` 和 `LocID`，前者识别名称记录，后者用于归到地点。作者说明，`PP`、`WW` 此类重叠码表示尚未连到库中中文名称，不宜当成已匹配。候选不唯一时，拿文中铁路、邻城或旧省名反查；无坐标或年代对不上就保留待定，不强行落点。

[发布方版本说明](https://zenodo.org/records/22094815)指出曾为历史匹配按旧省份增列直辖市相关记录。这有利于旧文献消歧，却也意味着按省统计前要明确采用当年还是当前省属，不能把名称记录数直接当作地点数。

## 数据结构与使用边界

适合将英文或其他外文旧文献中的历史地名连接到现代名称和坐标。表内区分 Name ID 和 Location ID，地点来源包含 Harvard China Historical GIS、GeoNames 及项目从地图整理的记录。表中还收录与中国历史资料相关的境外地点；不是历代行政区界数据，且不应假设每条名称都有经纬度。地名去重、坐标和年代匹配应结合原始文献核对。

## 引用

Henriot, C. (2026). *Modern China Geospatial Database – Main Dataset*. Zenodo. DOI: 10.5281/zenodo.22094815。
