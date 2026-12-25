---
title: "《晶报》早期中文报刊人工转录与版面标注"
summary: "海德堡早期中文报刊项目公开1920、1930及1939年4月《晶报》的人工校录与版面组织数据。"
canonical_url: "https://github.com/hcts-hra/ecpo-data"
publisher: "Heidelberg Centre for Transcultural Studies / Early Chinese Periodicals Online"
modality: "text"
access_level: "open"
tags: [晶报, 民国报刊, OCR, XML, 数字人文]
---

# 《晶报》早期中文报刊人工转录与版面标注

民国时期的《晶报》不是一本按现代网页顺序阅读的杂志。打开一版报纸，读者看到的是相互穿插的广告、栏目、文章、边栏及图像，竖排文字又可能从右向左阅读。若将一整页报刊只做自动文字识别，很容易丢掉原本的段落关系或者错误拼接内容。海德堡早期中文报刊项目（Early Chinese Periodicals Online，ECPO）公开了自己为《晶报》建立的人工校录资料，从而为识别这些复杂历史版面提供标注依据。

## 报纸转录如何保留版面？

与只有纯文本或 CSV 的 OCR 语料不同，项目将期号与页面标识写入 XML，保留排版方向和区块分类，并提供规则文件供结构校验。例如实际读取 1920 年 4 月 18 日一期的 XML，可见根元素记录折页与期号，其中 page 表示一面报页，margin 表示边栏，advert 表示广告，另有 article、image 等不同分类；表示换行的 lb 也没有在转录中被抹去。

本次对 jingbao-textGT 下的文件作了统计：80 个 XML 覆盖 30 个不同期号。1920 年 4 月及 1930 年 4 月分别各 20 个文件，1939 年 4 月为 40 个文件。XML 文件代表折页资料，并不等于单张报纸或单篇文章。按文件内 div 类型统计，可见 article 1,123 个、advert 781 个、image 264 个等区块；这是标记出现次数，不是经过去重的独立历史文章数。

## 从 OCR 评测走向报刊阅读史

研究传统 OCR 时，除了比较识别出的文字，还需要检验模型是否把广告与正文正确分开、是否保留了原始文字的阅读方向。对历史传播或民国都市生活研究者，同一版面中广告、报道和图像的共存方式也本身具有意义。项目关联了[版面分割工具](https://github.com/hcts-hra/ecpo-segment)及全文生成研究，使这种转录不只是孤立的文本输出。

但是它仅覆盖三个年份各一个月份的样本，并非《晶报》从创刊到停刊的完整档案。样本的区块类型与广告数量不能代表整份报刊全时期。若需要看原报页的图像及完整期次，应返回 ECPO 原平台，并检查原报扫描件的访问与复用条件。

## 下载与使用

- **规模：**实际仓库 752d0ae 下，jingbao-textGT 共 80 个 XML，1920/1930/1939 年分别 20、20、40 个，覆盖 30 个期号。
- **格式与获取：**[GitHub 研究数据](https://github.com/hcts-hra/ecpo-data) 含 XML、校验 schema 及版面标注 JSON；[ECPO 项目](https://www.hcts.uni-heidelberg.de/en/research/heidelberg-research-architecture/early-chinese-periodicals-online) 提供背景。
- **许可：**仓库 CC BY 4.0，报刊底图及来自原平台的数字化影像须另看权利说明。
