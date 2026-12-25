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

书房里的一支毛笔既是日常书写工具，也可能是经过精心装饰的收藏对象。在明尼阿波利斯艺术博物馆（Mia）的开放馆藏中，有一支标为晚十九世纪的中国毛笔。它没有只以照片的形式出现在网站上，而是有独立的结构化记录，保存馆藏编号、年代、材质、尺寸、馆藏部门、图像状态以及馆方的文化说明。这种资料形式使中国文物研究者能够把一件海外藏品从图像重新连接到它的编目语境。

## 一个真实的馆藏 JSON

以[馆藏 118672](https://raw.githubusercontent.com/artsmia/collection/main/objects/118/118672.json)为例，读取记录可以看到以下字段：

| 字段 | 实际内容或含义 |
| --- | --- |
| accession_number | 2015.14.4，馆方登记号 |
| dated | late 19th century，晚十九世纪 |
| medium | Wood, hair，木、毛 |
| dimension | 不含挂绳长约 33.97 厘米 |
| department | Asian Art |
| rights_type | Public Domain |
| image_height / image_width | 10,173 × 3,051 |

馆方关于文房文化的说明还讨论了笔杆材质及文人收藏趣味。需要注意，这些信息未必等于该件毛笔每个装饰部件的鉴定结果，不能从一般性说明中自行补出它没有记录的材质或纹饰。

与只能浏览单件照片的图库相比，这种逐件 JSON 保留了不同性质的字段。country 在该例为 China、nationality 为 Chinese，culture 却是空值，所以做中国藏品筛选时宜结合多个字段。而 image: valid 表示馆方有可用图片，不等于作品在展厅中；room 字段则明确显示 Not on View。

## 适合哪些数字文化项目？

当希望建立跨海外博物馆的中国器物索引，或策划文房四宝主题展览时，可以先整理各单件记录中的题名、材质、年代、来源和图像许可，再链接馆方详情供读者核对。需要特别区分记录 ID 与馆藏号：前者适合接口与程序引用，后者是机构的收藏登记标识。两者都不应被当作器物在中国原始收藏环境的证据。

目录是全馆范围，并不是专门的中国文物全量普查，馆方的历史编目也可能持续修订。当前仅抽样核验中国藏品记录，未全库统计其中国子集。

## 下载与使用

- **版本和范围：**GitHub 持续更新的全馆目录；上述样例为中国艺术部实际数据。
- **获取：**[JSON 文件仓库](https://github.com/artsmia/collection)，一件藏品一个 JSON，可下载或克隆；中国藏品具体总数随快照及筛选条件而变，未全库统计。
- **许可：**元数据 CC0；影像按逐件 rights_type、restricted 和[馆方开放政策](https://github.com/artsmia/collection-info/blob/gh-pages/open-access.md)核查，并非所有图像都可再利用。
