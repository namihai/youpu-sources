---
title: "同济历史书法风格理解数据集（HCSU）"
summary: "将历史书法单字分为帖类与碑拓，配有书家、书体、笔画与结体等标注。"
canonical_url: "https://huggingface.co/datasets/Tongji209/HCSU"
publisher: "同济大学陈晔课题组"
modality: "image"
access_level: "open"
tags: [书法, 碑拓, 单字图像]
---

# 同济历史书法风格理解数据集（HCSU）

同样是吴昌硕，[帖样例里能看到篆书](https://huggingface.co/datasets/Tongji209/HCSU/tree/main/tie_samples/%E5%90%B4%E6%98%8C%E7%A1%95-%E7%AF%86)，[碑拓样例里能看到隶书](https://huggingface.co/datasets/Tongji209/HCSU/tree/main/bei_samples/%E5%90%B4%E6%98%8C%E7%A1%95-%E9%9A%B6)。两组不是同字、同书体的配对，不能把线条差异全归到墨迹和拓印。HCSU 把两种材料分开，正是为了让读者和模型能分辨：看到的究竟是书家笔下的特征，还是材料留下的痕迹？

团队把两类图像裁成单字、统一背景和尺寸，再为书家与书体的组合补充笔法和结体描述。对准备书法教学样本或评测风格识别的人，这比只标「谁写的」「写的什么字」更有用。但帖类也有字帖、字典等二手材料，标准化处理还会拿掉纸面和版面信息。要看整件作品、原始高清图或印面，应另找馆藏来源。

## 下载与使用

- **版本与规模：**v1.1。处理版有帖 3,780 张、碑拓 3,240 张。论文全库 39,307 张、49 位书家，不等于可直接取得的规模。
- **格式与入口：**[Hugging Face 文件页](https://huggingface.co/datasets/Tongji209/HCSU/tree/main)列有帖 ZIP（94.1 MB）、碑拓 ZIP（64.2 MB）和各自的 JSON 标注。两包解压信息由作者公开；另有 32,287 张 Wild 原始裁片须申请。见[作者论文](https://arxiv.org/html/2607.04147v1#dataset-release-and-access-policy)。
- **许可：**发布的数据、标注和样例为 CC BY-NC 4.0；代码另有许可。
