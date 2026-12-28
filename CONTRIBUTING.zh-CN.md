<p align="center"><a href="CONTRIBUTING.md">English</a> · <b>简体中文</b></p>

# Awesome-Spatial-Intelligence 贡献指南

感谢你参与维护[空间智能阅读清单](README.zh-CN.md)。这份指南介绍如何添加论文，让读者能按《空间智能手册》的章节快速找到相关研究。

如有疑问，欢迎在提交拉取请求（PR）前先[提交 Issue](https://github.com/spatial-agi/awesome-spatial-intelligence/issues/new/choose)。

---

## 收录范围

我们收录《空间智能手册》引用的研究，以及直接拓展手册相关主题的工作。以下方向均可收录。

- 2D、3D、4D、语言、音频及跨模态空间表征
- 空间感知、空间推理、空间重建与生成
- 空间智能在具身系统、虚拟现实、地理空间系统、生物医学与自然科学、智能辅助、建筑、体育、文化遗产、海洋机器人和零售等领域的应用
- 评估上述能力的基准与数据集

仅在措辞上使用空间术语的研究，以及不涉及空间能力的通用模型，均不在收录范围内。

---

## 如何提交

1. 如果不确定论文是否符合收录范围，或应归入哪个章节，建议先**提交 Issue**。
2. **Fork 本仓库**，从 `main` 分支创建新分支 `add/<short-paper-slug>`。
3. **添加论文条目**。参照下方的归类表，找到与手册章节编号对应的小节。
4. **提交 PR** 并填写模板。

建议每个 PR 只添加一篇论文。若多篇论文密切相关，例如分别介绍一种方法及其配套评测基准，可以一起提交。

---

## 中英文清单

英文论文条目收录在 [README.md](README.md)。中文首页提供[全书目录](README.zh-CN.md#chapters)，各章的论文条目放在 `zh-CN/` 目录下，例如第 7 章对应 [zh-CN/07.md](zh-CN/07.md)。

如果同时更新中文版，请将标题写成 `**中文译名**（Original English Title）`，保留原文链接、徽章和日期。只含模型名的标题不必重复。若本章首次用到某个徽章，请从英文清单末尾复制对应的图片引用定义，放在章节文件末尾。

## 条目格式

```markdown
- [**Paper Title** ![Paper][venue-id]](paper-url) [![Star](https://img.shields.io/github/stars/USER/REPO.svg?style=social&label=Star)](https://github.com/USER/REPO) <!-- MM-YY -->
```

- 将**论文标题和会议或期刊徽章**放在同一个论文链接中。请对照 arXiv 记录、会议论文集或出版方网页核对标题、作者和版本。
- **会议或期刊徽章**使用下表中的配色，请复用 README 末尾定义的 `[venue-...]` 图片引用。尚未正式发表的预印本使用 `[venue-arxiv]`。
- **代码徽章**只链接论文作者公开的代码仓库，不收录第三方复现。
- 在**行尾注释**中，用 `<!-- MM-YY -->` 标注论文首次提交至 arXiv 的月份和年份。仅标注书目年份时使用 `<!-- YY -->`。

以 Depth Anything 为例，完整条目如下。

```markdown
- [**Depth Anything: Unleashing the Power of Large-Scale Unlabeled Data** ![Paper][venue-cvpr]](https://arxiv.org/abs/2401.10891) [![Star](https://img.shields.io/github/stars/LiheYoung/Depth-Anything.svg?style=social&label=Star)](https://github.com/LiheYoung/Depth-Anything) <!-- 01-24 -->
```

条目按年份分组，年份从新到旧排列，年份标题用粗体标出（如 `**2025**`）。请将新条目放在对应年份的最前面。历史里程碑表按事件发生的年份记录。

如果手册已引用这篇论文，请沿用 [refs.bib](bib/refs.bib) 中的 BibTeX 引用键。

---

## 论文应归入哪个章节？

| 论文内容 | 对应章节或表格 |
|---|---|
| 提出空间推理评测基准 | [7.5. 空间推理基准测试](zh-CN/07.md#sec-7-5) 中的相应表格 |
| 研究早期的空间表征方式 | [1.2. 历史演进与里程碑](zh-CN/01.md#sec-1-2) 中相应年代的表格 |
| 提出表征或对齐方法 | [第二部分 · 空间感知表征](README.zh-CN.md#sec-P2) |
| 研究检测、深度估计、位姿、结构、运动或定位 | [6. 空间感知](zh-CN/06.md#sec-6) |
| 用符号方法、机器学习或基础模型进行空间推理 | [7. 空间推理](zh-CN/07.md#sec-7) |
| 生成图像、3D 内容、视频、运动、4D 内容或世界 | [8. 空间重建与生成](zh-CN/08.md#sec-8) |
| 为机器人、车辆、城市、医院或家庭构建系统 | [第四部分 · 应用](README.zh-CN.md#sec-P4) |
| 探讨第五部分提出的开放问题 | [第五部分 · 讨论与未来](README.zh-CN.md#sec-P5) |

---

## 会议与期刊徽章配色

为保证徽章风格统一，请使用下表中的颜色。新增会议或期刊时，请使用其缩写，选择合适的十六进制色值，并在同一个 PR 中更新此表。

| 会议或期刊 | 徽章 | 颜色 |
|---|---|---|
| arXiv | `arXiv-b22222` | `#b22222` |
| CVPR | `CVPR-8A2BE2` | `#8A2BE2` |
| ICCV | `ICCV-00CED1` | `#00CED1` |
| ECCV | `ECCV-1e90ff` | `#1e90ff` |
| WACV | `WACV-6a5acd` | `#6a5acd` |
| NeurIPS | `NeurIPS-CD5C5C` | `#CD5C5C` |
| ICLR | `ICLR-355C7D` | `#355C7D` |
| ICML | `ICML-FF7F50` | `#FF7F50` |
| AAAI | `AAAI-c71585` | `#c71585` |
| IJCAI | `IJCAI-228b22` | `#228b22` |
| ACL | `ACL-191970` | `#191970` |
| EMNLP | `EMNLP-191970` | `#191970` |
| NAACL | `NAACL-191970` | `#191970` |
| TACL | `TACL-191970` | `#191970` |
| ACMMM | `ACMMM-FFD700` | `#FFD700` |
| TMLR | `TMLR-FFA07A` | `#FFA07A` |
| ICASSP | `ICASSP-FFC0CB` | `#FFC0CB` |
| Interspeech | `Interspeech-FFC0CB` | `#FFC0CB` |
| ICRA | `ICRA-3CB371` | `#3CB371` |
| IROS | `IROS-20B2AA` | `#20B2AA` |
| RSS | `RSS-2E8B57` | `#2E8B57` |
| CoRL | `CoRL-4682B4` | `#4682B4` |
| IJRR | `IJRR-6B8E23` | `#6B8E23` |
| TPAMI | `TPAMI-BC8F8F` | `#BC8F8F` |
| IJCV | `IJCV-9370DB` | `#9370DB` |
| TOG | `TOG-DAA520` | `#DAA520` |
| SIGGRAPH | `SIGGRAPH-DAA520` | `#DAA520` |
| TVCG | `TVCG-DAA520` | `#DAA520` |
| 3DV | `3DV-4169E1` | `#4169E1` |
| BMVC | `BMVC-708090` | `#708090` |
| MICCAI | `MICCAI-B22222` | `#B22222` |
| MedIA | `MedIA-B22222` | `#B22222` |
| TMI | `TMI-B22222` | `#B22222` |
| Nature | `Nature-2F4F4F` | `#2F4F4F` |
| TGRS | `TGRS-2E8B57` | `#2E8B57` |
| JSTARS | `JSTARS-2E8B57` | `#2E8B57` |
| 其他会议 | `SHORTNAME-2F4F4F` | `#2F4F4F` |
| 其他期刊 | `Journal-808080` | `#808080` |

---

## 提交 PR 前的检查清单

- [ ] 论文符合收录范围，清单中尚无该论文。
- [ ] 条目格式符合上述要求，徽章显示正常。
- [ ] 所有链接都能打开，论文链接直接指向论文页面，未链接到搜索结果页。
- [ ] 年份和行尾注释符合上述约定。
- [ ] 如有代码徽章，链接指向论文作者的仓库。
- [ ] 未改动 README 中与本次提交无关的内容。

---

## 排版与行文

- 用 `-` 作为列表标记。
- 每个条目只占一行，标题再长也请勿手动换行。
- 请勿在条目中添加评论或摘要，读者可通过链接查阅论文原文。
