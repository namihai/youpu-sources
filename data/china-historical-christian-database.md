---
title: "中国历史基督教数据库（CHCD，1550–1950）"
summary: "整理中国近代教会、学校、医院、出版机构及相关人物的时空关系，提供可导入图数据库的节点和关系表。"
canonical_url: "https://github.com/chcdatabase/data"
publisher: "波士顿大学 Center for Global Christianity and Mission（CHCD 项目）"
modality: "tabular"
access_level: "open"
tags: [近代中国, 宗教史, 教育史, 医疗史, 知识图谱, 中西交流]
---

# 中国历史基督教数据库（CHCD，1550–1950）

近代中国有哪些教会学校、医院和出版机构，它们与哪些人、地点和组织发生过联系？China Historical Christian Database 不只提供一张传教士名录，而是把来自多语种历史文献的机构、人物、出版物、事件等整理成图谱。

例如 v3.0.1 的机构节点中有 Hangchow Christian Student Union（N_20015），关系表以 LOCATED_IN 将它连到杭州市地理节点。与按机构单独搜索不同，这种结构能够让读者继续沿关系查看相关人物或组织；关系记录另留起止时间与出处字段，不过原材料没有提供的值可能为空。

这是研究近现代中西交流、教育与医疗史、宗教史及跨地域机构网络的一份重要资源。不能把「关联」不加区分地理解为亲属关系，也不能把数据库采用的现代地理单元中心点当作历史建筑的精确地址。项目还在不断扩充，缺少某人或某地不意味着历史上没有相应活动。

## 下载与使用

- **版本与规模：**仓库 CSV_V3 的 v3.0.1 快照，节点表 49,916 行、关系表 226,666 行；包括 37,392 个 Person 节点、7,039 个 Institution 节点（非全部节点）。
- **格式与入口：**[GitHub 数据发布仓库](https://github.com/chcdatabase/data/tree/main/CSV_V3)，v3.0.1 两份 UTF-8 CSV 共约 29.93 MB，使用 @ 分隔而非逗号；[项目数据说明](https://chcdatabase.github.io/data-documentation/)与[数据论文](https://doi.org/10.3390/data9060076)解释模型及来源。文件可公开下载，直接访问项目 Neo4j API 需另申请账户。
- **许可：**项目说明及数据论文均标 CHCD 数据 CC BY 4.0；档案原件、扫描件和引用资料不随该数据集统一授权。
