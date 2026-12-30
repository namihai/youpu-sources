---
title: "华中科技大学VLRLab甲骨文数据集（HUST-OBC）"
summary: "来自多个著录、网页资源和手写库的甲骨文字形主数据140,053张，分为已释和未释字形，另有隔离材料。"
canonical_url: "https://github.com/Pengjie-W/HUST-OBC"
publisher: "华中科技大学 VLRLab、安阳师范学院及合作研究团队"
modality: "image"
access_level: "open"
tags: [甲骨文, 古文字, 字形识别, HUST-OBC, 未释字]
---

# 华中科技大学VLRLab甲骨文数据集（HUST-OBC）

同一个甲骨文字在不同著录书里可能配有不同的摹写，甚至被不同数据库归到不同类别。当研究者尝试把这些材料放在一起做识别或辅助释读时，谁的分类应该作为标准？HUST-OBC 研究团队在多个已存在的著录、网页和手写数据库之间整理字形，以自动标注、图像相似性核验及甲骨文专家复核相结合的方式建立统一分类。

## 已释字和未释字在库里分别意味着什么？

[2024 年数据论文](https://www.nature.com/articles/s41597-024-03807-x)报告主库 140,053 张图像：已释读部分 77,064 张、1,588 类；未释读部分 62,989 张、9,411 个来源字形分组。这并不代表已经识别出 9,411 个独立未释字；各来源分组之间可能仍有同字，不能简单相加得出新的甲骨文字典规模。论文还描述了单独隔离的国学大师网站数据，其标签可靠性不足，不应并入可信主库作准确率评价。

[作者仓库](https://github.com/Pengjie-W/HUST-OBC)的目录说明列出 `deciphered`、`undeciphered`、`GuoXueDaShi_1390` 和两种字符与 ID 的映射文件。其中图像名的来源字母区分《新甲骨文编》（X）、《甲骨文六位数字码检索字库》（L）、国学大师（G）、殷契文渊（Y）及手写库 HWOBC（H）。作者把字形来源信息保留在文件名里，方便读者判断模型究竟学习了文字特征，还是只学习了某种扫描、摹写的视觉风格；不能仅凭 G 前缀将样本判为已隔离数据，实际所在目录才区分用途。

对于甲骨文字形识别和计算辅助释读研究，已释字能作有明确标签的训练参考，未释字则更适合探索相似字形的候选关系。两种材料需要不同的评价标准。它不是原始整版拓片库，形似的字未必同义，模型输出也不等于学界完成释读。

## 下载与使用

- **发表与规模：**Scientific Data（2024），主库 140,053 张；作者另列出的隔离文件夹未在此主库数量中计算，隔离材料当前精确数量未重核。
- **获取：**[作者 GitHub](https://github.com/Pengjie-W/HUST-OBC)提供结构说明、模型、代码和[Figshare v3](https://figshare.com/articles/dataset/HUST-OBS/25040543)、[ModelScope](https://www.modelscope.cn/datasets/wpj2003/HUST-OBC)下载入口。Figshare 的 HUST-OBC.zip 标约 579.77 MB（607,933,810 字节）；未重新下载整包。
- **许可：**论文明确标注数据 CC BY-NC 4.0，而 Figshare 页面显示 CC BY 4.0，存在冲突。不可径直据后者宣称可商用；须核对具体文件授权、原始素材权利及作者最新说明。
- **关联条目：**[HUST-OBC Figshare 下载入口](https://github.com/namihai/youpu-sources/blob/main/data/hust-oracle-bone-characters.md)是同一研究项目的另一托管入口，并非独立新增数据集。
