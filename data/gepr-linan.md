---
title: "南宋临安地理实体与关系标注数据集（GEPR-LINAN）"
summary: "从《梦粱录》《武林旧事》等宋代古籍里整理出的临安地理语料。它保留原句，也标出原句提到了哪些地方、这些地方彼此是什么关系。"
canonical_url: "https://doi.org/10.5281/zenodo.18974471"
publisher: "Chi Zhang、Fengchen Zhong、Zuohui Chen、Wei Wu、Debao Pan"
modality: "text"
access_level: "open"
tags: ["南宋", "杭州", "临安", "古籍", "历史地理", "命名实体识别", "关系抽取", "CC BY 4.0"]
---

# 南宋临安地理实体与关系标注数据集（GEPR-LINAN）

南宋临安的宫城在凤凰山哪一边？这组数据保留了史料中的一句话：「大内在凤皇山之东」。编者标出了大内、凤皇山，也标出了两者的方位。一个普通地名表只能告诉你这两个地方出现过；在这里，还能看见原文是怎么把它们联系起来的。桥梁、园林、官署和行政区划也在标注范围内，关系除了方向，还有相邻、隶属等。

材料来自《乾道临安志》《咸淳临安志》《梦粱录》《武林旧事》等文献。发布者把原句、实体与关系统一整理为逐句或逐段的数据，并附上书卷索引。同一地点可以在不同文献里反复出现，所以 **4,920 是句子数，不是临安地名数**。对做南宋城市史的人，这些关系可以帮你找到值得细读的原句；做古汉语识别的人也可以用它比较模型在熟悉史料和独立文献《舆地纪胜》上的表现。

如果你要的是一张能直接叠在现代底图上的南宋杭州地图，这份资料不能单独满足：它告诉你文字里的相对位置，并不提供经过考证的坐标或完整街巷边界。想先判断标注够不够细，可以看[发布者的样例和字段说明](https://github.com/tornadoboys/GEPR-LINAN/blob/main/supplementary/DATA_RECORD.md)，不用先下载。

## 下载前看这几项

- **收录规模：**4,920 句，24 类地理实体、34 类关系；《舆地纪胜》卷一、卷二独立留作测试。
- **下载内容：**[Zenodo 版本页](https://zenodo.org/records/18974471)，约 2.2 MB 的 ZIP，含 JSON、JSONL、类别表、书卷索引和标注指南。逐句与逐段版的字符位置口径不同。
- **许可：**CC BY 4.0，复用请注明作者和版本。

## 引用

Zhang, C., Zhong, F., Chen, Z., Wu, W., & Pan, D. (2026). *A dataset of geographic entities and relationships from Song Dynasty texts on Lin'an*. Zenodo. DOI: 10.5281/zenodo.18974471。
