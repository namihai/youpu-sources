---
title: "明尼阿波利斯艺术博物馆开放馆藏元数据"
summary: "以逐件 JSON 公开馆藏描述、材料、年代、来源和影像权限，可筛选中国艺术藏品。"
canonical_url: "https://github.com/artsmia/collection"
publisher: "Minneapolis Institute of Art（Mia）"
modality: "multimodal"
access_level: "open"
tags: [博物馆, 中国艺术, 馆藏目录, JSON]
---

# 明尼阿波利斯艺术博物馆开放馆藏元数据

想知道一支晚清毛笔究竟有多大、用什么做成，在普通的图片搜索里往往只能找到外观。明尼阿波利斯艺术博物馆开放的馆藏元数据则将藏品描述、材质、尺寸、藏品号、展陈位置和影像信息一并交给读者，便于从单件艺术品追溯到正式馆藏记录。

以[藏品 118672](https://raw.githubusercontent.com/artsmia/collection/main/objects/118/118672.json) 为例，记录的是一支晚十九世纪的毛笔，木与毛制成，有馆藏号 2015.14.4，长度约 34 厘米，图像尺寸及权利状态亦入表。逐件 JSON 采用按 ID 千位分桶的目录结构，而不是一个连续的图像压缩包。

对中国文房用品、书画及器物收藏史研究尤其有用；但国别字段与文化字段并不总是都填满，筛出“中国”时不能只看一列。馆藏目录也反映该馆收藏范围，不能用件数代表中国现存文物的总体分布。

## 下载与使用

- **版本和范围：**GitHub 持续更新的全馆目录；上述样例为中国艺术部实际数据。
- **获取：**[JSON 文件仓库](https://github.com/artsmia/collection)，一件藏品一个 JSON，可下载或克隆；中国藏品具体总数随快照及筛选条件而变，未全库统计。
- **许可：**元数据 CC0；影像按逐件 rights_type、restricted 和[馆方开放政策](https://github.com/artsmia/collection-info/blob/gh-pages/open-access.md)核查，并非所有图像都可再利用。
