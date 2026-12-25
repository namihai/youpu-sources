---
title: "沃尔特斯艺术博物馆中国艺术馆藏开放数据"
summary: "馆方静态 CSV 公开藏品、影像与对象关系，可查询中国器物的年代、题名、款识和流传记录。"
canonical_url: "https://github.com/WaltersArtMuseum/api-thewalters-org"
publisher: "Walters Art Museum"
modality: "multimodal"
access_level: "open"
tags: [博物馆, 中国器物, 鼻烟壶, CSV, 馆藏]
---

# 沃尔特斯艺术博物馆中国艺术馆藏开放数据

器物上的款识是否一定能证明制作年代？沃尔特斯艺术博物馆的开放馆藏提供了一个很具体的反例：馆藏号 49.3 的龙纹鼻烟壶，年代字段为十九世纪，款识说明却注明乾隆四字款为仿款。只根据款识搜索而忽略年代或鉴定说明，就可能将它归到错误的时期。

在馆方 art.csv 中可以看到题名、朝代、制作年代、款识、出处、藏品来源等字段。media.csv 单独存放影像链接，一件藏品可以对应多幅不同视角的图；另有关系和展览记录。这样的拆分适合搭建既能查器物也能回到馆藏号的专题索引。

旧版在线 API 已于 2023 年关闭，馆方暂以静态数据文件提供服务。这不是中国器物全量数据库，也不是逐件鉴定报告，具体鉴定结论还应读馆方最新藏品页。

## 下载与使用

- **版本与规模：**GitHub 快照 90459e6；实读 art.csv 为 22,193 条全馆记录，其中 Culture 精确等于 Chinese 的有 790 条（不含其他写法）；media.csv 为 48,394 条全馆媒体记录。
- **入口：**[馆方 CSV 归档](https://github.com/WaltersArtMuseum/api-thewalters-org)；[鼻烟壶样例](https://purl.thewalters.org/art/49.3)。
- **许可：**馆方 README 对数据和开放影像标 CC0；如具体藏品页另有权利或限制，以其说明为准。
