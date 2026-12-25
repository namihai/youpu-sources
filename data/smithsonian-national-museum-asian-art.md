---
title: "史密森尼国家亚洲艺术博物馆开放藏品数据"
summary: "通过史密森尼开放数据仓储的亚洲艺术分区，取得中国书画、器物等藏品元数据及开放影像入口。"
canonical_url: "https://registry.opendata.aws/smithsonian-open-access/"
publisher: "Smithsonian Institution（National Museum of Asian Art）"
modality: "multimodal"
access_level: "open"
tags: [中国艺术, 馆藏元数据, 公有领域, 史密森尼]
---

# 史密森尼国家亚洲艺术博物馆开放藏品数据

海外博物馆所藏的一件中国绘画，如何找到收藏机构给出的正式题名、藏品号和可以使用的高清图？史密森尼开放数据将这几类信息整理在同一记录里。弗利尔美术馆与萨克勒美术馆的馆藏数据在分区索引中用 fsg 标识。

实读[分区样例](https://smithsonian-open-access.s3-us-west-2.amazonaws.com/metadata/edan/fsg/00.txt)，其中的 F1911.309 是绢本设色挂轴《Two magpies under an orchid cliff》，有馆页链接、图像访问权限与 TIFF/JPEG 分辨率。元数据和媒体分别标记权限，因而不能把一条可检索记录直接等同于可转载的图片。

适合建立跨馆中文文物检索、书画题材索引及可复用影像清单。分类及命名是馆方编目结果，仍须与中文目录或原件资料对照。

## 下载与使用

- **规模与格式：**实际打开 fsg 分区索引，列 256 个 NDJSON 文件；这不是藏品数量。分区样本已读取，未统计完整中国子集。
- **获取：**[数据分区索引](https://smithsonian-open-access.s3-us-west-2.amazonaws.com/metadata/edan/fsg/index.txt) 可免 AWS 帐号获取；另可从[馆方开发者入口](https://www.si.edu/openaccess/devtools)注册 API key。
- **许可：**AWS 仓储标 CC0；媒体必须逐项确认 CC0，其他权利或无图记录不可推定开放。[开放使用说明](https://www.si.edu/openaccess/faq)。
