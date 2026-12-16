---
title: "京剧清唱录音与分段标注（JaCRC）"
summary: "CompMusic 发布的京剧清唱、部分配套京胡录音及唱词分段标注，适合唱腔和发音研究。"
canonical_url: "https://zenodo.org/records/6536490"
publisher: "庞培法布拉大学 Music Technology Group（CompMusic）"
modality: "audio"
access_level: "open"
tags: ["京剧", "清唱", "京胡", "唱词", "音频", "TextGrid", "音乐信息检索"]
---

# 京剧清唱录音与分段标注（JaCRC）

字幕上只有一个字，演员却能唱上好几秒。要找一段教学生听拖腔的例子，你得知道这个字从哪儿起、到哪儿收。JaCRC 的清唱让人比较容易听清人声，分段表还能把唱句、拼音和更细的发音边界对回录音。

## 数据怎么来的、下载到什么

- 发布方列出 314 段清唱及 76 段配套京胡录音；217 段清唱有人工分段，156 段附唱词文件，覆盖范围不同。
- 标注以 Praat TextGrid 为主，按样本提供唱句、音节或音素边界；唱词和录音信息可用 CSV 对照。
- 获取：[Zenodo v2.0](https://zenodo.org/records/6536490) 分别提供录音包（约 7.1 GB）和标注包（约 3.2 MB），可先查看 README 和录音清单。
- 许可：发布方为本项目新录制的音频明确标注 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。录音清单内来源为 `SVAD` 的 53 段另有来源许可，不能按同一授权复用。另有 15 段商业录音只保留元数据、分段标注，音频不在公开下载包内。

## 第一次打开这份数据

不用一次下完 7 GB。先用标注包找一段想听的唱腔。

从录音清单挑一段有公开音频和分段标注的清唱。用 Praat 打开音频和 TextGrid（记录起止时间的文件），点 `line` 层找到整句，再在 `pinyin` 层逐个回听音节。可以从一个长音和它旁边的短音入手：看时长差异，回听确认长出来的是唱音，还是把停顿框进去了。`details` 层标得更细，做教学示例不一定用得上。

## 什么时候需要再核实

比两个人的拖腔之前，尽量找同唱段或同板式的录音，否则可能把节奏差异当成个人风格。训练自动对齐工具时，也建议把同一演唱者的样本放在同一组，避免测到的只是它对熟悉嗓音的表现。[发布方](https://zenodo.org/records/6536490)还列出了哪些录音能下载、哪些只能看标注。

## 引用

Gong, R., Caro, R., Yang, Y., & Serra, X. (2022). *Jingju a Cappella Recordings Collection* (v2.0). Zenodo. DOI: 10.5281/zenodo.6536490。
