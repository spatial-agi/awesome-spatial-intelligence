<p align="center">
  <b>🌐 语言 / Language:</b>
  <a href="CONTRIBUTING.md">English</a> |
  <b>简体中文</b>
</p>

# 为 Awesome-Spatial-Intelligence 做贡献

感谢你帮助保持这份空间智能研究清单的及时更新。本指南介绍如何添加论文，使每条条目都与手册保持一致并便于快速浏览。

如有任何不清楚之处，请在提交拉取请求前先提出 issue。

---

## 收录范围

我们收录**被《空间智能手册》（Handbook of Spatial Intelligence）引用**、或直接拓展手册所涵盖主题的工作：

- 2D、3D、4D、语言、音频及跨模态的空间表征
- 空间感知、空间推理，以及空间重建与生成
- 具身系统、虚拟现实、地理空间系统、生物医学与自然科学、智能辅助，以及建筑、体育、文化遗产、海洋机器人和零售等其他应用中的空间智能
- 用于评估上述任何方向的基准测试与数据集

不在收录范围内：仅将空间术语用作词汇的工作，以及不含空间成分的通用模型。

---

## 如何提交

1. 如果对收录范围或归类位置不确定，**请先提出 issue**（推荐）。
2. **Fork** 本仓库，并从 `main` 创建分支：`add/<short-paper-slug>`。
3. **将条目添加**到与手册章节对应的小节；每个标题都带有手册中的章节编号（见下文）。
4. **提交拉取请求**并填写模板。

除非论文之间构成明显的一组（例如一个方法及其基准测试），否则建议每个拉取请求只添加一篇论文。

---

## 条目格式

```markdown
- [**Paper Title** ![Paper][venue-id]](paper-url) [![Star](https://img.shields.io/github/stars/USER/REPO.svg?style=social&label=Star)](https://github.com/USER/REPO) <!-- MM-YY -->
```

规则：

- **标题与会议/期刊**共同链接到论文。请对照 arXiv 记录、会议论文集或出版社页面核对标题、作者与版本。
- **会议/期刊徽章**使用下方的色板。在 README 末尾复用 `[venue-...]` 图片引用。没有正式发表 venue 的预印本使用 `[venue-arxiv]`。
- **代码徽章**仅用于作者本人发布的仓库。第三方复现不计入。
- **末尾注释**：首次 arXiv 发布使用 `<!-- MM-YY -->`，书目年份使用 `<!-- YY -->`。

示例：

```markdown
- [**Depth Anything: Unleashing the Power of Large-Scale Unlabeled Data** ![Paper][venue-cvpr]](https://arxiv.org/abs/2401.10891) [![Star](https://img.shields.io/github/stars/LiheYoung/Depth-Anything.svg?style=social&label=Star)](https://github.com/LiheYoung/Depth-Anything) <!-- 01-24 -->
```

条目按年份分组，最新在前，年份使用加粗标签（如 `**2025**`）。新条目放在对应年份的顶部。历史表格使用里程碑所在的年份。

对于手册中引用的论文，请使用 [refs.bib](bib/refs.bib) 中已有的键。

---

## 我的论文应放在哪里？

| 如果论文…… | 添加到 |
|---|---|
| 提出空间推理基准测试 | **7.5. 空间推理基准测试**下对应的表格 |
| 研究早期时代如何表征空间 | **1.2. 历史演进与里程碑**下对应时代的表格 |
| 提出表征或对齐方法 | **第二部分 · 空间感知表征**的对应小节 |
| 涉及检测、深度、位姿、结构、运动或定位 | **6. 空间感知**的对应小节 |
| 使用符号、学习或基础模型方法进行空间推理 | **7. 空间推理**的对应小节 |
| 生成图像、3D 内容、视频、运动、4D 内容或世界 | **8. 空间重建与生成**的对应小节 |
| 为机器人、车辆、城市、医院或家庭构建系统 | **第四部分 · 应用**的对应小节 |
| 回应第五部分的开放问题 | **第五部分 · 讨论与未来**的对应小节 |

---

## 会议/期刊配色

请使用以下徽章颜色，以保持页面视觉一致。添加新会议/期刊时，请使用会议或期刊的缩写和合理的十六进制颜色，并在同一个拉取请求中列出。

| 会议/期刊 | 徽章 | 颜色 |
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

## 提交拉取请求前的检查清单

- [ ] 论文在收录范围内，且尚未被列出。
- [ ] 条目符合上述格式，徽章渲染正确。
- [ ] 所有链接均可访问，且论文链接指向论文本身而非搜索页面。
- [ ] 年份与末尾注释符合上述约定。
- [ ] 代码徽章链接到作者本人的仓库。
- [ ] 未修改 README 中无关的部分。

---

## 风格

- 列表项目符号使用 `-`。
- 每条条目保持单行，不要拆分长标题。
- 不要为条目添加评论。描述属于论文本身。
