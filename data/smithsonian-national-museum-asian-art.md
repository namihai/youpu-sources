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

一件中国传统绘画在海外博物馆馆藏系统里，可能同时有英文题名、机构编号、材质、地域及一张或多张数字图像。史密森尼学会（Smithsonian Institution）的开放数据计划把这类信息发布为机器可读取的资料，并在数据记录中明确标记相关的图像权益，方便读者进行跨机构的中国艺术与物质文化研究。国家亚洲艺术博物馆的弗利尔美术馆、萨克勒美术馆资料，在批量数据中以 fsg 分区提供，是该计划中特别适合查找中国艺术的一组材料。

## 逐件记录中有什么？

在[fsg 分区第一个文件](https://smithsonian-open-access.s3-us-west-2.amazonaws.com/metadata/edan/fsg/00.txt)中，实际读到编号 F1911.309、英文题名 Two magpies under an orchid cliff 的一件中国绘画。馆方页面指出它为绢本设色挂轴、装裱于板上；描述性记录包含题名、对象编号及原馆藏页面链接，媒体项则另列图像说明和 TIFF/JPEG 文件资源。该记录的 metadata_usage 与媒体 usage 都标为 CC0。

这两个权限字段分别对应结构化数据及具体数字图像。如果一个对象只有 CC0 元数据，并不代表同时获得了它的照片；甚至存在完全不提供媒体资源的条目。做公开数字展览或文化数据产品时，保存每条记录的来源与媒体权限，比简单收集一批图片网址更重要。

## 批量数据与现场馆藏不是一个概念

[数据仓储的分区索引](https://smithsonian-open-access.s3-us-west-2.amazonaws.com/metadata/edan/fsg/index.txt)实际列 256 个数据文件，采用逐行 JSON 格式存放内容。文件按记录分布，并不是每个文件代表一个独立专题或一个固定数量的器物。这种方式适合在本地汇总数据和筛选 China、Chinese 等索引词；若需要查询更新、更细的专题或少量记录，馆方还提供需要 API key 的开发者入口。

这份资源适合中国书画、古代器物、图像题材和海外收藏资料的索引，也可以辅助寻找 CC0 数字影像。它并非专门的中国藏品全库，且全馆记录随持续数字化而变化。本次仅核实 fsg 一个分包及索引，并未完成中国藏品总量统计。对具体对象的作者、年代及图像使用条件，仍需回到[馆方藏品页](https://asia.si.edu/object/F1911.309/)确认。

## 下载与使用

- **规模与格式：**实际打开 fsg 分区索引，列 256 个 NDJSON 文件；这不是藏品数量。分区样本已读取，未统计完整中国子集。
- **获取：**[数据分区索引](https://smithsonian-open-access.s3-us-west-2.amazonaws.com/metadata/edan/fsg/index.txt) 可免 AWS 帐号获取；另可从[馆方开发者入口](https://www.si.edu/openaccess/devtools)注册 API key。
- **许可：**AWS 仓储标 CC0；媒体必须逐项确认 CC0，其他权利或无图记录不可推定开放。[开放使用说明](https://www.si.edu/openaccess/faq)。
