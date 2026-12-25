---
title: "香港粤语会话语料（HKCanCor）"
summary: "香港粤语自然会话与广播等录音的文字转录、粤拼和词性标注语料，提供 CHAT 格式版本。"
canonical_url: "https://github.com/fcbond/hkcancor"
publisher: "Kang Kwong Luke（香港粤语语料）；PyCantonese 整理团队"
modality: "text"
access_level: "open"
tags: [香港, 粤语, 会话, 粤拼, 词性标注]
---

# 香港粤语会话语料（HKCanCor）

粤语口语中的“唔”“有冇”“喎”等形式不能只靠普通话文本还原其实际用法。香港粤语会话语料库依据二十世纪九十年代末的香港广播及其他录音，保留会话转录及语言学标注。

PyCantonese 将其转换为 CHAT 格式：每段发言以说话人代号开头，下一层标注包含词性和粤拼。实际读取一份 1997 年 4 月的谈话文件，关于旅行和机票的话轮就保留了“有冇”这样的问句形式及对应标注。它的价值不只是收录粤语字词，还可以看这些词如何出现在真实对话中。

适合粤语语言学、分词、词性标注与会话分析；与粤语—书面中文平行语料不同，这里没有对应的逐句普通话译文，所核文本发布也不等于提供原始广播音频。

## 下载与使用

- **版本与格式：**PyCantonese 仓库实际检查 58 份 .cha 文件，另有说明和 CC BY 4.0 许可文件。原始格式与 CHAT 转版存在差异。
- **获取：**[原始语料仓库](https://github.com/fcbond/hkcancor)，[PyCantonese CHAT 版本](https://github.com/jacksonllee/pycantonese/tree/main/src/pycantonese/data/hkcancor)。
- **许可：**发布数据 CC BY 4.0；广播录音本身及说话人相关权利不能由文本许可推定。
