<h2 align="center">空间智能：基础、架构、<br>方法论、应用与挑战</h2>
<div align="center">

[![arXiv](https://img.shields.io/badge/arXiv-2612.31362-b31b1b?style=plastic&logo=arxiv)](https://arxiv.org/abs/2612.31362)
[![手册网站](https://img.shields.io/badge/Web%20Page-Handbook-1f6feb?style=plastic&logo=googlechrome&logoColor=white)](https://spatial-agi.github.io/)
[![维护](https://img.shields.io/badge/Maintenance-FF9800?style=plastic&logo=maintenance&logoColor=white)](https://github.com/spatial-agi/awesome-spatial-intelligence/issues)
[![欢迎提交 PR](https://img.shields.io/badge/PRs-Welcome-brightgreen?style=plastic&logo=github)](CONTRIBUTING.zh-CN.md)

</div>

<p align="center"><a href="README.md">English</a> · <b>简体中文</b></p>

<p align="center">
  <img src="assets/cover.jpg" width="72%" alt="《空间智能手册》五个部分的结构图">
</p>

# 🎇 引言

[《空间智能手册》](https://spatial-agi.github.io/)的阅读清单，按章节和主题编排。

---

### 最新动态

> **2026-12-14** · 更新了章节列表、插图、空间推理评测基准和本书的引用信息。
>
> **2026-11-12** · 发布了第一版阅读清单。

---

# 📕 目录

- [🏛 第一部分 · 引言与背景](#sec-P1)
  - [1. 空间智能：一种新兴的 AI 范式](#sec-1)
    - [1.1. 为什么是空间智能？为什么是现在？](#sec-1-1)
    - [1.2. 历史演进与里程碑](#sec-1-2)
      - [1.2.1. 第一个时代：符号与认知空间计算（20 世纪 50 年代至 80 年代）](#sec-1-2-1)
      - [1.2.2. 第二个时代：几何与概率空间建模（20 世纪 80 年代至 2012 年）](#sec-1-2-2)
      - [1.2.3. 第三个时代：基于学习的空间建模（2012–2019 年）](#sec-1-2-3)
      - [1.2.4. 第四个时代：基于大型基础模型的空间建模（2019–2023 年）](#sec-1-2-4)
      - [1.2.5. 第五个时代：以世界为中心的空间智能（2023 年至今）](#sec-1-2-5)
  - [2. 不断演进的定义：重新审视空间智能](#sec-2)
    - [2.1. 空间智能全景](#sec-2-1)
    - [2.2. 定义空间智能框架](#sec-2-2)
- [🧱 第二部分 · 空间感知表征：构成空间的基本单元](#sec-P2)
  - [4. 单模态空间表征](#sec-4)
    - [4.1. 2D](#sec-4-1)
    - [4.2. 3D](#sec-4-2)
      - [4.2.1–4.2.4. RGB-D 图像、体素网格、点云与多边形网格](#sec-4-2-1)
      - [4.2.5–4.2.8. 隐式表征、神经辐射场、3D 高斯溅射与混合方法](#sec-4-2-5)
    - [4.3. 4D](#sec-4-3)
    - [4.4. 语言](#sec-4-4)
    - [4.5. 音频](#sec-4-5)
    - [4.6. 特定领域的表征](#sec-4-6)
  - [5. 跨模态空间表征](#sec-5)
    - [5.1. 概述](#sec-5-1)
    - [5.2. 2D-文本](#sec-5-2)
    - [5.3. 3D-文本](#sec-5-3)
    - [5.4. 音频-文本](#sec-5-4)
    - [5.5. 视觉-视觉](#sec-5-5)
- [🧠 第三部分 · 空间智能：从感知到生成](#sec-P3)
  - [6. 空间感知](#sec-6)
    - [6.1. 空间实体识别](#sec-6-1)
      - [6.1.1. 目标检测](#sec-6-1-1)
      - [6.1.2. 分割](#sec-6-1-2)
      - [6.1.3. 关键点与地标检测](#sec-6-1-3)
      - [6.1.4. 场景分类](#sec-6-1-4)
    - [6.2. 空间定位与位置估计](#sec-6-2)
      - [6.2.1. 深度估计](#sec-6-2-1)
      - [6.2.2. 表面法线估计](#sec-6-2-2)
      - [6.2.3. 高度与距离估计](#sec-6-2-3)
      - [6.2.4. 视觉里程计与相机位姿估计](#sec-6-2-4)
      - [6.2.5. 位姿估计](#sec-6-2-5)
    - [6.3. 空间结构构建](#sec-6-3)
      - [6.3.1. 空间关系抽取](#sec-6-3-1)
      - [6.3.2. 场景图生成](#sec-6-3-2)
      - [6.3.3. 布局估计与房间解析](#sec-6-3-3)
      - [6.3.4. 动作检测](#sec-6-3-4)
      - [6.3.5. 建图与 SLAM](#sec-6-3-5)
    - [6.4. 时空感知](#sec-6-4)
      - [6.4.1. 场景流估计](#sec-6-4-1)
      - [6.4.2. 目标跟踪](#sec-6-4-2)
      - [6.4.3. 时序定位](#sec-6-4-3)
    - [6.5. 多模态空间感知](#sec-6-5)
      - [6.5.1. 视听空间定位](#sec-6-5-1)
      - [6.5.2. 视觉语言定位](#sec-6-5-2)
  - [7. 空间推理](#sec-7)
    - [7.1. 基于规则的符号空间推理](#sec-7-1)
      - [7.1.1. 几何与代数推理](#sec-7-1-1)
      - [7.1.2. 物理推理](#sec-7-1-2)
      - [7.1.3. 拓扑推理与基于图的推理](#sec-7-1-3)
      - [7.1.4. 基于约束的空间求解](#sec-7-1-4)
      - [7.1.5. 基于规则的推理与程序化推理](#sec-7-1-5)
      - [7.1.6. 因果推理](#sec-7-1-6)
    - [7.2. 基于学习的空间推理](#sec-7-2)
      - [7.2.1. 隐式神经空间推理](#sec-7-2-1)
      - [7.2.2. 显式结构化神经推理](#sec-7-2-2)
      - [7.2.3. 几何感知的神经空间推理](#sec-7-2-3)
      - [7.2.4. 面向空间推理的可微优化层](#sec-7-2-4)
      - [7.2.5. 具有空间归纳偏置的强化学习](#sec-7-2-5)
      - [7.2.6. 多智能体空间推理](#sec-7-2-6)
    - [7.3. 基础模型驱动的空间推理](#sec-7-3)
      - [7.3.1. 以 LLM/VLM 为中心的空间推理](#sec-7-3-1)
      - [7.3.2. 基于 VLA 的空间推理](#sec-7-3-2)
      - [7.3.3. 用于空间推理的思维链](#sec-7-3-3)
      - [7.3.4. 面向空间推理的代码/DSL 生成](#sec-7-3-4)
      - [7.3.5. 工具增强推理](#sec-7-3-5)
      - [7.3.6. 检索与记忆增强的空间推理](#sec-7-3-6)
      - [7.3.7. 基于智能体的空间推理](#sec-7-3-7)
      - [7.3.8. 基于世界模型的空间推理](#sec-7-3-8)
    - [7.4. 混合空间推理](#sec-7-4)
    - [7.5. 空间推理评测基准](#sec-7-5)
  - [8. 空间重建与生成](#sec-8)
    - [8.1. 2D 空间生成](#sec-8-1)
      - [8.1.1. 文本到图像生成](#sec-8-1-1)
      - [8.1.2. 具备 2D 空间感知能力的图像生成](#sec-8-1-2)
      - [8.1.3. 2D 空间修补与编辑](#sec-8-1-3)
    - [8.2. 3D 空间重建与生成](#sec-8-2)
      - [8.2.1. 3D 物体合成](#sec-8-2-1)
      - [8.2.2. 3D 场景合成](#sec-8-2-2)
      - [8.2.3. 3D 场景重建](#sec-8-2-3)
      - [8.2.4. 3D 全景合成](#sec-8-2-4)
      - [8.2.5. 3D 场景编辑](#sec-8-2-5)
    - [8.3. 视频空间生成](#sec-8-3)
      - [8.3.1. 文本到视频生成](#sec-8-3-1)
      - [8.3.2. 空间可控视频生成](#sec-8-3-2)
      - [8.3.3. 时序可控视频生成](#sec-8-3-3)
      - [8.3.4. 其他可控视频生成](#sec-8-3-4)
      - [8.3.5. 视频编辑](#sec-8-3-5)
    - [8.4. 运动生成](#sec-8-4)
      - [8.4.1. 人体运动生成](#sec-8-4-1)
      - [8.4.2. 动物运动生成](#sec-8-4-2)
      - [8.4.3. 车辆运动规划](#sec-8-4-3)
      - [8.4.4. 运动编辑](#sec-8-4-4)
    - [8.5. 4D 空间生成](#sec-8-5)
      - [8.5.1. 文本到 4D 生成](#sec-8-5-1)
      - [8.5.2. 图像到 4D 生成](#sec-8-5-2)
      - [8.5.3. 视频到 4D 生成](#sec-8-5-3)
      - [8.5.4. 3D 到 4D 生成](#sec-8-5-4)
      - [8.5.5. 多条件 4D 生成](#sec-8-5-5)
    - [8.6. 世界建模](#sec-8-6)
      - [8.6.1. 表征式世界模型](#sec-8-6-1)
      - [8.6.2. 生成式世界模型](#sec-8-6-2)
      - [8.6.3. 心智世界建模](#sec-8-6-3)
    - [8.7. 程序化与符号空间生成](#sec-8-7)
- [🤖 第四部分 · 应用](#sec-P4)
  - [9. 面向具身系统的空间智能](#sec-9)
    - [9.1. 机器人操作](#sec-9-1)
    - [9.2. 自动驾驶](#sec-9-2)
    - [9.3. 可穿戴 AI 系统](#sec-9-3)
    - [9.4. 空中智能体](#sec-9-4)
    - [9.5. 仓储与工业物流](#sec-9-5)
  - [10. 面向虚拟现实的空间智能](#sec-10)
    - [10.1. AR/VR/XR](#sec-10-1)
    - [10.2. 娱乐](#sec-10-2)
  - [11. 面向地理空间系统的空间智能](#sec-11)
    - [11.1. 数字孪生](#sec-11-1)
    - [11.2. GeoAI](#sec-11-2)
    - [11.3. 航空航天工程](#sec-11-3)
  - [12. 面向生物医学与自然科学的空间智能](#sec-12)
    - [12.1. 医学与临床医疗](#sec-12-1)
    - [12.2. 自然科学](#sec-12-2)
  - [13. 面向智能辅助的空间智能](#sec-13)
    - [13.2. 系统概述](#sec-13-2)
    - [13.3. 关键任务 1：管理物理环境](#sec-13-3)
    - [13.4. 关键任务 2：共同居住与协作](#sec-13-4)
    - [13.5. 关键任务 3：增强弱势用户的自主能力](#sec-13-5)
    - [13.7. 挑战](#sec-13-7)
  - [14. 面向其他领域的空间智能](#sec-14)
    - [14.1. 建筑、工程与施工](#sec-14-1)
    - [14.2. 体育分析与运动表现](#sec-14-2)
    - [14.3. 文化遗产与考古学](#sec-14-3)
    - [14.4. 海洋与水下系统](#sec-14-4)
    - [14.5. 零售与智能空间](#sec-14-5)
- [🔮 第五部分 · 讨论与未来](#sec-P5)
  - [15. 基础：空间智能需要什么](#sec-15)
    - [15.1. 空间可观测性与可辨识性](#sec-15-1)
    - [15.2. 表征与状态的充分性](#sec-15-2)
    - [15.3. 持久世界状态与信念更新](#sec-15-3)
    - [15.4. 预测有效性与物理基础](#sec-15-4)
    - [15.5. 情境化与交互式空间智能](#sec-15-5)
  - [16. 研究空白与未来方向](#sec-16)
    - [16.1. 闭环各环节中的研究空白](#sec-16-1)
    - [16.2. 基准评测中的空白](#sec-16-2)
    - [16.3. 部署瓶颈](#sec-16-3)
    - [16.4. 未来方向](#sec-16-4)
- [🚀 实用链接](#sec-links)
- [❤️ 引用](#sec-citation)

---

<a name="sec-P1"></a>

# 🏛 第一部分 · 引言与背景

<p align="center">
  <img src="assets/part1.jpg" width="90%" alt="空间表征的五个时代：从符号地图到世界模型。">
</p>
<p align="center"><sub><b>图 I.</b> 空间表征的五个时代：从符号地图到世界模型。</sub></p>

<a name="sec-1"></a>

## 1. 空间智能：一种新兴的 AI 范式

[阅读第 1 章](https://spatial-agi.github.io/read/chapter-1/) · [本章参考文献](bib/chapters/01.zh-CN.md) · [本章英文清单](README.md#sec-1)

<a name="sec-1-1"></a>

### 1.1. 为什么是空间智能？为什么是现在？

<p align="center">
  <img src="assets/shifts.jpg" width="88%" alt="图 1.1 — 空间智能背后的四大转变">
</p>
<p align="center"><sub><b>图 1.1.</b> 推动空间智能发展的四大转变。如今，世界模型、学习方法和多模态感知的研究都以一组共同的问题为出发点，这些问题源于计算机视觉、机器人学和空间认知。</sub></p>

**2025**

- [**从词语到世界：空间智能是 AI 的下一个前沿**（From Words to Worlds: Spatial Intelligence is AI’s Next Frontier） ![Paper][venue-paper]](https://drfeifei.substack.com/p/from-words-to-worlds-spatial-intelligence) <!-- 25 -->
- [**欢迎来到经验时代。Google DeepMind。(2025)**（Welcome to the Era of Experience. Google DeepMind.(2025)） ![Paper][venue-paper]](https://storage.googleapis.com/deepmind-media/Era-of-Experience%20/The%20Era%20of%20Experience%20Paper.pdf) <!-- 25 -->

**2020**

- [**语言模型是少样本学习器**（Language Models are Few-Shot Learners） ![Paper][venue-neurips]](https://arxiv.org/abs/2005.14165) <!-- 05-20 -->

**2020 年以前**

- [**ViLBERT：为视觉与语言任务预训练与具体任务无关的视觉语言表征**（ViLBERT: Pretraining Task-Agnostic Visiolinguistic Representations for Vision-and-Language Tasks） ![Paper][venue-neurips]](https://arxiv.org/abs/1908.02265) <!-- 08-19 -->
- [**BERT：用于语言理解的深度双向 Transformer 预训练**（BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding） ![Paper][venue-acl]](https://arxiv.org/abs/1810.04805) <!-- 10-18 -->
- [**世界模型**（World Models） ![Paper][venue-arxiv]](https://arxiv.org/abs/1803.10122) <!-- 03-18 -->
- [**深度学习**（Deep Learning） ![Paper][venue-book]](https://www.deeplearningbook.org/) <!-- 16 -->
- [**用于图像识别的深度残差学习**（Deep Residual Learning for Image Recognition） ![Paper][venue-cvpr]](https://arxiv.org/abs/1512.03385) <!-- 12-15 -->
- [**Manhattan World：基于贝叶斯推断从单张图像估计罗盘方向**（Manhattan World: compass direction from a single image by Bayesian inference） ![Paper][venue-iccv]](https://doi.org/10.1109/iccv.1999.790349) <!-- 99 -->

<a name="sec-1-2"></a>

### 1.2. 历史演进与里程碑

<p align="center">
  <img src="assets/five-eras.jpg" width="90%" alt="空间智能的五个时代：从符号表征到可执行的世界模型">
</p>
<p align="center"><sub><b>图 1.2.</b> 空间智能的五个时代：从符号表征到可执行世界模型。</sub></p>

<p align="center"><sub><b>表 1.1.</b> 五个时代中的空间表征、任务与方法。</sub></p>

| | **I. 符号与认知**<br>20 世纪 50 年代至 80 年代 | **II. 几何与概率**<br>20 世纪 80 年代至 2012 年 | **III. 基于学习**<br>2012–2019 | **IV. 基础模型**<br>2019–2023 | **V. 以世界为中心**<br>2023– |
|:--|:--|:--|:--|:--|:--|
| **空间被视为** | 离散符号与关系 | 不确定性下的度量几何 | 针对特定任务学习到的特征 | 共享的潜空间先验 | 可执行且持久的世界状态 |
| **核心表征** | 认知地图、拓扑图、谓词 | 占据栅格、地标地图、位姿图 | 特征图、深度图与光流图、点与体素特征 | 预训练嵌入、跨模态对齐、神经场 | 世界模型、以动作为条件的动力学、空间记忆 |
| **用途** | 通过符号运算进行规划与推理 | 从含噪的传感数据中估计相互一致的位姿和地图 | 完成检测、深度估计和运动估计等感知任务 | 跨任务、模态与环境的迁移 | 长时程预测、规划与交互 |
| **典型方法** | 启发式搜索、基于规则的规划、逻辑 | 贝叶斯滤波、非线性最小二乘、多视图几何 | 有监督与自监督深度网络 | 大规模预训练、对比对齐、指令微调 | 以动作为条件的预测、记忆、闭环学习 |
| **主要领域** | 认知科学、经典人工智能、早期机器人学 | 机器人学、摄影测量与视觉、GIS | 计算机视觉、自动驾驶 | 多模态人工智能、神经渲染、具身智能 | 具身智能、仿真与数字孪生、AR/VR |
| **尚未解决的问题** | 语义由规则指定，无法从含噪的感知数据中推断 | 特征与流程依赖人工设计 | 每项任务各用一个模型，缺乏持久的世界模型 | 缺乏可由动作更新的持久状态 | 仍待解决的问题是在运动和部分可观测条件下如何保持长时程一致性 |

**2026**

- [**超越像素历史：具有持久 3D 状态的世界模型**（Beyond Pixel Histories: World Models with Persistent 3D State） ![Paper][venue-arxiv]](https://arxiv.org/abs/2603.03482) <!-- 03-26 -->

**2025**

- [**利用视频基础模型为物理 AI 进行世界仿真**（World Simulation with Video Foundation Models for Physical AI） ![Paper][venue-arxiv]](https://arxiv.org/abs/2511.00062) <!-- 10-25 -->

<a name="sec-1-2-1"></a>

#### 1.2.1. 第一个时代：符号与认知空间计算（20 世纪 50 年代至 80 年代）

| 年份 | 里程碑 | 领域 | 参考文献 |
|:--:|:--|:--|:--|
| 1948 | 认知地图 | 认知与符号人工智能 | [大鼠与人类的认知地图。](https://doi.org/10.1037/h0061626) |
| 1956 | 达特茅斯研讨会 | 认知与符号人工智能 | [达特茅斯人工智能夏季研究项目提案](https://www-formal.stanford.edu/jmc/history/dartmouth/dartmouth.html) |
| 1959 | Dijkstra | 认知与符号人工智能 | [关于图的两个问题的札记](https://doi.org/10.1007/BF01386390) |
| 1966 | Shakey（1966–72） | 机器人学与建图 | [机器人 Shakey](https://www.sri.com/wp-content/uploads/2021/12/629.pdf) |
| 1968 | A* 搜索 | 认知与符号人工智能 | [用启发式方法确定最小代价路径的形式化基础](https://doi.org/10.1109/TSSC.1968.300136) |
| 1971 | 心理旋转 | 认知与符号人工智能 | [三维物体的心理旋转](https://doi.org/10.1126/science.171.3972.701) |
| 1971 | STRIPS | 认知与符号人工智能 | [STRIPS：将定理证明应用于问题求解的新方法](https://doi.org/10.1016/0004-3702%2871%2990010-5) |
| 1972 | SHRDLU | 认知与符号人工智能 | [理解自然语言](https://doi.org/10.1016/0010-0285%2872%2990002-3) |
| 1974 | 框架 | 认知与符号人工智能 | [一种知识表示框架](https://dspace.mit.edu/entities/publication/0eca0164-cb5f-42de-8c86-43f54b23306d) |
| 1978 | TOUR 模型 | 认知与符号人工智能 | [空间知识建模\*](https://doi.org/10.1207/s15516709cog0202_3) |
| 1978 | 海马体地图 | 认知与符号人工智能 | [海马体作为认知地图](https://books.google.com.sg/books?id=trR-AAAAIAAJ) |

<a name="sec-1-2-2"></a>

#### 1.2.2. 第二个时代：几何与概率空间建模（20 世纪 80 年代至 2012 年）

| 年份 | 里程碑 | 领域 | 参考文献 |
|:--:|:--|:--|:--|
| 1981 | RANSAC | 几何与三维视觉 | [随机采样一致性：一种模型拟合范式及其在图像分析与自动制图中的应用](https://doi.org/10.1145/358669.358692) |
| 1981 | 八点算法 | 几何与三维视觉 | [一种从两幅投影重建场景的计算机算法](https://doi.org/10.1038/293133a0) |
| 1982 | Lucas–Kanade | 几何与三维视觉 | [一种迭代图像配准技术及其在立体视觉中的应用](https://ijcai.org/Proceedings/81-2/Papers/017.pdf) |
| 1982 | Marr 的《视觉》 | 几何与三维视觉 | [视觉：对人类视觉信息表征与处理的计算研究](https://doi.org/10.7551/mitpress/9780262514620.001.0001) |
| 1983 | 区间代数 | 认知与符号人工智能 | [维护关于时间区间的知识](https://doi.org/10.1145/182.358434) |
| 1983 | 《心智的框架》 | 认知与符号人工智能 | [心智的框架：多元智能理论](https://books.google.com/books?vid=ISBN9780465024339) |
| 1985 | 占据栅格 | 机器人学与建图 | [基于广角声呐的高分辨率地图](https://doi.org/10.1109/ROBOT.1985.1087316) |
| 1986 | 随机地图 | 机器人学与建图 | [论空间不确定性的表征与估计](https://doi.org/10.1177/027836498600500404) |
| 1986 | 包容架构 | 机器人学与建图 | [一种用于移动机器人的鲁棒分层控制系统](https://doi.org/10.1109/JRA.1986.1087032) |
| 1987 | 移动立方体法 | 几何与三维视觉 | [移动立方体法：一种高分辨率 3D 表面构建算法](https://doi.org/10.1145/280811.281026) |
| 1992 | ICP | 几何与三维视觉 | [一种 3D 形状配准方法](https://doi.org/10.1109/34.121791) |
| 1992 | RCC | 认知与符号人工智能 | [一种基于区域与连接的空间逻辑](https://openalex.org/W852874) |
| 1992 | Tomasi–Kanade | 几何与三维视觉 | [正交投影下从图像流恢复形状与运动：一种分解方法](https://doi.org/10.1007/BF00129684) |
| 1993 | GIScience | 几何与三维视觉 | [地理信息科学](https://doi.org/10.1080/02693799208901893) |
| 1996 | 体积融合 | 几何与三维视觉 | [一种根据距离图像构建复杂模型的体积法](https://doi.org/10.1145/237170.237269) |
| 1997 | 位姿图 | 机器人学与建图 | [面向环境建图的全局一致性测距扫描配准](https://doi.org/10.1023/A:1008854305733) |
| 1999 | MCL | 机器人学与建图 | [移动机器人的蒙特卡洛定位](https://doi.org/10.1109/ROBOT.1999.772544) |
| 1999 | 光束法平差 | 几何与三维视觉 | [光束法平差——现代方法综述](https://doi.org/10.1007/3-540-44480-7_21) |
| 1999 | SIFT | 几何与三维视觉 | [从尺度不变关键点提取具有区分性的图像特征](https://doi.org/10.1023/B:VISI.0000029664.99615.94) |
| 2000 | 多视图几何 | 几何与三维视觉 | [计算机视觉中的多视图几何](https://doi.org/10.1017/cbo9780511811685) |
| 2002 | FastSLAM | 机器人学与建图 | [FastSLAM：同时定位与建图问题的因子化解决方案](https://www.aaai.org/Library/AAAI/2002/aaai02-089.php) |
| 2005 | Stanley | 机器人学与建图 | [Stanley：赢得 DARPA 大挑战赛的机器人](https://doi.org/10.1002/rob.20147) |
| 2005 | 网格细胞 | 认知与符号人工智能 | [内嗅皮层中空间地图的微结构](https://doi.org/10.1038/nature03721) |
| 2006 | GraphSLAM | 机器人学与建图 | [Graph SLAM 算法及其在城市结构大规模建图中的应用](https://doi.org/10.1177/0278364906065387) |
| 2006 | Photo Tourism | 几何与三维视觉 | [照片之旅：在 3D 空间中探索照片集](https://doi.org/10.1145/1141911.1141964) |
| 2007 | MonoSLAM | 机器人学与建图 | [MonoSLAM：实时单相机 SLAM](https://doi.org/10.1109/TPAMI.2007.1049) |
| 2007 | PTAM | 机器人学与建图 | [面向小型 AR 工作空间的并行跟踪与建图](https://doi.org/10.1109/ISMAR.2007.4538852) |
| 2009 | ImageNet | 学习型感知 | [ImageNet：大规模分层图像数据库](https://doi.org/10.1109/CVPR.2009.5206848) |
| 2011 | KinectFusion | 几何与三维视觉 | [KinectFusion：实时稠密表面建图与跟踪](https://doi.org/10.1109/ISMAR.2011.6092378) |

<a name="sec-1-2-3"></a>

#### 1.2.3. 第三个时代：基于学习的空间建模（2012–2019 年）

| 年份 | 里程碑 | 领域 | 参考文献 |
|:--:|:--|:--|:--|
| 2012 | AlexNet | 学习型感知 | [基于深度卷积神经网络的 ImageNet 分类](https://proceedings.neurips.cc/paper/2012/hash/c399862d3b9d6b76c8436e924a68c45b-Abstract.html) |
| 2013 | OctoMap | 机器人学与建图 | [OctoMap：一种基于八叉树的高效概率 3D 建图框架](https://doi.org/10.1007/s10514-012-9321-0) |
| 2014 | LOAM | 机器人学与建图 | [LOAM：实时激光雷达里程计与建图](https://doi.org/10.15607/RSS.2014.X.007) |
| 2014 | R-CNN | 学习型感知 | [用于精确目标检测与语义分割的多层次丰富特征](https://arxiv.org/abs/1311.2524) |
| 2014 | 单目深度 | 学习型感知 | [利用多尺度深度网络从单张图像预测深度图](https://arxiv.org/abs/1406.2283) |
| 2015 | FCN | 学习型感知 | [用于语义分割的全卷积网络](https://arxiv.org/abs/1411.4038) |
| 2015 | ORB-SLAM | 机器人学与建图 | [ORB-SLAM：一种通用且精确的单目 SLAM 系统](https://arxiv.org/abs/1502.00956) |
| 2015 | ResNet | 学习型感知 | [用于图像识别的深度残差学习](https://arxiv.org/abs/1512.03385) |
| 2016 | FlowNet | 学习型感知 | [FlowNet：使用卷积网络学习光流](https://arxiv.org/abs/1504.06852) |
| 2016 | Faster R-CNN | 学习型感知 | [Faster R-CNN：利用区域建议网络实现实时目标检测](https://arxiv.org/abs/1506.01497) |
| 2016 | COLMAP | 几何与三维视觉 | [重新审视从运动恢复结构的方法](https://doi.org/10.1109/CVPR.2016.445) |
| 2016 | Cartographer | 机器人学与建图 | [2D 激光雷达 SLAM 中的实时回环检测](https://doi.org/10.1109/ICRA.2016.7487258) |
| 2016 | YOLO | 学习型感知 | [只需看一眼：统一的实时目标检测](https://arxiv.org/abs/1506.02640) |
| 2017 | Mask R-CNN | 学习型感知 | [Mask R-CNN](https://arxiv.org/abs/1703.06870) |
| 2017 | Transformer | 基础模型与多模态 | [注意力就是你所需要的一切](https://arxiv.org/abs/1706.03762) |
| 2017 | PointNet | 学习型感知 | [PointNet：面向 3D 分类和分割的点集深度学习](https://arxiv.org/abs/1612.00593) |
| 2017 | SfMLearner | 学习型感知 | [从视频中无监督学习深度与自我运动](https://arxiv.org/abs/1704.07813) |
| 2018 | DeepVO | 学习型感知 | [DeepVO：基于深度循环卷积神经网络的端到端视觉里程计](https://arxiv.org/abs/1709.08429) |
| 2018 | BERT | 基础模型与多模态 | [BERT：面向语言理解的深度双向 Transformer 预训练](https://arxiv.org/abs/1810.04805) |
| 2018 | Gibson | 机器人学与建图 | [Gibson Env：面向具身智能体的真实世界感知](https://arxiv.org/abs/1808.10654) |
| 2018 | MVSNet | 几何与三维视觉 | [MVSNet：面向非结构化多视图立体视觉的深度推断](https://arxiv.org/abs/1804.02505) |
| 2018 | VoxelNet | 学习型感知 | [VoxelNet：基于点云的 3D 目标检测端到端学习](https://arxiv.org/abs/1711.06396) |
| 2018 | 世界模型 | 智能体与世界模型 | [世界模型](https://arxiv.org/abs/1803.10122) |

<a name="sec-1-2-4"></a>

#### 1.2.4. 第四个时代：基于大型基础模型的空间建模（2019–2023 年）

| 年份 | 里程碑 | 领域 | 参考文献 |
|:--:|:--|:--|:--|
| 2019 | DeepSDF | 几何与三维视觉 | [DeepSDF：学习用于形状表征的连续符号距离函数](https://arxiv.org/abs/1901.05103) |
| 2019 | Dreamer | 智能体与世界模型 | [以梦境实现控制：通过潜空间中的想象学习行为](https://arxiv.org/abs/1912.01603) |
| 2019 | Habitat | 机器人学与建图 | [Habitat：具身智能研究平台](https://arxiv.org/abs/1904.01201) |
| 2019 | OccNet | 几何与三维视觉 | [占据网络：在函数空间中学习 3D 重建](https://arxiv.org/abs/1812.03828) |
| 2020 | DETR | 学习型感知 | [基于 Transformer 的端到端目标检测](https://arxiv.org/abs/2005.12872) |
| 2020 | GPT-3 | 基础模型与多模态 | [语言模型是少样本学习器](https://arxiv.org/abs/2005.14165) |
| 2020 | MuZero | 智能体与世界模型 | [用学习得到的模型进行规划，掌握 Atari、围棋、国际象棋与将棋](https://arxiv.org/abs/1911.08265) |
| 2020 | NeRF | 几何与三维视觉 | [NeRF：将场景表征为神经辐射场以实现新视角合成](https://arxiv.org/abs/2003.08934) |
| 2020 | LSS | 学习型感知 | [提升、溅射、投射：通过隐式 3D 反投影对任意相机组采集的图像进行编码](https://arxiv.org/abs/2008.05711) |
| 2020 | ViT | 基础模型与多模态 | [一张图像胜过 16x16 个词：面向大规模图像识别的 Transformer](https://arxiv.org/abs/2010.11929) |
| 2021 | CLIP | 基础模型与多模态 | [从自然语言监督中学习可迁移的视觉模型](https://arxiv.org/abs/2103.00020) |
| 2021 | DROID-SLAM | 机器人学与建图 | [DROID-SLAM：面向单目、立体与 RGB-D 相机的深度视觉 SLAM](https://arxiv.org/abs/2108.10869) |
| 2022 | 思维链提示 | 认知与符号人工智能 | [思维链提示激发大语言模型的推理能力](https://arxiv.org/abs/2201.11903) |
| 2022 | Flamingo | 基础模型与多模态 | [Flamingo：面向少样本学习的视觉语言模型](https://arxiv.org/abs/2204.14198) |
| 2022 | Gato | 智能体与世界模型 | [一个通才智能体](https://arxiv.org/abs/2205.06175) |
| 2022 | Instant-NGP | 几何与三维视觉 | [采用多分辨率哈希编码的即时神经图形基元](https://arxiv.org/abs/2201.05989) |
| 2022 | RT-1 | 机器人学与建图 | [RT-1：面向大规模真实世界控制的机器人 Transformer](https://arxiv.org/abs/2212.06817) |
| 2022 | ReAct | 认知与符号人工智能 | [ReAct：在语言模型中协同推理与行动](https://arxiv.org/abs/2210.03629) |

<a name="sec-1-2-5"></a>

#### 1.2.5. 第五个时代：以世界为中心的空间智能（2023 年至今）

| 年份 | 里程碑 | 领域 | 参考文献 |
|:--:|:--|:--|:--|
| 2023 | 3DGS | 几何与三维视觉 | [用于实时辐射场渲染的 3D 高斯溅射](https://arxiv.org/abs/2308.04079) |
| 2023 | GPT-4 | 基础模型与多模态 | [GPT-4 技术报告](https://arxiv.org/abs/2303.08774) |
| 2023 | PaLM-E | 机器人学与建图 | [PaLM-E：一个具身多模态语言模型](https://arxiv.org/abs/2303.03378) |
| 2023 | SAM | 学习型感知 | [分割一切](https://arxiv.org/abs/2304.02643) |
| 2023 | Voyager | 智能体与世界模型 | [Voyager：基于大语言模型的开放式具身智能体](https://arxiv.org/abs/2305.16291) |
| 2023 | I-JEPA | 智能体与世界模型 | [基于联合嵌入预测架构的图像自监督学习](https://arxiv.org/abs/2301.08243) |
| 2023 | RT-2 | 机器人学与建图 | [RT-2：视觉-语言-动作模型将网络知识迁移至机器人控制](https://arxiv.org/abs/2307.15818) |
| 2023 | DINOv2 | 学习型感知 | [DINOv2：无监督学习鲁棒视觉特征](https://arxiv.org/abs/2304.07193) |
| 2023 | LLaVA | 基础模型与多模态 | [视觉指令微调](https://arxiv.org/abs/2304.08485) |
| 2024 | DreamerV3 | 智能体与世界模型 | [通过世界模型掌握多种领域的任务](https://arxiv.org/abs/2301.04104) |
| 2024 | Habitat 3.0 | 机器人学与建图 | [Habitat 3.0：人类、化身与机器人的共同栖息地](https://arxiv.org/abs/2310.13724) |
| 2024 | DUSt3R | 几何与三维视觉 | [DUSt3R：让 3D 几何视觉变得简单](https://arxiv.org/abs/2312.14132) |
| 2024 | Depth Anything | 学习型感知 | [Depth Anything：释放大规模无标签数据的潜力](https://arxiv.org/abs/2401.10891) |
| 2024 | Genie | 智能体与世界模型 | [Genie：生成式交互环境](https://arxiv.org/abs/2402.15391) |
| 2024 | OpenVLA | 机器人学与建图 | [OpenVLA：一个开源视觉-语言-动作模型](https://arxiv.org/abs/2406.09246) |
| 2024 | SpatialVLM | 基础模型与多模态 | [SpatialVLM：赋予视觉语言模型空间推理能力](https://arxiv.org/abs/2401.12168) |
| 2024 | $_0$ | 机器人学与建图 | [π₀：面向通用机器人控制的视觉-语言-动作流模型](https://arxiv.org/abs/2410.24164) |
| 2024 | Sora | 智能体与世界模型 | [作为世界模拟器的视频生成模型](https://openai.com/index/video-generation-models-as-world-simulators/) |
| 2025 | V-JEPA 2 | 智能体与世界模型 | [V-JEPA 2：自监督视频模型实现理解、预测与规划](https://arxiv.org/abs/2506.09985) |
| 2025 | VGGT | 几何与三维视觉 | [VGGT：以视觉几何为基础的 Transformer](https://arxiv.org/abs/2503.11651) |
| 2025 | Cosmos | 智能体与世界模型 | [Cosmos：面向物理 AI 的世界基础模型平台](https://arxiv.org/abs/2501.03575) |
| 2026 | Genie 3 | 智能体与世界模型 | [Genie 3：世界模型的新前沿](https://deepmind.google/blog/genie-3-a-new-frontier-for-world-models/) |
| 2026 | Marble | 智能体与世界模型 | [Marble：多模态世界模型](https://worldlabs.ai/blog/marble-world-model) |

<a name="sec-2"></a>

## 2. 不断演进的定义：重新审视空间智能

[阅读第 2 章](https://spatial-agi.github.io/read/chapter-2/) · [本章参考文献](bib/chapters/02.zh-CN.md) · [本章英文清单](README.md#sec-2)

<a name="sec-2-1"></a>

### 2.1. 空间智能全景

<p align="center"><sub><b>表 2.1.</b> 不同学科如何刻画空间智能：主要关注点、表征、典型任务与评估重点。</sub></p>

| 学科 | 主要关注点 | 表征 | 典型任务 | 评估重点 |
|:--|:--|:--|:--|:--|
| **计算机视觉与图形学** | 恢复几何结构，保持场景外观在不同视角下的一致性 | 深度图、多视图几何、网格、神经场（NeRF）、3D 高斯表征 | 深度/位姿估计、3D 重建、神经渲染、场景合成 | 几何一致性、渲染保真度、视角合成质量 |
| **机器人学与具身智能** | 物理约束下的感知–动作耦合 | 占据栅格、语义地图、位姿图、可供性地图、用于规划的世界模型 | SLAM、导航、操作、运动规划、闭环控制 | 任务成功率、鲁棒性、实时性能、动态环境中的泛化能力 |
| **GIS 与大规模空间建模** | 全球尺度的空间抽象、查询与规划 | 大地坐标系、地图图层、空间图、空间数据库 | 路径优化、空间分析、轨迹分析、城市尺度仿真 | 全局一致性、查询准确性、可扩展性、长时程规划效用 |
| **心理学与心理测量学** | 测量和训练个体的空间能力 | 空间能力的因子模型（旋转、可视化、定向）、标准化测验组合 | 心理旋转测验、折纸、视角采择、空间可视化评估 | 测验的信度与效度、个体差异、可塑性与迁移 |
| **认知科学与神经科学** | 人类空间认知与内部表征的机制 | 认知地图、心理意象、空间记忆表征、神经编码假说 | 心理旋转、导航研究、空间记忆与注意实验 | 行为效度、解释力、神经机制的合理性 |
| **语言学与空间语言** | 语言如何对空间关系进行编码、图式化和约束 | 空间介词与封闭词类表达的关系、参照系（内在、相对、绝对） | 空间指代消解、跨语言比较、结合实际环境理解指令 | 描述充分性、跨语言覆盖度、语言与实际环境的对应准确度 |
| **社会视角与以人为中心的视角** | 社会情境与共享环境中的空间行为 | 人际距离学、社会空间图式、交互空间线索、情境模型 | 人–机器人交互、社交导航、空间语言语用学、协作任务 | 交互自然度、安全性、与人类规范和意图的一致性 |

**2025**

- [**人工智能时代的地理信息科学：迈向自主 GIS 的研究议程**（GIScience in the era of Artificial Intelligence: a research agenda towards Autonomous GIS） ![Paper][venue-annals-of-gis]](https://arxiv.org/abs/2503.23633) <!-- 03-25 -->

**2024**

- [**在空间中思考：多模态大语言模型如何看见、记忆与回忆空间**（Thinking in Space: How Multimodal Large Language Models See, Remember, and Recall Spaces） ![Paper][venue-cvpr]](https://arxiv.org/abs/2412.14171) [![Star](https://img.shields.io/github/stars/vision-x-nyu/thinking-in-space.svg?style=social&label=Star)](https://github.com/vision-x-nyu/thinking-in-space) <!-- 12-24 -->
- [**RoboTwin：基于生成式数字孪生的双臂机器人基准（早期版本）**（RoboTwin: Dual-Arm Robot Benchmark with Generative Digital Twins (Early Version)） ![Paper][venue-eccvw]](https://arxiv.org/abs/2409.02920) [![Star](https://img.shields.io/github/stars/RoboTwin-Platform/RoboTwin.svg?style=social&label=Star)](https://github.com/RoboTwin-Platform/RoboTwin/tree/early_version) <!-- 09-24 -->
- [**GPT-4V(ision) 是一种与人类判断一致的文本到 3D 生成评估器**（GPT-4V(ision) is a Human-Aligned Evaluator for Text-to-3D Generation） ![Paper][venue-cvpr]](https://arxiv.org/abs/2401.04092) [![Star](https://img.shields.io/github/stars/3DTopia/GPTEval3D.svg?style=social&label=Star)](https://github.com/3DTopia/GPTEval3D) <!-- 01-24 -->
- [**SpatialVLM：赋予视觉语言模型空间推理能力**（SpatialVLM: Endowing Vision-Language Models with Spatial Reasoning Capabilities） ![Paper][venue-cvpr]](https://arxiv.org/abs/2401.12168) <!-- 01-24 -->

**2023**

- [**用于实时辐射场渲染的 3D 高斯溅射**（3D Gaussian Splatting for Real-Time Radiance Field Rendering） ![Paper][venue-tog]](https://arxiv.org/abs/2308.04079) [![Star](https://img.shields.io/github/stars/graphdeco-inria/gaussian-splatting.svg?style=social&label=Star)](https://github.com/graphdeco-inria/gaussian-splatting) <!-- 08-23 -->
- [**RT-2：视觉-语言-动作模型将网络知识迁移至机器人控制**（RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control） ![Paper][venue-corl]](https://arxiv.org/abs/2307.15818) <!-- 07-23 -->
- [**PaLM-E：具身多模态语言模型**（PaLM-E: An Embodied Multimodal Language Model） ![Paper][venue-icml]](https://arxiv.org/abs/2303.03378) [![Star](https://img.shields.io/github/stars/kyegomez/PALM-E.svg?style=social&label=Star)](https://github.com/kyegomez/PALM-E) <!-- 03-23 -->

**2022**

- [**RingMo：基于掩码图像建模的遥感基础模型**（RingMo: A Remote Sensing Foundation Model With Masked Image Modeling） ![Paper][venue-tgrs]](https://doi.org/10.1109/TGRS.2022.3194732) <!-- 22 -->
- [**SatMAE：面向时序与多光谱卫星影像的 Transformer 预训练**（SatMAE: Pre-training Transformers for Temporal and Multi-Spectral Satellite Imagery） ![Paper][venue-neurips]](https://arxiv.org/abs/2207.08051) [![Star](https://img.shields.io/github/stars/sustainlab-group/SatMAE.svg?style=social&label=Star)](https://github.com/sustainlab-group/SatMAE) <!-- 07-22 -->

**2021**

- [**面向自动驾驶的大规模交互式运动预测：Waymo Open Motion 数据集**（Large Scale Interactive Motion Forecasting for Autonomous Driving : The Waymo Open Motion Dataset） ![Paper][venue-iccv]](https://arxiv.org/abs/2104.10133) <!-- 04-21 -->

**2020**

- [**NeRF：将场景表示为用于视角合成的神经辐射场**（NeRF: representing scenes as neural radiance fields for view synthesis） ![Paper][venue-cacm]](https://arxiv.org/abs/2003.08934) [![Star](https://img.shields.io/github/stars/bmild/nerf.svg?style=social&label=Star)](https://github.com/bmild/nerf) <!-- 03-20 -->

**2020 年以前**

- [**Gibson Env：面向具身智能体的真实世界感知**（Gibson Env: Real-World Perception for Embodied Agents） ![Paper][venue-cvpr]](https://arxiv.org/abs/1808.10654) [![Star](https://img.shields.io/github/stars/StanfordVL/GibsonEnv.svg?style=social&label=Star)](https://github.com/StanfordVL/GibsonEnv) <!-- 08-18 -->
- [**概率机器人学**（Probabilistic Robotics） ![Paper][venue-book]](https://books.google.com/books?vid=ISBN9780262201629) <!-- 05 -->
- [**空间语义层次结构**（The Spatial Semantic Hierarchy） ![Paper][venue-paper]](https://doi.org/10.1016/s0004-3702%2800%2900017-5) <!-- 00 -->
- [**空间语言与空间认知：从何而来，向何处去？**（Whence and whither in spatial language and spatial cognition?） ![Paper][venue-paper]](https://doi.org/10.1017/s0140525x00029927) <!-- 93 -->
- [**地理信息科学**（Geographical information science） ![Paper][venue-ijgis]](https://doi.org/10.1080/02693799208901893) <!-- 92 -->
- [**三维物体的心理旋转**（Mental Rotation of Three-Dimensional Objects） ![Paper][venue-science]](https://doi.org/10.1126/science.171.3972.701) <!-- 71 -->

<a name="sec-2-2"></a>

### 2.2. 定义空间智能框架

<p align="center">
  <img src="assets/framework.jpg" width="86%" alt="图 2.1 — 空间智能表现为 AI 系统 𝒮 与其环境 ℰ 之间的闭环。感知模块将观测结果写入系统内部维护的、以世界为中心的空间表征 ℛ (𝒮)，推理模块进一步刻画当前状态，预测模块推演执行候选动作后状态如何演变，具身行动模块则读取该表征并对环境采取行动，环境的响应又成为新的观测对象。每个模块都标注了第 2.2.2 节中与之对应的算子。">
</p>
<p align="center"><sub><b>图 2.1.</b> 空间智能表现为 AI 系统 <i>𝒮</i> 与其环境 <i>ℰ</i> 之间的闭环。感知模块将观测结果写入系统内部维护的、以世界为中心的空间表征 <i>ℛ</i><sub><i>𝒮</i></sub>，推理模块进一步刻画当前状态，预测模块推演执行候选动作后状态如何演变，具身行动模块则读取该表征并对环境采取行动，环境的响应又成为新的观测对象。每个模块都标注了第 2.2.2 节中与之对应的算子。</sub></p>

**2026**

- [**空间理论：基础模型能否通过主动探索构建空间信念？**（Theory of Space: Can Foundation Models Construct Spatial Beliefs through Active Exploration?） ![Paper][venue-iclr]](https://arxiv.org/abs/2602.07055) <!-- 02-26 -->

**2025**

- [**具身智能：从 LLM 到世界模型**（Embodied AI: From LLMs to World Models） ![Paper][venue-arxiv]](https://arxiv.org/abs/2509.20021) <!-- 09-25 -->

---

<a name="sec-P2"></a>

# 🧱 第二部分 · 空间感知表征：构成空间的基本单元

<p align="center">
  <img src="assets/part2.jpg" width="90%" alt="同一对象在图像、深度图、点云、网格、体素、高斯分布、语言与音频中的表征。">
</p>
<p align="center"><sub><b>图 II.</b> 同一对象在图像、深度图、点云、网格、体素、高斯分布、语言与音频中的表征。</sub></p>

<a name="sec-4"></a>

## 4. 单模态空间表征

[阅读第 4 章](https://spatial-agi.github.io/read/chapter-4/) · [本章参考文献](bib/chapters/04.zh-CN.md) · [本章英文清单](README.md#sec-4)

<a name="sec-4-1"></a>

### 4.1. 2D

<p align="center">
  <img src="assets/figures/fig-4-1.jpg" width="72%" alt="图 4.1 — 本节的七种 2D 表征，均定义在图像网格 Ω ⊂ ℝ² 上：图像/视频、分割、深度、表面法线、边缘、光流与关键点。">
</p>
<p align="center"><sub><b>图 4.1.</b> 本节的七种 2D 表征，均定义在图像网格 Ω ⊂ ℝ<sup>2</sup> 上：图像/视频、分割、深度、表面法线、边缘、光流与关键点。</sub></p>

**2022**

- [**计算机视觉：算法与应用（第二版）**（Computer Vision: Algorithms and Applications, Second Edition） ![Paper][venue-book]](https://doi.org/10.1007/978-3-030-34372-9) <!-- 22 -->
- [**面向 2020 年代的 ConvNet**（A ConvNet for the 2020s） ![Paper][venue-cvpr]](https://arxiv.org/abs/2201.03545) [![Star](https://img.shields.io/github/stars/facebookresearch/ConvNeXt.svg?style=social&label=Star)](https://github.com/facebookresearch/ConvNeXt) <!-- 01-22 -->

**2021**

- [**Video Swin Transformer** ![Paper][venue-cvpr]](https://arxiv.org/abs/2106.13230) [![Star](https://img.shields.io/github/stars/SwinTransformer/Video-Swin-Transformer.svg?style=social&label=Star)](https://github.com/SwinTransformer/Video-Swin-Transformer) <!-- 06-21 -->
- [**ViViT：面向视频的视觉 Transformer**（ViViT: A Video Vision Transformer） ![Paper][venue-iccv]](https://arxiv.org/abs/2103.15691) [![Star](https://img.shields.io/github/stars/google-research/scenic.svg?style=social&label=Star)](https://github.com/google-research/scenic) <!-- 03-21 -->

**2020**

- [**URVOS：统一指代视频目标分割网络与大规模基准**（URVOS: Unified Referring Video Object Segmentation Network with a Large-Scale Benchmark） ![Paper][venue-eccv]](https://doi.org/10.1007/978-3-030-58555-6_13) [![Star](https://img.shields.io/github/stars/skynbe/Refer-Youtube-VOS.svg?style=social&label=Star)](https://github.com/skynbe/Refer-Youtube-VOS) <!-- 20 -->
- [**一张图像胜过 16x16 个词：面向大规模图像识别的 Transformer**（An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale） ![Paper][venue-iclr]](https://arxiv.org/abs/2010.11929) [![Star](https://img.shields.io/github/stars/google-research/vision_transformer.svg?style=social&label=Star)](https://github.com/google-research/vision_transformer) <!-- 10-20 -->

**2020 年以前**

- [**全景分割**（Panoptic Segmentation） ![Paper][venue-cvpr]](https://arxiv.org/abs/1801.00868) [![Star](https://img.shields.io/github/stars/cocodataset/panopticapi.svg?style=social&label=Star)](https://github.com/cocodataset/panopticapi) <!-- 01-18 -->
- [**用于人体姿态估计的堆叠沙漏网络**（Stacked Hourglass Networks for Human Pose Estimation） ![Paper][venue-eccv]](https://arxiv.org/abs/1603.06937) <!-- 03-16 -->
- [**利用 3D 卷积网络学习时空特征**（Learning Spatiotemporal Features with 3D Convolutional Networks） ![Paper][venue-iccv]](https://doi.org/10.1109/ICCV.2015.510) <!-- 15 -->
- [**FlowNet：利用卷积网络学习光流**（FlowNet: Learning Optical Flow with Convolutional Networks） ![Paper][venue-iccv]](https://arxiv.org/abs/1504.06852) <!-- 04-15 -->
- [**整体嵌套边缘检测**（Holistically-Nested Edge Detection） ![Paper][venue-iccv]](https://arxiv.org/abs/1504.06375) [![Star](https://img.shields.io/github/stars/s9xie/hed.svg?style=social&label=Star)](https://github.com/s9xie/hed) <!-- 04-15 -->
- [**基于卷积神经网络的大规模视频分类**（Large-Scale Video Classification with Convolutional Neural Networks） ![Paper][venue-cvpr]](https://doi.org/10.1109/CVPR.2014.223) <!-- 14 -->
- [**使用通用多尺度卷积架构预测深度、表面法线与语义标签**（Predicting Depth, Surface Normals and Semantic Labels with a Common Multi-scale Convolutional Architecture） ![Paper][venue-iccv]](https://arxiv.org/abs/1411.4734) <!-- 11-14 -->
- [**使用多尺度深度网络从单张图像预测深度图**（Depth Map Prediction from a Single Image using a Multi-Scale Deep Network） ![Paper][venue-neurips]](https://arxiv.org/abs/1406.2283) <!-- 06-14 -->
- [**DeepPose：基于深度神经网络的人体姿态估计**（DeepPose: Human Pose Estimation via Deep Neural Networks） ![Paper][venue-cvpr]](https://arxiv.org/abs/1312.4659) <!-- 12-13 -->
- [**基于尺度不变关键点的高辨识度图像特征**（Distinctive Image Features from Scale-Invariant Keypoints） ![Paper][venue-ijcv]](https://doi.org/10.1023/B:VISI.0000029664.99615.94) <!-- 04 -->
- [**基于形变理论的高精度光流估计**（High Accuracy Optical Flow Estimation Based on a Theory for Warping） ![Paper][venue-eccv]](https://doi.org/10.1007/978-3-540-24673-2_3) <!-- 04 -->
- [**应用于文档识别的基于梯度的学习**（Gradient-based learning applied to document recognition） ![Paper][venue-proc.-ieee]](https://doi.org/10.1109/5.726791) <!-- 98 -->
- [**一种角点与边缘联合检测器**（A Combined Corner and Edge Detector） ![Paper][venue-bmvc]](https://doi.org/10.5244/C.2.23) <!-- 88 -->
- [**一种边缘检测的计算方法**（A Computational Approach to Edge Detection） ![Paper][venue-tpami]](https://doi.org/10.1109/TPAMI.1986.4767851) <!-- 86 -->
- [**确定光流**（Determining Optical Flow） ![Paper][venue-aij]](https://doi.org/10.1016/0004-3702%2881%2990024-2) <!-- 81 -->
- [**从多幅图像确定表面朝向的测光方法**（Photometric Method For Determining Surface Orientation From Multiple Images） ![Paper][venue-optical-engineering]](https://doi.org/10.1117/12.7972479) <!-- 80 -->

<a name="sec-4-2"></a>

### 4.2. 3D

**2020 年以前**

- [**学习用于生成式形状建模的隐式场**（Learning Implicit Fields for Generative Shape Modeling） ![Paper][venue-cvpr]](https://arxiv.org/abs/1812.02822) [![Star](https://img.shields.io/github/stars/czq142857/implicit-decoder.svg?style=social&label=Star)](https://github.com/czq142857/implicit-decoder) <!-- 12-18 -->

<a name="sec-4-2-1"></a>

#### 4.2.1–4.2.4. RGB-D 图像、体素网格、点云与多边形网格

<p align="center">
  <img src="assets/figures/fig-4-2.jpg" width="82%" alt="图 4.2 — 3D 表征示例：RGB-D 图像、体素网格、点云、三角网格以及符号距离场（SDF）切片。">
</p>
<p align="center"><sub><b>图 4.2.</b> 3D 表征示例：RGB-D 图像、体素网格、点云、三角网格以及符号距离场（SDF）切片。</sub></p>

**2025**

- [**迈向融合类人先验并感知可供性的机器人灵巧抓取**（Towards Affordance-Aware Robotic Dexterous Grasping with Human-like Priors） ![Paper][venue-aaai]](https://arxiv.org/abs/2508.08896) <!-- 08-25 -->

**2020 年以前**

- [**DADA：语义分割中的深度感知域适应**（DADA: Depth-Aware Domain Adaptation in Semantic Segmentation） ![Paper][venue-iccv]](https://arxiv.org/abs/1904.01886) [![Star](https://img.shields.io/github/stars/valeoai/DADA.svg?style=social&label=Star)](https://github.com/valeoai/DADA) <!-- 04-19 -->
- [**LiDAR 系统架构与电路**（Lidar System Architectures and Circuits） ![Paper][venue-ieee-commun-mag]](https://doi.org/10.1109/MCOM.2017.1700030) <!-- 17 -->
- [**PointNet++：度量空间中点集上的深度层级特征学习**（PointNet++: Deep Hierarchical Feature Learning on Point Sets in a Metric Space） ![Paper][venue-neurips]](https://proceedings.neurips.cc/paper/2017/hash/d8bf84be3800d12f74d8b05e9b89836f-Abstract.html) [![Star](https://img.shields.io/github/stars/charlesq34/pointnet2.svg?style=social&label=Star)](https://github.com/charlesq34/pointnet2) <!-- 17 -->
- [**3D U-Net：从稀疏标注中学习密集体素分割**（3D U-Net: Learning Dense Volumetric Segmentation from Sparse Annotation） ![Paper][venue-miccai]](https://arxiv.org/abs/1606.06650) <!-- 06-16 -->
- [**R-FCN：基于区域的全卷积网络目标检测**（R-FCN: Object Detection via Region-based Fully Convolutional Networks） ![Paper][venue-neurips]](https://arxiv.org/abs/1605.06409) [![Star](https://img.shields.io/github/stars/daijifeng001/R-FCN.svg?style=social&label=Star)](https://github.com/daijifeng001/R-FCN) <!-- 05-16 -->
- [**利用深度信息的室内语义分割**（Indoor Semantic Segmentation using depth information） ![Paper][venue-arxiv]](https://arxiv.org/abs/1301.3572) <!-- 01-13 -->
- [**机器人对新物体的抓取**（Robotic Grasping of Novel Objects） ![Paper][venue-neurips]](https://proceedings.neurips.cc/paper/2006/hash/22722a343513ed45f14905eb07621686-Abstract.html) <!-- 06 -->

<a name="sec-4-2-5"></a>

#### 4.2.5–4.2.8. 隐式表征、神经辐射场、3D 高斯溅射与混合方法

<p align="center">
  <img src="assets/figures/fig-4-3.jpg" width="82%" alt="图 4.3 — 神经与混合 3D 表征：（a）NeRF、（b）3DGS 与（c）混合方法（DMTet 与 Tri-plane）。">
</p>
<p align="center"><sub><b>图 4.3.</b> 神经与混合 3D 表征：（a）NeRF、（b）3DGS 与（c）混合方法（DMTet 与 Tri-plane）。</sub></p>

**2023**

- [**Scaffold-GS：用于视角自适应渲染的结构化 3D 高斯**（Scaffold-GS: Structured 3D Gaussians for View-Adaptive Rendering） ![Paper][venue-cvpr]](https://arxiv.org/abs/2312.00109) [![Star](https://img.shields.io/github/stars/city-super/Scaffold-GS.svg?style=social&label=Star)](https://github.com/city-super/Scaffold-GS) <!-- 11-23 -->
- [**用于实时辐射场渲染的 3D 高斯溅射**（3D Gaussian Splatting for Real-Time Radiance Field Rendering） ![Paper][venue-tog]](https://arxiv.org/abs/2308.04079) [![Star](https://img.shields.io/github/stars/graphdeco-inria/gaussian-splatting.svg?style=social&label=Star)](https://github.com/graphdeco-inria/gaussian-splatting) <!-- 08-23 -->
- [**Zip-NeRF：抗混叠的基于网格的神经辐射场**（Zip-NeRF: Anti-Aliased Grid-Based Neural Radiance Fields） ![Paper][venue-iccv]](https://arxiv.org/abs/2304.06706) [![Star](https://img.shields.io/github/stars/jonbarron/camp_zipnerf.svg?style=social&label=Star)](https://github.com/jonbarron/camp_zipnerf) <!-- 04-23 -->

**2022**

- [**可微有符号距离函数渲染**（Differentiable signed distance function rendering） ![Paper][venue-tog]](https://doi.org/10.1145/3528223.3530139) <!-- 22 -->
- [**MultiNeRF：Mip-NeRF 360、Ref-NeRF 与 RawNeRF 的代码发布**（MultiNeRF: A Code Release for Mip-NeRF 360, Ref-NeRF, and RawNeRF） ![Paper][venue-paper]](https://github.com/google-research/multinerf) <!-- 22 -->
- [**PointNeXt：以改进的训练与扩展策略重新审视 PointNet++**（PointNeXt: Revisiting PointNet++ with Improved Training and Scaling Strategies） ![Paper][venue-neurips]](https://arxiv.org/abs/2206.04670) [![Star](https://img.shields.io/github/stars/guochengqian/PointNeXt.svg?style=social&label=Star)](https://github.com/guochengqian/PointNeXt) <!-- 06-22 -->
- [**基于多分辨率哈希编码的即时神经图形基元**（Instant neural graphics primitives with a multiresolution hash encoding） ![Paper][venue-tog]](https://arxiv.org/abs/2201.05989) [![Star](https://img.shields.io/github/stars/NVlabs/instant-ngp.svg?style=social&label=Star)](https://github.com/NVlabs/instant-ngp) <!-- 01-22 -->

**2021**

- [**Point Transformer** ![Paper][venue-iccv]](https://doi.org/10.1109/iccv48922.2021.01595) <!-- 21 -->
- [**高效的几何感知 3D 生成对抗网络**（Efficient Geometry-aware 3D Generative Adversarial Networks） ![Paper][venue-cvpr]](https://arxiv.org/abs/2112.07945) [![Star](https://img.shields.io/github/stars/NVlabs/eg3d.svg?style=social&label=Star)](https://github.com/NVlabs/eg3d) <!-- 12-21 -->
- [**Deep Marching Tetrahedra：面向高分辨率 3D 形状合成的混合表征**（Deep Marching Tetrahedra: a Hybrid Representation for High-Resolution 3D Shape Synthesis） ![Paper][venue-neurips]](https://arxiv.org/abs/2111.04276) <!-- 11-21 -->
- [**Mip-NeRF：用于抗锯齿神经辐射场的多尺度表征**（Mip-NeRF: A Multiscale Representation for Anti-Aliasing Neural Radiance Fields） ![Paper][venue-iccv]](https://arxiv.org/abs/2103.13415) [![Star](https://img.shields.io/github/stars/google/mipnerf.svg?style=social&label=Star)](https://github.com/google/mipnerf) <!-- 03-21 -->

**2020**

- [**NeRF：将场景表示为用于视角合成的神经辐射场**（NeRF: representing scenes as neural radiance fields for view synthesis） ![Paper][venue-cacm]](https://arxiv.org/abs/2003.08934) [![Star](https://img.shields.io/github/stars/bmild/nerf.svg?style=social&label=Star)](https://github.com/bmild/nerf) <!-- 03-20 -->

**2020 年以前**

- [**Soft Rasterizer：用于基于图像的 3D 推理的可微渲染器**（Soft Rasterizer: A Differentiable Renderer for Image-Based 3D Reasoning） ![Paper][venue-iccv]](https://arxiv.org/abs/1904.01786) [![Star](https://img.shields.io/github/stars/ShichenLiu/SoftRas.svg?style=social&label=Star)](https://github.com/ShichenLiu/SoftRas) <!-- 04-19 -->
- [**DeepSDF：学习用于形状表征的连续有符号距离函数**（DeepSDF: Learning Continuous Signed Distance Functions for Shape Representation） ![Paper][venue-cvpr]](https://arxiv.org/abs/1901.05103) <!-- 01-19 -->
- [**Occupancy Networks：在函数空间中学习 3D 重建**（Occupancy Networks: Learning 3D Reconstruction in Function Space） ![Paper][venue-cvpr]](https://arxiv.org/abs/1812.03828) [![Star](https://img.shields.io/github/stars/autonomousvision/occupancy_networks.svg?style=social&label=Star)](https://github.com/autonomousvision/occupancy_networks) <!-- 12-18 -->
- [**MeshCNN：以边为核心的网络**（MeshCNN: a network with an edge） ![Paper][venue-tog]](https://arxiv.org/abs/1809.05910) [![Star](https://img.shields.io/github/stars/ranahanocka/MeshCNN.svg?style=social&label=Star)](https://github.com/ranahanocka/MeshCNN) <!-- 09-18 -->
- [**AtlasNet：用纸浆塑形法学习生成 3D 曲面**（AtlasNet: A Papier-Mâché Approach to Learning 3D Surface Generation） ![Paper][venue-cvpr]](https://arxiv.org/abs/1802.05384) [![Star](https://img.shields.io/github/stars/ThibaultGROUEIX/AtlasNet.svg?style=social&label=Star)](https://github.com/ThibaultGROUEIX/AtlasNet) <!-- 02-18 -->
- [**Octree Generating Networks：面向高分辨率 3D 输出的高效卷积架构**（Octree Generating Networks: Efficient Convolutional Architectures for High-resolution 3D Outputs） ![Paper][venue-iccv]](https://arxiv.org/abs/1703.09438) [![Star](https://img.shields.io/github/stars/lmb-freiburg/ogn.svg?style=social&label=Star)](https://github.com/lmb-freiburg/ogn) <!-- 03-17 -->
- [**SemanticFusion：基于卷积神经网络的稠密 3D 语义建图**（SemanticFusion: Dense 3D semantic mapping with convolutional neural networks） ![Paper][venue-icra]](https://arxiv.org/abs/1609.05130) <!-- 09-16 -->
- [**VoxNet：用于实时目标识别的 3D 卷积神经网络**（VoxNet: A 3D Convolutional Neural Network for real-time object recognition） ![Paper][venue-iros]](https://doi.org/10.1109/IROS.2015.7353481) <!-- 15 -->
- [**Marching Cubes：一种高分辨率 3D 表面构建算法**（Marching cubes: a high resolution 3D surface construction algorithm） ![Paper][venue-paper]](https://doi.org/10.1145/280811.281026) <!-- 98 -->

<a name="sec-4-3"></a>

### 4.3. 4D

<p align="center">
  <img src="assets/figures/fig-4-4.jpg" width="82%" alt="图 4.4 — 五种 4D 表征，每一种都是随时间演化的 3D 基元：（a）RGBD 视频、（b）4D 点云、（c）可变形网格、（d）动态 NeRF 与（e）可变形 3DGS。">
</p>
<p align="center"><sub><b>图 4.4.</b> 五种 4D 表征，每一种都是随时间演化的 3D 基元：（a）RGBD 视频、（b）4D 点云、（c）可变形网格、（d）动态 NeRF 与（e）可变形 3DGS。</sub></p>

**2025**

- [**面向高保真视频到 4D 合成的高斯变化场扩散**（Gaussian Variation Field Diffusion for High-Fidelity Video-to-4D Synthesis） ![Paper][venue-iccv]](https://arxiv.org/abs/2507.23785) <!-- 07-25 -->
- [**Video Depth Anything：面向超长视频的一致深度估计**（Video Depth Anything: Consistent Depth Estimation for Super-Long Videos） ![Paper][venue-cvpr]](https://arxiv.org/abs/2501.12375) [![Star](https://img.shields.io/github/stars/DepthAnything/Video-Depth-Anything.svg?style=social&label=Star)](https://github.com/DepthAnything/Video-Depth-Anything) <!-- 01-25 -->

**2024**

- [**MegaSaM：从随意拍摄的动态视频中实现准确、快速且鲁棒的结构与运动恢复**（MegaSaM: Accurate, Fast and Robust Structure and Motion from Casual Dynamic Videos） ![Paper][venue-cvpr]](https://arxiv.org/abs/2412.04463) [![Star](https://img.shields.io/github/stars/mega-sam/mega-sam.svg?style=social&label=Star)](https://github.com/mega-sam/mega-sam) <!-- 12-24 -->
- [**DepthCrafter：为开放世界视频生成一致的长深度序列**（DepthCrafter: Generating Consistent Long Depth Sequences for Open-world Videos） ![Paper][venue-cvpr]](https://arxiv.org/abs/2409.02095) [![Star](https://img.shields.io/github/stars/Tencent/DepthCrafter.svg?style=social&label=Star)](https://github.com/Tencent/DepthCrafter) <!-- 09-24 -->
- [**Motion2VecSets：用于非刚性形状重建与跟踪的 4D 隐向量集扩散**（Motion2VecSets: 4D Latent Vector Set Diffusion for Non-Rigid Shape Reconstruction and Tracking） ![Paper][venue-cvpr]](https://arxiv.org/abs/2401.06614) <!-- 01-24 -->

**2023**

- [**神经视频深度稳定器**（Neural Video Depth Stabilizer） ![Paper][venue-iccv]](https://openaccess.thecvf.com/content/ICCV2023/html/Wang_Neural_Video_Depth_Stabilizer_ICCV_2023_paper.html) [![Star](https://img.shields.io/github/stars/RaymondWang987/NVDS.svg?style=social&label=Star)](https://github.com/RaymondWang987/NVDS) <!-- 23 -->

**2021**

- [**从动态单目视频进行动态视角合成**（Dynamic View Synthesis from Dynamic Monocular Video） ![Paper][venue-iccv]](https://arxiv.org/abs/2105.06468) <!-- 05-21 -->

**2020 年以前**

- [**泊松表面重建**（Poisson surface reconstruction） ![Paper][venue-sgp]](https://doi.org/10.2312/SGP/SGP06/061-070) <!-- 06 -->

<a name="sec-4-4"></a>

### 4.4. 语言

<p align="center">
  <img src="assets/figures/fig-4-5.jpg" width="82%" alt="图 4.5 — 纯语言表征中隐含的空间信息。">
</p>
<p align="center"><sub><b>图 4.5.</b> 纯语言表征中隐含的空间信息。</sub></p>

**2022**

- [**将语言模型映射到与感知经验相联系的概念空间**（Mapping language models to grounded conceptual spaces） ![Paper][venue-iclr]](https://iclr.cc/virtual/2022/poster/5992) <!-- 22 -->
- [**探针分类器：前景、不足与进展**（Probing Classifiers: Promises, Shortcomings, and Advances） ![Paper][venue-cl]](https://doi.org/10.1162/coli_a_00422) <!-- 22 -->
- [**涌现的世界表征：探索在合成任务上训练的序列模型**（Emergent World Representations: Exploring a Sequence Model Trained on a Synthetic Task） ![Paper][venue-iclr]](https://arxiv.org/abs/2210.13382) [![Star](https://img.shields.io/github/stars/likenneth/othello_world.svg?style=social&label=Star)](https://github.com/likenneth/othello_world) <!-- 10-22 -->
- [**超越模仿游戏：量化与外推语言模型的能力**（Beyond the Imitation Game: Quantifying and extrapolating the capabilities of language models） ![Paper][venue-tmlr]](https://arxiv.org/abs/2206.04615) [![Star](https://img.shields.io/github/stars/google/BIG-bench.svg?style=social&label=Star)](https://github.com/google/BIG-bench) <!-- 06-22 -->

**2021**

- [**AlphaZero 如何习得国际象棋知识**（Acquisition of Chess Knowledge in AlphaZero） ![Paper][venue-arxiv]](https://arxiv.org/abs/2111.09259) <!-- 11-21 -->
- [**语言模型能否在缺乏感知关联的情况下编码知觉结构？以颜色为例**（Can Language Models Encode Perceptual Structure Without Grounding? A Case Study in Color） ![Paper][venue-conll]](https://arxiv.org/abs/2109.06129) <!-- 09-21 -->
- [**神经语言模型中意义的隐式表征**（Implicit Representations of Meaning in Neural Language Models） ![Paper][venue-acl]](https://arxiv.org/abs/2106.00737) [![Star](https://img.shields.io/github/stars/belindal/state-probes.svg?style=social&label=Star)](https://github.com/belindal/state-probes) <!-- 06-21 -->
- [**国际象棋作为语言模型状态跟踪的测试平台**（Chess as a Testbed for Language Model State Tracking） ![Paper][venue-aaai]](https://arxiv.org/abs/2102.13249) [![Star](https://img.shields.io/github/stars/shtoshni/learning-chess-blindfolded.svg?style=social&label=Star)](https://github.com/shtoshni/learning-chess-blindfolded) <!-- 02-21 -->

**2020 年以前**

- [**在词表征中寻找句法结构的结构探针**（A Structural Probe for Finding Syntax in Word Representations） ![Paper][venue-naacl]](https://aclanthology.org/N19-1419/) [![Star](https://img.shields.io/github/stars/john-hewitt/structural-probes.svg?style=social&label=Star)](https://github.com/john-hewitt/structural-probes) <!-- 19 -->
- [**语言模型是无监督多任务学习器**（Language Models are Unsupervised Multitask Learners） ![Paper][venue-paper]](https://cdn.openai.com/better-language-models/language_models_are_unsupervised_multitask_learners.pdf) <!-- 19 -->
- [**用统一的文本到文本 Transformer 探索迁移学习的极限**（Exploring the Limits of Transfer Learning with a Unified Text-to-Text Transformer） ![Paper][venue-jmlr]](https://arxiv.org/abs/1910.10683) <!-- 10-19 -->
- [**RoBERTa：一种稳健优化的 BERT 预训练方法**（RoBERTa: A Robustly Optimized BERT Pretraining Approach） ![Paper][venue-arxiv]](https://arxiv.org/abs/1907.11692) [![Star](https://img.shields.io/github/stars/facebookresearch/fairseq.svg?style=social&label=Star)](https://github.com/facebookresearch/fairseq) <!-- 07-19 -->
- [**XLNet：用于语言理解的广义自回归预训练**（XLNet: Generalized Autoregressive Pretraining for Language Understanding） ![Paper][venue-neurips]](https://arxiv.org/abs/1906.08237) [![Star](https://img.shields.io/github/stars/zihangdai/xlnet.svg?style=social&label=Star)](https://github.com/zihangdai/xlnet) <!-- 06-19 -->
- [**BERT 重新发现经典 NLP 流水线**（BERT Rediscovers the Classical NLP Pipeline） ![Paper][venue-acl]](https://arxiv.org/abs/1905.05950) <!-- 05-19 -->
- [**一种通过自我对弈掌握国际象棋、将棋和围棋的通用强化学习算法**（A general reinforcement learning algorithm that masters chess, shogi, and Go through self-play） ![Paper][venue-science]](https://doi.org/10.1126/science.aar6404) <!-- 18 -->
- [**使用线性分类器探针理解中间层**（Understanding intermediate layers using linear classifier probes） ![Paper][venue-iclr]](https://arxiv.org/abs/1610.01644) <!-- 10-16 -->

<a name="sec-4-5"></a>

### 4.5. 音频

<p align="center">
  <img src="assets/figures/fig-4-6.jpg" width="82%" alt="图 4.6 — 三类声学空间线索：双耳线索（ITD、ILD）、单耳频谱线索（躯干、头部和耳廓对不同方向的声音产生不同的滤波作用，可用 HRTF 概括）以及环境混响（房间脉冲响应）。">
</p>
<p align="center"><sub><b>图 4.6.</b> 三类声学空间线索：双耳线索（ITD、ILD）、单耳频谱线索（躯干、头部和耳廓对不同方向的声音产生不同的滤波作用，可用 HRTF 概括）以及环境混响（房间脉冲响应）。</sub></p>

**2025**

- [**OWL：面向音频大语言模型的几何感知空间推理**（OWL : Geometry-Aware Spatial Reasoning for Audio Large Language Models） ![Paper][venue-iclr]](https://arxiv.org/abs/2509.26140) <!-- 09-25 -->
- [**GRAM：面向真实世界应用的空间通用音频表征模型**（GRAM: Spatial general-purpose audio representation models for real-world applications） ![Paper][venue-arxiv]](https://arxiv.org/abs/2506.00934) <!-- 06-25 -->

**2024**

- [**BAT：利用大语言模型学习空间声音推理**（BAT: Learning to Reason about Spatial Sounds with Large Language Models） ![Paper][venue-icml]](https://arxiv.org/abs/2402.01591) <!-- 02-24 -->

**2022**

- [**SoundSpaces 2.0：面向视觉-声学学习的仿真平台**（SoundSpaces 2.0: A Simulation Platform for Visual-Acoustic Learning） ![Paper][venue-neurips]](https://arxiv.org/abs/2206.08312) [![Star](https://img.shields.io/github/stars/facebookresearch/sound-spaces.svg?style=social&label=Star)](https://github.com/facebookresearch/sound-spaces) <!-- 06-22 -->

**2020**

- [**从音视频空间对齐中学习表征**（Learning Representations from Audio-Visual Spatial Alignment） ![Paper][venue-neurips]](https://arxiv.org/abs/2011.01819) <!-- 11-20 -->
- [**从视频中自监督学习音视频对象**（Self-supervised Learning of Audio-Visual Objects from Video） ![Paper][venue-eccv]](https://arxiv.org/abs/2008.04237) <!-- 08-20 -->

**2020 年以前**

- [**Ambisonics：面向录音、录音棚制作、扩声与虚拟现实的实用 3D 音频理论**（Ambisonics: A Practical 3D Audio Theory for Recording, Studio Production, Sound Reinforcement, and Virtual Reality） ![Paper][venue-book]](https://doi.org/10.1007/978-3-030-17207-7) <!-- 19 -->
- [**房间声学**（Room Acoustics） ![Paper][venue-book]](https://doi.org/10.1201/9781315372150) <!-- 16 -->
- [**听者对侧向角线索的加权：重访声音定位的双工理论**（Listener weighting of cues for lateral angle: The duplex theory of sound localization revisited） ![Paper][venue-paper]](https://doi.org/10.1121/1.1471898) <!-- 02 -->
- [**空间听觉：人类声音定位的心理物理学**（Spatial Hearing: The Psychophysics of Human Sound Localization） ![Paper][venue-book]](https://doi.org/10.7551/mitpress/6391.001.0001) <!-- 96 -->
- [**自由场聆听的耳机模拟 I：刺激合成**（Headphone simulation of free-field listening. I: Stimulus synthesis） ![Paper][venue-paper]](https://doi.org/10.1121/1.397557) <!-- 89 -->

<a name="sec-4-6"></a>

### 4.6. 特定领域的表征

**2020 年以前**

- [**3D 场景图：统一表示语义、3D 空间与相机的结构**（3D Scene Graph: A Structure for Unified Semantics, 3D Space, and Camera） ![Paper][venue-iccv]](https://arxiv.org/abs/1910.02527) [![Star](https://img.shields.io/github/stars/StanfordVL/3DSceneGraph.svg?style=social&label=Star)](https://github.com/StanfordVL/3DSceneGraph) <!-- 10-19 -->
- [**6-DOF GraspNet：面向物体操作的变分抓取生成**（6-DOF GraspNet: Variational Grasp Generation for Object Manipulation） ![Paper][venue-iccv]](https://arxiv.org/abs/1905.10520) [![Star](https://img.shields.io/github/stars/NVlabs/6dof-graspnet.svg?style=social&label=Star)](https://github.com/NVlabs/6dof-graspnet) <!-- 05-19 -->
- [**Habitat：面向具身智能研究的平台**（Habitat: A Platform for Embodied AI Research） ![Paper][venue-iccv]](https://arxiv.org/abs/1904.01201) [![Star](https://img.shields.io/github/stars/facebookresearch/habitat-sim.svg?style=social&label=Star)](https://github.com/facebookresearch/habitat-sim) <!-- 04-19 -->
- [**Dense Object Nets：为机器人操作学习稠密视觉物体描述符**（Dense Object Nets: Learning Dense Visual Object Descriptors By and For Robotic Manipulation） ![Paper][venue-corl]](https://arxiv.org/abs/1806.08756) [![Star](https://img.shields.io/github/stars/RobotLocomotion/pytorch-dense-correspondence.svg?style=social&label=Star)](https://github.com/RobotLocomotion/pytorch-dense-correspondence) <!-- 06-18 -->
- [**BundleFusion：利用即时表面重积分的实时全局一致 3D 重建**（BundleFusion: Real-Time Globally Consistent 3D Reconstruction Using On-the-Fly Surface Reintegration） ![Paper][venue-tog]](https://arxiv.org/abs/1604.01093) <!-- 04-16 -->
- [**SMPL：蒙皮多人线性模型**（SMPL: A Skinned Multi-Person Linear Model） ![Paper][venue-tog]](https://doi.org/10.1145/2816795.2818013) <!-- 15 -->
- [**U-Net：面向生物医学图像分割的卷积网络**（U-Net: Convolutional Networks for Biomedical Image Segmentation） ![Paper][venue-miccai]](https://arxiv.org/abs/1505.04597) <!-- 05-15 -->
- [**OctoMap：基于八叉树的高效概率 3D 建图框架**（OctoMap: an efficient probabilistic 3D mapping framework based on octrees） ![Paper][venue-autonomous-robots]](https://doi.org/10.1007/s10514-012-9321-0) <!-- 13 -->
- [**KinectFusion：实时稠密表面建图与跟踪**（KinectFusion: Real-time dense surface mapping and tracking） ![Paper][venue-ismar]](https://doi.org/10.1109/ISMAR.2011.6092378) <!-- 11 -->
- [**从距离图像构建复杂模型的体积方法**（A Volumetric Method for Building Complex Models from Range Images） ![Paper][venue-siggraph]](https://doi.org/10.1145/237170.237269) <!-- 96 -->
- [**基于广角声呐的高分辨率地图**（High resolution maps from wide angle sonar） ![Paper][venue-icra]](https://doi.org/10.1109/ROBOT.1985.1087316) <!-- 85 -->

<a name="sec-5"></a>

## 5. 跨模态空间表征

[阅读第 5 章](https://spatial-agi.github.io/read/chapter-5/) · [本章参考文献](bib/chapters/05.zh-CN.md) · [本章英文清单](README.md#sec-5)

<a name="sec-5-1"></a>

### 5.1. 概述

**2023**

- [**量化与建模多模态交互：信息分解框架**（Quantifying & Modeling Multimodal Interactions: An Information Decomposition Framework） ![Paper][venue-neurips]](https://doi.org/10.52202/075280-1192) [![Star](https://img.shields.io/github/stars/pliang279/PID.svg?style=social&label=Star)](https://github.com/pliang279/PID) <!-- 23 -->

**2022**

- [**多模态机器学习基础与趋势：原理、挑战与开放问题**（Foundations and Trends in Multimodal Machine Learning: Principles, Challenges, and Open Questions） ![Paper][venue-paper]](https://arxiv.org/abs/2209.03430) <!-- 09-22 -->

**2021**

- [**MultiBench：多模态表征学习的多尺度基准**（MultiBench: Multiscale Benchmarks for Multimodal Representation Learning） ![Paper][venue-neurips]](https://arxiv.org/abs/2107.07502) [![Star](https://img.shields.io/github/stars/pliang279/MultiBench.svg?style=social&label=Star)](https://github.com/pliang279/MultiBench) <!-- 07-21 -->

**2020 年以前**

- [**多模态机器学习：综述与分类体系**（Multimodal Machine Learning: A Survey and Taxonomy） ![Paper][venue-tpami]](https://arxiv.org/abs/1705.09406) <!-- 05-17 -->

<a name="sec-5-2"></a>

### 5.2. 2D-文本

**2022**

- [**图像即外语：面向视觉与视觉-语言任务的 BEIT 预训练**（Image as a Foreign Language: BEIT Pretraining for Vision and Vision-Language Tasks） ![Paper][venue-cvpr]](https://arxiv.org/abs/2208.10442) [![Star](https://img.shields.io/github/stars/microsoft/unilm.svg?style=social&label=Star)](https://github.com/microsoft/unilm/tree/master/beit3) <!-- 08-22 -->
- [**CoCa：对比式图像描述生成器是图文基础模型**（CoCa: Contrastive Captioners are Image-Text Foundation Models） ![Paper][venue-tmlr]](https://arxiv.org/abs/2205.01917) <!-- 05-22 -->
- [**GIT：面向视觉与语言的生成式图像到文本 Transformer**（GIT: A Generative Image-to-text Transformer for Vision and Language） ![Paper][venue-tmlr]](https://arxiv.org/abs/2205.14100) [![Star](https://img.shields.io/github/stars/microsoft/GenerativeImage2Text.svg?style=social&label=Star)](https://github.com/microsoft/GenerativeImage2Text) <!-- 05-22 -->
- [**GroupViT：语义分割从文本监督中涌现**（GroupViT: Semantic Segmentation Emerges from Text Supervision） ![Paper][venue-cvpr]](https://arxiv.org/abs/2202.11094) [![Star](https://img.shields.io/github/stars/NVlabs/GroupViT.svg?style=social&label=Star)](https://github.com/NVlabs/GroupViT) <!-- 02-22 -->
- [**BLIP：面向统一视觉-语言理解与生成的自举语言-图像预训练**（BLIP: Bootstrapping Language-Image Pre-training for Unified Vision-Language Understanding and Generation） ![Paper][venue-icml]](https://arxiv.org/abs/2201.12086) [![Star](https://img.shields.io/github/stars/salesforce/BLIP.svg?style=social&label=Star)](https://github.com/salesforce/BLIP) <!-- 01-22 -->

**2021**

- [**DenseCLIP：基于上下文感知提示的语言引导稠密预测**（DenseCLIP: Language-Guided Dense Prediction with Context-Aware Prompting） ![Paper][venue-cvpr]](https://arxiv.org/abs/2112.01518) [![Star](https://img.shields.io/github/stars/raoyongming/DenseCLIP.svg?style=social&label=Star)](https://github.com/raoyongming/DenseCLIP) <!-- 12-21 -->
- [**面向视觉定位的语言与图像预训练**（Grounded Language-Image Pre-training） ![Paper][venue-cvpr]](https://arxiv.org/abs/2112.03857) [![Star](https://img.shields.io/github/stars/microsoft/GLIP.svg?style=social&label=Star)](https://github.com/microsoft/GLIP) <!-- 12-21 -->
- [**RegionCLIP：基于区域的语言-图像预训练**（RegionCLIP: Region-based Language-Image Pretraining） ![Paper][venue-cvpr]](https://arxiv.org/abs/2112.09106) [![Star](https://img.shields.io/github/stars/microsoft/RegionCLIP.svg?style=social&label=Star)](https://github.com/microsoft/RegionCLIP) <!-- 12-21 -->
- [**FILIP：细粒度交互式语言-图像预训练**（FILIP: Fine-grained Interactive Language-Image Pre-Training） ![Paper][venue-iclr]](https://arxiv.org/abs/2111.07783) <!-- 11-21 -->
- [**LiT：通过冻结图像编码器并微调文本编码器实现零样本迁移**（LiT: Zero-Shot Transfer with Locked-image text Tuning） ![Paper][venue-cvpr]](https://arxiv.org/abs/2111.07991) [![Star](https://img.shields.io/github/stars/google-research/big_vision.svg?style=social&label=Star)](https://github.com/google-research/big_vision) <!-- 11-21 -->
- [**多粒度视觉语言预训练：将文本与视觉概念对齐**（Multi-Grained Vision Language Pre-Training: Aligning Texts with Visual Concepts） ![Paper][venue-icml]](https://arxiv.org/abs/2111.08276) [![Star](https://img.shields.io/github/stars/zengyan-97/X-VLM.svg?style=social&label=Star)](https://github.com/zengyan-97/X-VLM) <!-- 11-21 -->
- [**VLMo：基于模态专家混合的统一视觉-语言预训练**（VLMo: Unified Vision-Language Pre-Training with Mixture-of-Modality-Experts） ![Paper][venue-neurips]](https://arxiv.org/abs/2111.02358) [![Star](https://img.shields.io/github/stars/microsoft/unilm.svg?style=social&label=Star)](https://github.com/microsoft/unilm/tree/master/vlmo) <!-- 11-21 -->
- [**SimVLM：基于弱监督的简单视觉语言模型预训练**（SimVLM: Simple Visual Language Model Pretraining with Weak Supervision） ![Paper][venue-iclr]](https://arxiv.org/abs/2108.10904) <!-- 08-21 -->
- [**先对齐后融合：基于动量蒸馏的视觉与语言表征学习**（Align before Fuse: Vision and Language Representation Learning with Momentum Distillation） ![Paper][venue-neurips]](https://arxiv.org/abs/2107.07651) [![Star](https://img.shields.io/github/stars/salesforce/ALBEF.svg?style=social&label=Star)](https://github.com/salesforce/ALBEF) <!-- 07-21 -->
- [**利用带噪文本监督扩展视觉与视觉-语言表征学习**（Scaling Up Visual and Vision-Language Representation Learning With Noisy Text Supervision） ![Paper][venue-icml]](https://arxiv.org/abs/2102.05918) <!-- 02-21 -->
- [**从自然语言监督中学习可迁移视觉模型**（Learning Transferable Visual Models From Natural Language Supervision） ![Paper][venue-icml]](https://arxiv.org/abs/2103.00020) [![Star](https://img.shields.io/github/stars/OpenAI/CLIP.svg?style=social&label=Star)](https://github.com/OpenAI/CLIP) <!-- 02-21 -->

**2020**

- [**UNITER：通用图像-文本表征学习**（UNITER: UNiversal Image-TExt Representation Learning） ![Paper][venue-eccv]](https://doi.org/10.1007/978-3-030-58577-8_7) [![Star](https://img.shields.io/github/stars/ChenRocks/UNITER.svg?style=social&label=Star)](https://github.com/ChenRocks/UNITER) <!-- 20 -->
- [**Oscar：面向视觉-语言任务的对象-语义对齐预训练**（Oscar: Object-Semantics Aligned Pre-training for Vision-Language Tasks） ![Paper][venue-eccv]](https://arxiv.org/abs/2004.06165) [![Star](https://img.shields.io/github/stars/microsoft/Oscar.svg?style=social&label=Star)](https://github.com/microsoft/Oscar) <!-- 04-20 -->

**2020 年以前**

- [**LXMERT：从 Transformer 中学习跨模态编码器表征**（LXMERT: Learning Cross-Modality Encoder Representations from Transformers） ![Paper][venue-emnlp]](https://arxiv.org/abs/1908.07490) [![Star](https://img.shields.io/github/stars/airsplay/lxmert.svg?style=social&label=Star)](https://github.com/airsplay/lxmert) <!-- 08-19 -->
- [**ViLBERT：为视觉与语言任务预训练与具体任务无关的视觉语言表征**（ViLBERT: Pretraining Task-Agnostic Visiolinguistic Representations for Vision-and-Language Tasks） ![Paper][venue-neurips]](https://arxiv.org/abs/1908.02265) <!-- 08-19 -->

<a name="sec-5-3"></a>

### 5.3. 3D-文本

**2023**

- [**ULIP：学习语言、图像与点云的统一表征以用于 3D 理解**（ULIP: Learning a Unified Representation of Language, Images, and Point Clouds for 3D Understanding） ![Paper][venue-cvpr]](https://doi.org/10.1109/CVPR52729.2023.00120) [![Star](https://img.shields.io/github/stars/salesforce/ULIP.svg?style=social&label=Star)](https://github.com/salesforce/ULIP) <!-- 23 -->
- [**LangSplat：3D 语言高斯溅射**（LangSplat: 3D Language Gaussian Splatting） ![Paper][venue-cvpr]](https://arxiv.org/abs/2312.16084) [![Star](https://img.shields.io/github/stars/minghanqin/LangSplat.svg?style=social&label=Star)](https://github.com/minghanqin/LangSplat) <!-- 12-23 -->
- [**3D-VisTA：用于 3D 视觉与文本对齐的预训练 Transformer**（3D-VisTA: Pre-trained Transformer for 3D Vision and Text Alignment） ![Paper][venue-iccv]](https://arxiv.org/abs/2308.04352) <!-- 08-23 -->
- [**OpenShape：扩展 3D 形状表征以迈向开放世界理解**（OpenShape: Scaling Up 3D Shape Representation Towards Open-World Understanding） ![Paper][venue-neurips]](https://arxiv.org/abs/2305.10764) [![Star](https://img.shields.io/github/stars/Colin97/OpenShape_code.svg?style=social&label=Star)](https://github.com/Colin97/OpenShape_code) <!-- 05-23 -->
- [**NS3D：3D 物体与关系的神经符号定位**（NS3D: Neuro-Symbolic Grounding of 3D Objects and Relations） ![Paper][venue-cvpr]](https://arxiv.org/abs/2303.13483) <!-- 03-23 -->

**2022**

- [**CLIP-Fields：面向机器人记忆的弱监督语义场**（CLIP-Fields: Weakly Supervised Semantic Fields for Robotic Memory） ![Paper][venue-rss]](https://arxiv.org/abs/2210.05663) [![Star](https://img.shields.io/github/stars/clip-fields/clip-fields.github.io.svg?style=social&label=Star)](https://github.com/clip-fields/clip-fields.github.io) <!-- 10-22 -->
- [**CLIP2Point：通过图像-深度预训练将 CLIP 迁移至点云分类**（CLIP2Point: Transfer CLIP to Point Cloud Classification with Image-Depth Pre-Training） ![Paper][venue-iccv]](https://arxiv.org/abs/2210.01055) [![Star](https://img.shields.io/github/stars/tyhuang0428/CLIP2Point.svg?style=social&label=Star)](https://github.com/tyhuang0428/CLIP2Point) <!-- 10-22 -->

**2021**

- [**用于图像与点云中语言定位的自底向上和自顶向下检测 Transformer**（Bottom Up Top Down Detection Transformers for Language Grounding in Images and Point Clouds） ![Paper][venue-eccv]](https://arxiv.org/abs/2112.08879) [![Star](https://img.shields.io/github/stars/nickgkan/butd_detr.svg?style=social&label=Star)](https://github.com/nickgkan/butd_detr) <!-- 12-21 -->
- [**PointCLIP：借助 CLIP 理解点云**（PointCLIP: Point Cloud Understanding by CLIP） ![Paper][venue-cvpr]](https://arxiv.org/abs/2112.02413) [![Star](https://img.shields.io/github/stars/ZrrSkywalker/PointCLIP.svg?style=social&label=Star)](https://github.com/ZrrSkywalker/PointCLIP) <!-- 12-21 -->
- [**InstanceRefer：通过实例多级上下文指代实现点云视觉定位的协同整体理解**（InstanceRefer: Cooperative Holistic Understanding for Visual Grounding on Point Clouds through Instance Multi-level Contextual Referring） ![Paper][venue-iccv]](https://arxiv.org/abs/2103.01128) [![Star](https://img.shields.io/github/stars/CurryYuan/InstanceRefer.svg?style=social&label=Star)](https://github.com/CurryYuan/InstanceRefer) <!-- 03-21 -->

**2020 年以前**

- [**基于对比预测编码的表征学习**（Representation Learning with Contrastive Predictive Coding） ![Paper][venue-arxiv]](https://arxiv.org/abs/1807.03748) <!-- 07-18 -->

<a name="sec-5-4"></a>

### 5.4. 音频-文本

**2022**

- [**BEATs：基于声学分词器的音频预训练**（BEATs: Audio Pre-Training with Acoustic Tokenizers） ![Paper][venue-icml]](https://arxiv.org/abs/2212.09058) [![Star](https://img.shields.io/github/stars/microsoft/unilm.svg?style=social&label=Star)](https://github.com/microsoft/unilm/tree/master/beats) <!-- 12-22 -->
- [**具有特征融合与关键词到描述增强的大规模对比语言-音频预训练**（Large-Scale Contrastive Language-Audio Pretraining with Feature Fusion and Keyword-to-Caption Augmentation） ![Paper][venue-icassp]](https://arxiv.org/abs/2211.06687) [![Star](https://img.shields.io/github/stars/LAION-AI/CLAP.svg?style=social&label=Star)](https://github.com/LAION-AI/CLAP) <!-- 11-22 -->
- [**会聆听的掩码自编码器**（Masked Autoencoders that Listen） ![Paper][venue-neurips]](https://arxiv.org/abs/2207.06405) [![Star](https://img.shields.io/github/stars/facebookresearch/AudioMAE.svg?style=social&label=Star)](https://github.com/facebookresearch/AudioMAE) <!-- 07-22 -->
- [**CLAP：从自然语言监督中学习音频概念**（CLAP Learning Audio Concepts from Natural Language Supervision） ![Paper][venue-icassp]](https://arxiv.org/abs/2206.04769) <!-- 06-22 -->
- [**MAE-AST：掩码自编码音频频谱图 Transformer**（MAE-AST: Masked Autoencoding Audio Spectrogram Transformer） ![Paper][venue-interspeech]](https://arxiv.org/abs/2203.16691) [![Star](https://img.shields.io/github/stars/AlanBaade/MAE-AST-Public.svg?style=social&label=Star)](https://github.com/AlanBaade/MAE-AST-Public) <!-- 03-22 -->
- [**HTS-AT：用于声音分类与检测的层级 Token-语义音频 Transformer**（HTS-AT: A Hierarchical Token-Semantic Audio Transformer for Sound Classification and Detection） ![Paper][venue-icassp]](https://arxiv.org/abs/2202.00874) [![Star](https://img.shields.io/github/stars/RetroCirce/HTS-Audio-Transformer.svg?style=social&label=Star)](https://github.com/RetroCirce/HTS-Audio-Transformer) <!-- 02-22 -->

**2021**

- [**利用 Patchout 高效训练音频 Transformer**（Efficient Training of Audio Transformers with Patchout） ![Paper][venue-interspeech]](https://arxiv.org/abs/2110.05069) [![Star](https://img.shields.io/github/stars/kkoutini/PaSST.svg?style=social&label=Star)](https://github.com/kkoutini/PaSST) <!-- 10-21 -->
- [**SSAST：自监督音频频谱图 Transformer**（SSAST: Self-Supervised Audio Spectrogram Transformer） ![Paper][venue-aaai]](https://arxiv.org/abs/2110.09784) [![Star](https://img.shields.io/github/stars/YuanGongND/ssast.svg?style=social&label=Star)](https://github.com/YuanGongND/ssast) <!-- 10-21 -->
- [**Wav2CLIP：从 CLIP 学习鲁棒音频表征**（Wav2CLIP: Learning Robust Audio Representations from Clip） ![Paper][venue-icassp]](https://arxiv.org/abs/2110.11499) [![Star](https://img.shields.io/github/stars/descriptinc/lyrebird-wav2clip.svg?style=social&label=Star)](https://github.com/descriptinc/lyrebird-wav2clip) <!-- 10-21 -->
- [**AudioCLIP：将 CLIP 扩展至图像、文本与音频**（Audioclip: Extending Clip to Image, Text and Audio） ![Paper][venue-icassp]](https://arxiv.org/abs/2106.13043) [![Star](https://img.shields.io/github/stars/AndreyGuzhov/AudioCLIP.svg?style=social&label=Star)](https://github.com/AndreyGuzhov/AudioCLIP) <!-- 06-21 -->
- [**AST：音频频谱图 Transformer**（AST: Audio Spectrogram Transformer） ![Paper][venue-interspeech]](https://arxiv.org/abs/2104.01778) [![Star](https://img.shields.io/github/stars/YuanGongND/ast.svg?style=social&label=Star)](https://github.com/YuanGongND/ast) <!-- 04-21 -->

<a name="sec-5-5"></a>

### 5.5. 视觉-视觉

**2023**

- [**蒸馏特征场赋能少样本语言引导操作**（Distilled Feature Fields Enable Few-Shot Language-Guided Manipulation） ![Paper][venue-corl]](https://arxiv.org/abs/2308.07931) [![Star](https://img.shields.io/github/stars/f3rm/f3rm.svg?style=social&label=Star)](https://github.com/f3rm/f3rm) <!-- 07-23 -->
- [**ImageBind：一个绑定一切的嵌入空间**（ImageBind One Embedding Space to Bind Them All） ![Paper][venue-cvpr]](https://arxiv.org/abs/2305.05665) [![Star](https://img.shields.io/github/stars/facebookresearch/ImageBind.svg?style=social&label=Star)](https://github.com/facebookresearch/ImageBind) <!-- 05-23 -->
- [**FeatureNeRF：通过蒸馏基础模型学习可泛化 NeRF**（FeatureNeRF: Learning Generalizable NeRFs by Distilling Foundation Models） ![Paper][venue-iccv]](https://arxiv.org/abs/2303.12786) [![Star](https://img.shields.io/github/stars/jianglongye/featurenerf.svg?style=social&label=Star)](https://github.com/jianglongye/featurenerf) <!-- 03-23 -->

**2021**

- [**NeuralRecon：从单目视频进行实时连贯的 3D 重建**（NeuralRecon: Real-Time Coherent 3D Reconstruction From Monocular Video） ![Paper][venue-cvpr]](https://arxiv.org/abs/2104.00681) [![Star](https://img.shields.io/github/stars/zju3dv/NeuralRecon.svg?style=social&label=Star)](https://github.com/zju3dv/NeuralRecon) <!-- 04-21 -->

**2020 年以前**

- [**像素之声**（The Sound of Pixels） ![Paper][venue-eccv]](https://doi.org/10.1007/978-3-030-01246-5_35) [![Star](https://img.shields.io/github/stars/hangzhaomit/Sound-of-Pixels.svg?style=social&label=Star)](https://github.com/hangzhaomit/Sound-of-Pixels) <!-- 18 -->
- [**看、听与学**（Look, Listen and Learn） ![Paper][venue-iccv]](https://arxiv.org/abs/1705.08168) <!-- 05-17 -->
- [**ORB-SLAM2：面向单目、双目和 RGB-D 相机的开源 SLAM 系统**（ORB-SLAM2: An Open-Source SLAM System for Monocular, Stereo, and RGB-D Cameras） ![Paper][venue-t--ro]](https://arxiv.org/abs/1610.06475) <!-- 10-16 -->
- [**ElasticFusion：无需位姿图的稠密 SLAM**（ElasticFusion: Dense SLAM Without A Pose Graph） ![Paper][venue-rss]](https://doi.org/10.15607/RSS.2015.XI.001) <!-- 15 -->

---

<a name="sec-P3"></a>

# 🧠 第三部分 · 空间智能：从感知到生成

<p align="center">
  <img src="assets/part3.jpg" width="90%" alt="绕过障碍物移动杯子这一任务中的感知、推理与生成。">
</p>
<p align="center"><sub><b>图 III.</b> 绕过障碍物移动杯子这一任务中的感知、推理与生成。</sub></p>

<a name="sec-6"></a>

## 6. 空间感知

[阅读第 6 章](https://spatial-agi.github.io/read/chapter-6/) · [本章参考文献](bib/chapters/06.zh-CN.md) · [本章英文清单](README.md#sec-6)

<a name="sec-6-1"></a>

### 6.1. 空间实体识别

<a name="sec-6-1-1"></a>

#### 6.1.1. 目标检测

<p align="center">
  <img src="assets/figures/fig-6-1.jpg" width="72%" alt="图 6.1 — 2D 目标检测：上图将每个检测到的实例表示为由类别、边界框与置信度分数组成的元组 (cᵢ, bᵢ, sᵢ)，下图展示各类检测器的演进过程及每一类的代表性方法。">
</p>
<p align="center"><sub><b>图 6.1.</b> 2D 目标检测：上图将每个检测到的实例表示为由类别、边界框与置信度分数组成的元组 (<i>c</i><sub><i>i</i></sub>, <i>b</i><sub><i>i</i></sub>, <i>s</i><sub><i>i</i></sub>)，下图展示各类检测器的演进过程及每一类的代表性方法。</sub></p>

**2024**

- [**YOLOv10：实时端到端目标检测**（YOLOv10: Real-Time End-to-End Object Detection） ![Paper][venue-neurips]](https://arxiv.org/abs/2405.14458) [![Star](https://img.shields.io/github/stars/THU-MIG/yolov10.svg?style=social&label=Star)](https://github.com/THU-MIG/yolov10) <!-- 05-24 -->
- [**YOLO-World：实时开放词汇目标检测**（YOLO-World: Real-Time Open-Vocabulary Object Detection） ![Paper][venue-cvpr]](https://arxiv.org/abs/2401.17270) [![Star](https://img.shields.io/github/stars/AILab-CVC/YOLO-World.svg?style=social&label=Star)](https://github.com/AILab-CVC/YOLO-World) <!-- 01-24 -->

**2023**

- [**DETR 在实时目标检测中击败 YOLO**（DETRs Beat YOLOs on Real-time Object Detection） ![Paper][venue-cvpr]](https://arxiv.org/abs/2304.08069) [![Star](https://img.shields.io/github/stars/lyuwenyu/RT-DETR.svg?style=social&label=Star)](https://github.com/lyuwenyu/RT-DETR) <!-- 04-23 -->

**2022**

- [**Omni3D：面向真实场景 3D 目标检测的大规模基准与模型**（Omni3D: A Large Benchmark and Model for 3D Object Detection in the Wild） ![Paper][venue-cvpr]](https://arxiv.org/abs/2207.10660) [![Star](https://img.shields.io/github/stars/facebookresearch/omni3d.svg?style=social&label=Star)](https://github.com/facebookresearch/omni3d) <!-- 07-22 -->
- [**BEVFusion：基于统一鸟瞰图表示的多任务多传感器融合**（BEVFusion: Multi-Task Multi-Sensor Fusion with Unified Bird's-Eye View Representation） ![Paper][venue-icra]](https://arxiv.org/abs/2205.13542) [![Star](https://img.shields.io/github/stars/mit-han-lab/bevfusion.svg?style=social&label=Star)](https://github.com/mit-han-lab/bevfusion) <!-- 05-22 -->
- [**DINO：采用改进去噪锚框的端到端目标检测 DETR**（DINO: DETR with Improved DeNoising Anchor Boxes for End-to-End Object Detection） ![Paper][venue-iclr]](https://arxiv.org/abs/2203.03605) [![Star](https://img.shields.io/github/stars/IDEA-Research/DINO.svg?style=social&label=Star)](https://github.com/IDEA-Research/DINO) <!-- 03-22 -->
- [**面向自动驾驶的基于图像的 3D 目标检测：综述**（3D Object Detection from Images for Autonomous Driving: A Survey） ![Paper][venue-tpami]](https://arxiv.org/abs/2202.02980) [![Star](https://img.shields.io/github/stars/xinzhuma/3dodi-survey.svg?style=social&label=Star)](https://github.com/xinzhuma/3dodi-survey) <!-- 02-22 -->
- [**利用图像级监督检测两万个类别**（Detecting Twenty-Thousand Classes Using Image-Level Supervision） ![Paper][venue-eccv]](https://arxiv.org/abs/2201.02605) [![Star](https://img.shields.io/github/stars/facebookresearch/Detic.svg?style=social&label=Star)](https://github.com/facebookresearch/Detic) <!-- 01-22 -->

**2021**

- [**通过视觉与语言知识蒸馏实现开放词汇目标检测**（Open-vocabulary Object Detection via Vision and Language Knowledge Distillation） ![Paper][venue-iclr]](https://arxiv.org/abs/2104.13921) [![Star](https://img.shields.io/github/stars/tensorflow/tpu.svg?style=social&label=Star)](https://github.com/tensorflow/tpu/tree/master/models/official/detection/projects/vild) <!-- 04-21 -->

**2020**

- [**Sparse R-CNN：基于可学习候选框的端到端目标检测**（Sparse R-CNN: End-to-End Object Detection With Learnable Proposals） ![Paper][venue-cvpr]](https://arxiv.org/abs/2011.12450) [![Star](https://img.shields.io/github/stars/PeizeSun/SparseR-CNN.svg?style=social&label=Star)](https://github.com/PeizeSun/SparseR-CNN) <!-- 11-20 -->
- [**Deformable DETR：面向端到端目标检测的可变形 Transformer**（Deformable DETR: Deformable Transformers for End-to-End Object Detection） ![Paper][venue-iclr]](https://arxiv.org/abs/2010.04159) [![Star](https://img.shields.io/github/stars/fundamentalvision/Deformable-DETR.svg?style=social&label=Star)](https://github.com/fundamentalvision/Deformable-DETR) <!-- 10-20 -->
- [**Lift, Splat, Shoot：通过隐式反投影到 3D 来编码任意相机装置的图像**（Lift, Splat, Shoot: Encoding Images from Arbitrary Camera Rigs by Implicitly Unprojecting to 3D） ![Paper][venue-eccv]](https://arxiv.org/abs/2008.05711) [![Star](https://img.shields.io/github/stars/nv-tlabs/lift-splat-shoot.svg?style=social&label=Star)](https://github.com/nv-tlabs/lift-splat-shoot) <!-- 08-20 -->
- [**基于 Transformer 的端到端目标检测**（End-to-End Object Detection with Transformers） ![Paper][venue-eccv]](https://arxiv.org/abs/2005.12872) [![Star](https://img.shields.io/github/stars/facebookresearch/detr.svg?style=social&label=Star)](https://github.com/facebookresearch/detr) <!-- 05-20 -->

**2020 年以前**

- [**用于稠密目标检测的 Focal Loss**（Focal Loss for Dense Object Detection） ![Paper][venue-iccv]](https://arxiv.org/abs/1708.02002) [![Star](https://img.shields.io/github/stars/facebookresearch/Detectron.svg?style=social&label=Star)](https://github.com/facebookresearch/Detectron) <!-- 08-17 -->
- [**Faster R-CNN：利用区域候选网络迈向实时目标检测**（Faster R-CNN: Towards Real-Time Object Detection with Region Proposal Networks） ![Paper][venue-neurips]](https://arxiv.org/abs/1506.01497) [![Star](https://img.shields.io/github/stars/rbgirshick/py-faster-rcnn.svg?style=social&label=Star)](https://github.com/rbgirshick/py-faster-rcnn) <!-- 06-15 -->
- [**Fast R-CNN** ![Paper][venue-iccv]](https://arxiv.org/abs/1504.08083) [![Star](https://img.shields.io/github/stars/rbgirshick/fast-rcnn.svg?style=social&label=Star)](https://github.com/rbgirshick/fast-rcnn) <!-- 04-15 -->
- [**利用简单特征构成的提升式级联分类器实现快速目标检测**（Rapid object detection using a boosted cascade of simple features） ![Paper][venue-cvpr]](https://doi.org/10.1109/CVPR.2001.990517) <!-- 01 -->

<a name="sec-6-1-2"></a>

#### 6.1.2. 分割

<p align="center">
  <img src="assets/figures/fig-6-3.jpg" width="82%" alt="图 6.3 — 图像与视频分割方法的演进，从深度学习兴起之前的方法发展到基于基础模型的分割器和可提示分割器，图中列出了各阶段的代表性方法。">
</p>
<p align="center"><sub><b>图 6.3.</b> 图像与视频分割方法的演进，从深度学习兴起之前的方法发展到基于基础模型的分割器和可提示分割器，图中列出了各阶段的代表性方法。</sub></p>

**2024**

- [**OMG-Seg：一个模型足以应对所有分割任务吗？**（OMG-Seg: Is One Model Good Enough for all Segmentation?） ![Paper][venue-cvpr]](https://arxiv.org/abs/2401.10229) [![Star](https://img.shields.io/github/stars/lxtGH/OMG-Seg.svg?style=social&label=Star)](https://github.com/lxtGH/OMG-Seg) <!-- 01-24 -->

**2023**

- [**Mask3D：面向 3D 语义实例分割的掩码 Transformer**（Mask3D: Mask Transformer for 3D Semantic Instance Segmentation） ![Paper][venue-icra]](https://doi.org/10.1109/ICRA48891.2023.10160590) [![Star](https://img.shields.io/github/stars/JonasSchult/Mask3D.svg?style=social&label=Star)](https://github.com/JonasSchult/Mask3D) <!-- 23 -->
- [**Point Transformer V3：更简单、更快速、更强大**（Point Transformer V3: Simpler, Faster, Stronger） ![Paper][venue-cvpr]](https://arxiv.org/abs/2312.10035) [![Star](https://img.shields.io/github/stars/Pointcept/PointTransformerV3.svg?style=social&label=Star)](https://github.com/Pointcept/PointTransformerV3) <!-- 12-23 -->
- [**OpenMask3D：开放词汇 3D 实例分割**（OpenMask3D: Open-Vocabulary 3D Instance Segmentation） ![Paper][venue-neurips]](https://arxiv.org/abs/2306.13631) [![Star](https://img.shields.io/github/stars/OpenMask3D/openmask3d.svg?style=social&label=Star)](https://github.com/OpenMask3D/openmask3d) <!-- 06-23 -->

**2022**

- [**面向像素、图像和语言的通用解码**（Generalized Decoding for Pixel, Image, and Language） ![Paper][venue-cvpr]](https://arxiv.org/abs/2212.11270) [![Star](https://img.shields.io/github/stars/microsoft/X-Decoder.svg?style=social&label=Star)](https://github.com/microsoft/X-Decoder) <!-- 12-22 -->
- [**Video K-Net：简单、强大且统一的视频分割基线**（Video K-Net: A Simple, Strong, and Unified Baseline for Video Segmentation） ![Paper][venue-cvpr]](https://arxiv.org/abs/2204.04656) [![Star](https://img.shields.io/github/stars/lxtGH/Video-K-Net.svg?style=social&label=Star)](https://github.com/lxtGH/Video-K-Net) <!-- 04-22 -->

**2021**

- [**用于通用图像分割的掩码注意力掩码 Transformer**（Masked-attention Mask Transformer for Universal Image Segmentation） ![Paper][venue-cvpr]](https://arxiv.org/abs/2112.01527) [![Star](https://img.shields.io/github/stars/facebookresearch/Mask2Former.svg?style=social&label=Star)](https://github.com/facebookresearch/Mask2Former) <!-- 12-21 -->
- [**语义分割需要的不只是逐像素分类**（Per-Pixel Classification is Not All You Need for Semantic Segmentation） ![Paper][venue-neurips]](https://arxiv.org/abs/2107.06278) [![Star](https://img.shields.io/github/stars/facebookresearch/MaskFormer.svg?style=social&label=Star)](https://github.com/facebookresearch/MaskFormer) <!-- 07-21 -->
- [**K-Net：迈向统一图像分割**（K-Net: Towards Unified Image Segmentation） ![Paper][venue-neurips]](https://arxiv.org/abs/2106.14855) [![Star](https://img.shields.io/github/stars/ZwwWayne/K-Net.svg?style=social&label=Star)](https://github.com/ZwwWayne/K-Net) <!-- 06-21 -->
- [**实例即查询**（Instances as Queries） ![Paper][venue-iccv]](https://arxiv.org/abs/2105.01928) [![Star](https://img.shields.io/github/stars/hustvl/QueryInst.svg?style=social&label=Star)](https://github.com/hustvl/QueryInst) <!-- 05-21 -->
- [**SegFormer：简单高效的 Transformer 语义分割设计**（SegFormer: Simple and Efficient Design for Semantic Segmentation with Transformers） ![Paper][venue-neurips]](https://arxiv.org/abs/2105.15203) [![Star](https://img.shields.io/github/stars/NVlabs/SegFormer.svg?style=social&label=Star)](https://github.com/NVlabs/SegFormer) <!-- 05-21 -->

**2020**

- [**从序列到序列视角结合 Transformer 重新思考语义分割**（Rethinking Semantic Segmentation From a Sequence-to-Sequence Perspective With Transformers） ![Paper][venue-cvpr]](https://arxiv.org/abs/2012.15840) [![Star](https://img.shields.io/github/stars/LogosIntelligenceLab/SETR.svg?style=social&label=Star)](https://github.com/LogosIntelligenceLab/SETR) <!-- 12-20 -->
- [**利用稀疏点-体素卷积搜索高效 3D 架构**（Searching Efficient 3D Architectures with Sparse Point-Voxel Convolution） ![Paper][venue-eccv]](https://arxiv.org/abs/2007.16100) [![Star](https://img.shields.io/github/stars/mit-han-lab/spvnas.svg?style=social&label=Star)](https://github.com/mit-han-lab/spvnas) <!-- 07-20 -->

**2020 年以前**

- [**PointRend：将图像分割视为渲染**（PointRend: Image Segmentation As Rendering） ![Paper][venue-cvpr]](https://arxiv.org/abs/1912.08193) [![Star](https://img.shields.io/github/stars/facebookresearch/detectron2.svg?style=social&label=Star)](https://github.com/facebookresearch/detectron2/tree/main/projects/PointRend) <!-- 12-19 -->
- [**用于实例分割的混合任务级联**（Hybrid Task Cascade for Instance Segmentation） ![Paper][venue-cvpr]](https://arxiv.org/abs/1901.07518) [![Star](https://img.shields.io/github/stars/open-mmlab/mmdetection.svg?style=social&label=Star)](https://github.com/open-mmlab/mmdetection/tree/main/configs/htc) <!-- 01-19 -->
- [**用于语义图像分割的带空洞可分离卷积的编码器-解码器**（Encoder-Decoder with Atrous Separable Convolution for Semantic Image Segmentation） ![Paper][venue-eccv]](https://arxiv.org/abs/1802.02611) [![Star](https://img.shields.io/github/stars/tensorflow/models.svg?style=social&label=Star)](https://github.com/tensorflow/models/tree/master/research/deeplab) <!-- 02-18 -->
- [**Mask R-CNN** ![Paper][venue-iccv]](https://arxiv.org/abs/1703.06870) [![Star](https://img.shields.io/github/stars/facebookresearch/Detectron.svg?style=social&label=Star)](https://github.com/facebookresearch/Detectron) <!-- 03-17 -->
- [**金字塔场景解析网络**（Pyramid Scene Parsing Network） ![Paper][venue-cvpr]](https://arxiv.org/abs/1612.01105) [![Star](https://img.shields.io/github/stars/hszhao/PSPNet.svg?style=social&label=Star)](https://github.com/hszhao/PSPNet) <!-- 12-16 -->
- [**用于语义分割的全卷积网络**（Fully convolutional networks for semantic segmentation） ![Paper][venue-cvpr]](https://arxiv.org/abs/1411.4038) <!-- 11-14 -->
- [**Pascal 视觉目标类别（VOC）挑战赛**（The Pascal Visual Object Classes (VOC) Challenge） ![Paper][venue-ijcv]](https://doi.org/10.1007/s11263-009-0275-4) <!-- 10 -->

<a name="sec-6-1-3"></a>

#### 6.1.3. 关键点与地标检测

<p align="center">
  <img src="assets/figures/fig-6-4.jpg" width="72%" alt="图 6.4 — 关键点与地标检测：上图展示代表性的任务类别，下图主要以 2D 检测器为例，展示从手工设计的特征检测器到生成模型的方法演进过程，并列出各阶段的代表性方法。">
</p>
<p align="center"><sub><b>图 6.4.</b> 关键点与地标检测：上图展示代表性的任务类别，下图主要以 2D 检测器为例，展示从手工设计的特征检测器到生成模型的方法演进过程，并列出各阶段的代表性方法。</sub></p>

**2025**

- [**2D 动物骨架关键点检测：研究进展与未来趋势**（2D Animal Skeletons Keypoint Detection: Research Progress and Future Trends） ![Paper][venue-ieee-access]](https://doi.org/10.1109/ACCESS.2025.3585267) <!-- 25 -->

**2024**

- [**Sapiens：面向人体的视觉模型基础**（Sapiens: Foundation for Human Vision Models） ![Paper][venue-eccv]](https://arxiv.org/abs/2408.12569) <!-- 08-24 -->

**2023**

- [**MotionBERT：学习人体运动表征的统一视角**（MotionBERT: A Unified Perspective on Learning Human Motion Representations） ![Paper][venue-iccv]](https://doi.org/10.1109/ICCV51070.2023.01385) [![Star](https://img.shields.io/github/stars/Walter0807/MotionBERT.svg?style=social&label=Star)](https://github.com/Walter0807/MotionBERT) <!-- 23 -->
- [**RTMO：迈向高性能单阶段实时多人姿态估计**（RTMO: Towards High-Performance One-Stage Real-Time Multi-Person Pose Estimation） ![Paper][venue-cvpr]](https://arxiv.org/abs/2312.07526) [![Star](https://img.shields.io/github/stars/open-mmlab/mmpose.svg?style=social&label=Star)](https://github.com/open-mmlab/mmpose/tree/main/projects/rtmo) <!-- 12-23 -->
- [**RTMPose：基于 MMPose 的实时多人姿态估计**（RTMPose: Real-Time Multi-Person Pose Estimation based on MMPose） ![Paper][venue-arxiv]](https://arxiv.org/abs/2303.07399) [![Star](https://img.shields.io/github/stars/open-mmlab/mmpose.svg?style=social&label=Star)](https://github.com/open-mmlab/mmpose/tree/1.x/projects/rtmpose) <!-- 03-23 -->

**2022**

- [**DiffPose：迈向更可靠的 3D 姿态估计**（DiffPose: Toward More Reliable 3D Pose Estimation） ![Paper][venue-cvpr]](https://arxiv.org/abs/2211.16940) [![Star](https://img.shields.io/github/stars/GONGJIA0208/Diffpose.svg?style=social&label=Star)](https://github.com/GONGJIA0208/Diffpose) <!-- 11-22 -->
- [**ViTPose：用于人体姿态估计的简单 Vision Transformer 基线**（ViTPose: Simple Vision Transformer Baselines for Human Pose Estimation） ![Paper][venue-neurips]](https://arxiv.org/abs/2204.12484) [![Star](https://img.shields.io/github/stars/ViTAE-Transformer/ViTPose.svg?style=social&label=Star)](https://github.com/ViTAE-Transformer/ViTPose) <!-- 04-22 -->
- [**YOLO-Pose：利用目标关键点相似度损失增强 YOLO 的多人姿态估计**（YOLO-Pose: Enhancing YOLO for Multi Person Pose Estimation Using Object Keypoint Similarity Loss） ![Paper][venue-cvprw]](https://arxiv.org/abs/2204.06806) [![Star](https://img.shields.io/github/stars/TexasInstruments/edgeai-yolov5.svg?style=social&label=Star)](https://github.com/TexasInstruments/edgeai-yolov5) <!-- 04-22 -->

**2021**

- [**AP-10K：真实场景动物姿态估计基准**（AP-10K: A Benchmark for Animal Pose Estimation in the Wild） ![Paper][venue-neurips]](https://arxiv.org/abs/2108.12617) [![Star](https://img.shields.io/github/stars/AlexTheBad/AP-10K.svg?style=social&label=Star)](https://github.com/AlexTheBad/AP-10K) <!-- 08-21 -->
- [**LoFTR：基于 Transformer 的无检测器局部特征匹配**（LoFTR: Detector-Free Local Feature Matching With Transformers） ![Paper][venue-cvpr]](https://arxiv.org/abs/2104.00680) [![Star](https://img.shields.io/github/stars/zju3dv/LoFTR.svg?style=social&label=Star)](https://github.com/zju3dv/LoFTR) <!-- 04-21 -->

**2020**

- [**DISK：利用策略梯度学习局部特征**（DISK: Learning local features with policy gradient） ![Paper][venue-neurips]](https://arxiv.org/abs/2006.13566) [![Star](https://img.shields.io/github/stars/cvlab-epfl/disk.svg?style=social&label=Star)](https://github.com/cvlab-epfl/disk) <!-- 06-20 -->
- [**D3Feat：3D 局部特征稠密检测与描述的联合学习**（D3Feat: Joint Learning of Dense Detection and Description of 3D Local Features） ![Paper][venue-cvpr]](https://arxiv.org/abs/2003.03164) [![Star](https://img.shields.io/github/stars/XuyangBai/D3Feat.svg?style=social&label=Star)](https://github.com/XuyangBai/D3Feat) <!-- 03-20 -->
- [**KeypointNet：汇聚大量人工标注的大规模 3D 关键点数据集**（KeypointNet: A Large-Scale 3D Keypoint Dataset Aggregated From Numerous Human Annotations） ![Paper][venue-cvpr]](https://arxiv.org/abs/2002.12687) [![Star](https://img.shields.io/github/stars/qq456cvb/KeypointNet.svg?style=social&label=Star)](https://github.com/qq456cvb/KeypointNet) <!-- 02-20 -->
- [**RTM3D：面向自动驾驶、基于目标关键点的实时单目 3D 检测**（RTM3D: Real-Time Monocular 3D Detection from Object Keypoints for Autonomous Driving） ![Paper][venue-eccv]](https://arxiv.org/abs/2001.03343) [![Star](https://img.shields.io/github/stars/Banconxuan/RTM3D.svg?style=social&label=Star)](https://github.com/Banconxuan/RTM3D) <!-- 01-20 -->

**2020 年以前**

- [**OpenPose：利用部件亲和场进行实时多人 2D 姿态估计**（OpenPose: Realtime Multi-Person 2D Pose Estimation Using Part Affinity Fields） ![Paper][venue-tpami]](https://arxiv.org/abs/1812.08008) [![Star](https://img.shields.io/github/stars/CMU-Perceptual-Computing-Lab/openpose.svg?style=social&label=Star)](https://github.com/CMU-Perceptual-Computing-Lab/openpose) <!-- 12-18 -->
- [**视频中基于时间卷积与半监督训练的 3D 人体姿态估计**（3D Human Pose Estimation in Video With Temporal Convolutions and Semi-Supervised Training） ![Paper][venue-cvpr]](https://arxiv.org/abs/1811.11742) [![Star](https://img.shields.io/github/stars/facebookresearch/VideoPose3D.svg?style=social&label=Star)](https://github.com/facebookresearch/VideoPose3D) <!-- 11-18 -->
- [**关注边界：一种感知边界的人脸对齐算法**（Look at Boundary: A Boundary-Aware Face Alignment Algorithm） ![Paper][venue-cvpr]](https://arxiv.org/abs/1805.10483) [![Star](https://img.shields.io/github/stars/wywu/LAB.svg?style=social&label=Star)](https://github.com/wywu/LAB) <!-- 05-18 -->
- [**简单而有效的 3D 人体姿态估计基线**（A Simple Yet Effective Baseline for 3d Human Pose Estimation） ![Paper][venue-iccv]](https://arxiv.org/abs/1705.03098) [![Star](https://img.shields.io/github/stars/una-dinosauria/3d-pose-baseline.svg?style=social&label=Star)](https://github.com/una-dinosauria/3d-pose-baseline) <!-- 05-17 -->
- [**从单张 RGB 图像学习估计 3D 手部姿态**（Learning to Estimate 3D Hand Pose from Single RGB Images） ![Paper][venue-iccv]](https://arxiv.org/abs/1705.01389) [![Star](https://img.shields.io/github/stars/lmb-freiburg/hand3d.svg?style=social&label=Star)](https://github.com/lmb-freiburg/hand3d) <!-- 05-17 -->
- [**利用部件亲和场的实时多人 2D 姿态估计**（Realtime Multi-person 2D Pose Estimation Using Part Affinity Fields） ![Paper][venue-cvpr]](https://arxiv.org/abs/1611.08050) [![Star](https://img.shields.io/github/stars/ZheC/Realtime_Multi-Person_Pose_Estimation.svg?style=social&label=Star)](https://github.com/ZheC/Realtime_Multi-Person_Pose_Estimation) <!-- 11-16 -->
- [**Microsoft COCO：上下文中的常见物体**（Microsoft COCO: Common Objects in Context） ![Paper][venue-eccv]](https://arxiv.org/abs/1405.0312) <!-- 05-14 -->

<a name="sec-6-1-4"></a>

#### 6.1.4. 场景分类

<p align="center">
  <img src="assets/figures/fig-6-5.jpg" width="72%" alt="图 6.5 — 场景分类：上图展示从单标签分类到输出组合式描述的四种任务形式，下图展示从手工设计的描述子到多模态大语言模型（LLM）的方法演进过程，并列出各阶段的代表性方法。">
</p>
<p align="center"><sub><b>图 6.5.</b> 场景分类：上图展示从单标签分类到输出组合式描述的四种任务形式，下图展示从手工设计的描述子到多模态大语言模型（LLM）的方法演进过程，并列出各阶段的代表性方法。</sub></p>

**2025**

- [**SpatialBench：面向空间认知的多模态大语言模型基准测试**（SpatialBench: Benchmarking Multimodal Large Language Models for Spatial Cognition） ![Paper][venue-arxiv]](https://arxiv.org/abs/2511.21471) <!-- 11-25 -->
- [**Gemma 3 技术报告**（Gemma 3 Technical Report） ![Paper][venue-arxiv]](https://arxiv.org/abs/2503.19786) <!-- 03-25 -->
- [**MM-Spatial：探索多模态 LLM 中的 3D 空间理解**（MM-Spatial: Exploring 3D Spatial Understanding in Multimodal LLMs） ![Paper][venue-iccv]](https://arxiv.org/abs/2503.13111) [![Star](https://img.shields.io/github/stars/apple-aiml-research/ml-cubifyanything.svg?style=social&label=Star)](https://github.com/apple-aiml-research/ml-cubifyanything) <!-- 03-25 -->

**2024**

- [**与视觉信息相联系的语言模型为何不擅长图像分类？**（Why are Visually-Grounded Language Models Bad at Image Classification?） ![Paper][venue-neurips]](https://arxiv.org/abs/2405.18415) [![Star](https://img.shields.io/github/stars/yuhui-zh15/VLMClassifier.svg?style=social&label=Star)](https://github.com/yuhui-zh15/VLMClassifier) <!-- 05-24 -->
- [**通过文本描述适配 VLM 改进零样本分类**（Improved Zero-Shot Classification by Adapting VLMs with Text Descriptions） ![Paper][venue-cvpr]](https://arxiv.org/abs/2401.02460) [![Star](https://img.shields.io/github/stars/cvl-umass/AdaptCLIPZS.svg?style=social&label=Star)](https://github.com/cvl-umass/AdaptCLIPZS) <!-- 01-24 -->

**2023**

- [**Qwen-VL：面向理解、定位、文本阅读及更多任务的通用视觉语言模型**（Qwen-VL: A Versatile Vision-Language Model for Understanding, Localization, Text Reading, and Beyond） ![Paper][venue-arxiv]](https://arxiv.org/abs/2308.12966) [![Star](https://img.shields.io/github/stars/QwenLM/Qwen-VL.svg?style=social&label=Star)](https://github.com/QwenLM/Qwen-VL) <!-- 08-23 -->
- [**CLIP2Scene：利用 CLIP 迈向标签高效的 3D 场景理解**（CLIP2Scene: Towards Label-efficient 3D Scene Understanding by CLIP） ![Paper][venue-cvpr]](https://arxiv.org/abs/2301.04926) [![Star](https://img.shields.io/github/stars/runnanchen/CLIP2Scene.svg?style=social&label=Star)](https://github.com/runnanchen/CLIP2Scene) <!-- 01-23 -->

**2022**

- [**一种改进的基于深度网络的自动驾驶汽车场景分类方法**（An Improved Deep Network-Based Scene Classification Method for Self-Driving Cars） ![Paper][venue-tim]](https://doi.org/10.1109/TIM.2022.3146923) <!-- 22 -->

**2020 年以前**

- [**SUN RGB-D：RGB-D 场景理解基准套件**（SUN RGB-D: A RGB-D scene understanding benchmark suite） ![Paper][venue-cvpr]](https://doi.org/10.1109/CVPR.2015.7298655) <!-- 15 -->
- [**利用 Places 数据库学习用于场景识别的深层特征**（Learning Deep Features for Scene Recognition using Places Database） ![Paper][venue-neurips]](https://proceedings.neurips.cc/paper_files/paper/2014/hash/19ea3982b415d7bb3363917eb3d60c4a-Abstract.html) <!-- 14 -->
- [**基于 RGBD 图像的室内分割与支撑关系推断**（Indoor Segmentation and Support Inference from RGBD Images） ![Paper][venue-eccv]](https://doi.org/10.1007/978-3-642-33715-4_54) <!-- 12 -->
- [**识别室内场景**（Recognizing indoor scenes） ![Paper][venue-cvpr]](https://doi.org/10.1109/CVPR.2009.5206537) <!-- 09 -->
- [**超越词袋特征：用于自然场景类别识别的空间金字塔匹配**（Beyond Bags of Features: Spatial Pyramid Matching for Recognizing Natural Scene Categories） ![Paper][venue-cvpr]](https://doi.org/10.1109/CVPR.2006.68) <!-- 06 -->

<a name="sec-6-2"></a>

### 6.2. 空间定位与位置估计

<a name="sec-6-2-1"></a>

#### 6.2.1. 深度估计

<p align="center">
  <img src="assets/figures/fig-6-6.jpg" width="72%" alt="图 6.6 — 深度估计：上图展示四种输入配置，下图按大致出现时间列出五类彼此交叉的方法及其代表性方法。">
</p>
<p align="center"><sub><b>图 6.6.</b> 深度估计：上图展示四种输入配置，下图按大致出现时间列出五类彼此交叉的方法及其代表性方法。</sub></p>

**2026**

- [**零样本世界模型能在发育过程中高效学习**（Zero-shot World Models Are Developmentally Efficient Learners） ![Paper][venue-arxiv]](https://arxiv.org/abs/2604.10333) [![Star](https://img.shields.io/github/stars/awwkl/ZWM.svg?style=social&label=Star)](https://github.com/awwkl/ZWM) <!-- 04-26 -->

**2025**

- [**MonoLENS：用于自监督单目深度估计的带可分离卷积的单目轻量高效网络**（MonoLENS: Monocular Lightweight Efficient Network with Separable Convolutions for Self-Supervised Monocular Depth Estimation） ![Paper][venue-applied-sciences]](https://doi.org/10.3390/app151910393) <!-- 25 -->
- [**LMDepth：面向真实世界部署的轻量级 Mamba 单目深度估计**（LMDepth: Lightweight Mamba-based Monocular Depth Estimation for Real-World Deployment） ![Paper][venue-arxiv]](https://arxiv.org/abs/2505.00980) <!-- 05-25 -->
- [**DERD-Net：从基于事件的射线密度学习深度**（DERD-Net: Learning Depth from Event-based Ray Densities） ![Paper][venue-neurips]](https://arxiv.org/abs/2504.15863) [![Star](https://img.shields.io/github/stars/tub-rip/DERD-Net.svg?style=social&label=Star)](https://github.com/tub-rip/DERD-Net) <!-- 04-25 -->

**2024**

- [**DepthSplat：连接高斯溅射与深度**（DepthSplat: Connecting Gaussian Splatting and Depth） ![Paper][venue-cvpr]](https://arxiv.org/abs/2410.13862) [![Star](https://img.shields.io/github/stars/cvg/depthsplat.svg?style=social&label=Star)](https://github.com/cvg/depthsplat) <!-- 10-24 -->
- [**RSA：通过语言描述解决单目深度估计器中的尺度歧义**（RSA: Resolving Scale Ambiguities in Monocular Depth Estimators through Language Descriptions） ![Paper][venue-neurips]](https://arxiv.org/abs/2410.02924) [![Star](https://img.shields.io/github/stars/Adonis-galaxy/RSA.svg?style=social&label=Star)](https://github.com/Adonis-galaxy/RSA) <!-- 10-24 -->
- [**通过联合学习立体流实现时序事件立体匹配**（Temporal Event Stereo via Joint Learning with Stereoscopic Flow） ![Paper][venue-eccv]](https://arxiv.org/abs/2407.10831) [![Star](https://img.shields.io/github/stars/mickeykang16/TemporalEventStereo.svg?style=social&label=Star)](https://github.com/mickeykang16/TemporalEventStereo) <!-- 07-24 -->
- [**UniDepth：通用单目度量深度估计**（UniDepth: Universal Monocular Metric Depth Estimation） ![Paper][venue-cvpr]](https://arxiv.org/abs/2403.18913) [![Star](https://img.shields.io/github/stars/lpiccinelli-eth/UniDepth.svg?style=social&label=Star)](https://github.com/lpiccinelli-eth/UniDepth) <!-- 03-24 -->
- [**Depth Anything：释放大规模无标注数据的潜力**（Depth Anything: Unleashing the Power of Large-Scale Unlabeled Data） ![Paper][venue-cvpr]](https://arxiv.org/abs/2401.10891) [![Star](https://img.shields.io/github/stars/LiheYoung/Depth-Anything.svg?style=social&label=Star)](https://github.com/LiheYoung/Depth-Anything) <!-- 01-24 -->
- [**自然场景中的 RGBD 物体：扩大基于 RGB-D 视频的真实世界 3D 物体学习规模**（RGBD Objects in the Wild: Scaling Real-World 3D Object Learning from RGB-D Videos） ![Paper][venue-cvpr]](https://arxiv.org/abs/2401.12592) <!-- 01-24 -->

**2023**

- [**改造基于扩散的图像生成器用于单目深度估计**（Repurposing Diffusion-Based Image Generators for Monocular Depth Estimation） ![Paper][venue-cvpr]](https://arxiv.org/abs/2312.02145) [![Star](https://img.shields.io/github/stars/prs-eth/Marigold.svg?style=social&label=Star)](https://github.com/prs-eth/Marigold) <!-- 12-23 -->
- [**释放文本生成图像扩散模型在视觉感知中的潜力**（Unleashing Text-to-Image Diffusion Models for Visual Perception） ![Paper][venue-iccv]](https://arxiv.org/abs/2303.02153) [![Star](https://img.shields.io/github/stars/wl-zhao/VPD.svg?style=social&label=Star)](https://github.com/wl-zhao/VPD) <!-- 03-23 -->
- [**ZoeDepth：结合相对深度与度量深度实现零样本迁移**（ZoeDepth: Zero-shot Transfer by Combining Relative and Metric Depth） ![Paper][venue-arxiv]](https://arxiv.org/abs/2302.12288) [![Star](https://img.shields.io/github/stars/isl-org/ZoeDepth.svg?style=social&label=Star)](https://github.com/isl-org/ZoeDepth) <!-- 02-23 -->
- [**Argoverse 2：面向自动驾驶感知与预测的下一代数据集**（Argoverse 2: Next Generation Datasets for Self-Driving Perception and Forecasting） ![Paper][venue-neurips]](https://arxiv.org/abs/2301.00493) [![Star](https://img.shields.io/github/stars/argoverse/av2-api.svg?style=social&label=Star)](https://github.com/argoverse/av2-api) <!-- 01-23 -->

**2021**

- [**ARKitScenes：利用移动 RGB-D 数据进行 3D 室内场景理解的多样化真实世界数据集**（ARKitScenes: A Diverse Real-World Dataset For 3D Indoor Scene Understanding Using Mobile RGB-D Data） ![Paper][venue-neurips]](https://arxiv.org/abs/2111.08897) [![Star](https://img.shields.io/github/stars/apple-aiml-research/ARKitScenes.svg?style=social&label=Star)](https://github.com/apple-aiml-research/ARKitScenes) <!-- 11-21 -->
- [**KITTI-360：用于 2D 和 3D 城市场景理解的新数据集与基准**（KITTI-360: A Novel Dataset and Benchmarks for Urban Scene Understanding in 2D and 3D） ![Paper][venue-tpami]](https://arxiv.org/abs/2109.13410) [![Star](https://img.shields.io/github/stars/autonomousvision/kitti360LabelTool.svg?style=social&label=Star)](https://github.com/autonomousvision/kitti360LabelTool) <!-- 09-21 -->
- [**用于稠密预测的 Vision Transformer**（Vision Transformers for Dense Prediction） ![Paper][venue-iccv]](https://arxiv.org/abs/2103.13413) [![Star](https://img.shields.io/github/stars/isl-org/DPT.svg?style=social&label=Star)](https://github.com/isl-org/DPT) <!-- 03-21 -->

**2020**

- [**TartanAir：推动视觉 SLAM 极限的数据集**（TartanAir: A Dataset to Push the Limits of Visual SLAM） ![Paper][venue-iros]](https://arxiv.org/abs/2003.14338) [![Star](https://img.shields.io/github/stars/castacks/tartanair_tools.svg?style=social&label=Star)](https://github.com/castacks/tartanair_tools) <!-- 03-20 -->

**2020 年以前**

- [**面向高分辨率多视图立体与立体匹配的级联代价体积**（Cascade Cost Volume for High-Resolution Multi-View Stereo and Stereo Matching） ![Paper][venue-cvpr]](https://arxiv.org/abs/1912.06378) [![Star](https://img.shields.io/github/stars/alibaba/cascade-stereo.svg?style=social&label=Star)](https://github.com/alibaba/cascade-stereo) <!-- 12-19 -->
- [**由大到小：用于单目深度估计的多尺度局部平面引导**（From Big to Small: Multi-Scale Local Planar Guidance for Monocular Depth Estimation） ![Paper][venue-arxiv]](https://arxiv.org/abs/1907.10326) [![Star](https://img.shields.io/github/stars/cleinc/bts.svg?style=social&label=Star)](https://github.com/cleinc/bts) <!-- 07-19 -->
- [**用于单目深度估计的结构化注意力引导卷积神经场**（Structured Attention Guided Convolutional Neural Fields for Monocular Depth Estimation） ![Paper][venue-cvpr]](https://doi.org/10.1109/cvpr.2018.00412) [![Star](https://img.shields.io/github/stars/danxuhk/StructuredAttentionDepthEstimation.svg?style=social&label=Star)](https://github.com/danxuhk/StructuredAttentionDepthEstimation) <!-- 18 -->
- [**深入探究自监督单目深度估计**（Digging Into Self-Supervised Monocular Depth Estimation） ![Paper][venue-iccv]](https://arxiv.org/abs/1806.01260) [![Star](https://img.shields.io/github/stars/nianticlabs/monodepth2.svg?style=social&label=Star)](https://github.com/nianticlabs/monodepth2) <!-- 06-18 -->
- [**MVSNet：面向非结构化多视图立体的深度推断**（MVSNet: Depth Inference for Unstructured Multi-view Stereo） ![Paper][venue-eccv]](https://arxiv.org/abs/1804.02505) <!-- 04-18 -->
- [**多尺度连续 CRFs 作为序列深度网络用于单目深度估计**（Multi-scale Continuous CRFs as Sequential Deep Networks for Monocular Depth Estimation） ![Paper][venue-cvpr]](https://doi.org/10.1109/cvpr.2017.25) [![Star](https://img.shields.io/github/stars/danxuhk/ContinuousCRF-CNN.svg?style=social&label=Star)](https://github.com/danxuhk/ContinuousCRF-CNN) <!-- 17 -->
- [**从视频中无监督学习深度与自身运动**（Unsupervised Learning of Depth and Ego-Motion from Video） ![Paper][venue-cvpr]](https://arxiv.org/abs/1704.07813) [![Star](https://img.shields.io/github/stars/tinghuiz/SfMLearner.svg?style=social&label=Star)](https://github.com/tinghuiz/SfMLearner) <!-- 04-17 -->
- [**用于训练视差、光流和场景流估计卷积网络的大规模数据集**（A Large Dataset to Train Convolutional Networks for Disparity, Optical Flow, and Scene Flow Estimation） ![Paper][venue-cvpr]](https://arxiv.org/abs/1512.02134) <!-- 12-15 -->
- [**Make3D：从单张静态图像学习 3D 场景结构**（Make3D: Learning 3D Scene Structure from a Single Still Image） ![Paper][venue-tpami]](https://doi.org/10.1109/TPAMI.2008.132) <!-- 09 -->

<a name="sec-6-2-2"></a>

#### 6.2.2. 表面法线估计

<p align="center">
  <img src="assets/figures/fig-6-7.jpg" width="82%" alt="图 6.7 — 表面法线估计">
</p>
<p align="center"><sub><b>图 6.7.</b> 表面法线估计。上图中，稠密预测网络（a 为类 ViT 网络，b 为扩散模型变体）将 RGB 图像、视频或多视角输入映射为逐像素的单位法线场 <b>n̂</b> ∈ 𝕊<sup>2</sup>，并以角度误差评估预测结果。</sub></p>

**2026**

- [**TransNormal：面向基于扩散的透明物体法线估计的稠密视觉语义**（TransNormal: Dense Visual Semantics for Diffusion-based Transparent Object Normal Estimation） ![Paper][venue-arxiv]](https://arxiv.org/abs/2602.00839) <!-- 01-26 -->

**2025**

- [**NormalCrafter：从视频扩散先验学习时间一致的法线**（NormalCrafter: Learning Temporally Consistent Normals from Video Diffusion Priors） ![Paper][venue-iccv]](https://arxiv.org/abs/2504.11427) [![Star](https://img.shields.io/github/stars/Binyr/NormalCrafter.svg?style=social&label=Star)](https://github.com/Binyr/NormalCrafter) <!-- 04-25 -->

**2024**

- [**StableNormal：降低扩散方差以获得稳定且锐利的法线**（StableNormal: Reducing Diffusion Variance for Stable and Sharp Normal） ![Paper][venue-tog]](https://arxiv.org/abs/2406.16864) <!-- 06-24 -->
- [**GeoWizard：释放扩散先验在单幅图像 3D 几何估计中的潜力**（GeoWizard: Unleashing the Diffusion Priors for 3D Geometry Estimation from a Single Image） ![Paper][venue-eccv]](https://arxiv.org/abs/2403.12013) [![Star](https://img.shields.io/github/stars/fuxiao0719/GeoWizard.svg?style=social&label=Star)](https://github.com/fuxiao0719/GeoWizard) <!-- 03-24 -->
- [**Metric3D v2：面向零样本度量深度与表面法线估计的通用单目几何基础模型**（Metric3D v2: A Versatile Monocular Geometric Foundation Model for Zero-Shot Metric Depth and Surface Normal Estimation） ![Paper][venue-tpami]](https://arxiv.org/abs/2404.15506) [![Star](https://img.shields.io/github/stars/YvanYin/Metric3D.svg?style=social&label=Star)](https://github.com/YvanYin/Metric3D) <!-- 03-24 -->
- [**重新思考表面法线估计的归纳偏置**（Rethinking Inductive Biases for Surface Normal Estimation） ![Paper][venue-cvpr]](https://arxiv.org/abs/2403.00712) [![Star](https://img.shields.io/github/stars/baegwangbin/DSINE.svg?style=social&label=Star)](https://github.com/baegwangbin/DSINE) <!-- 03-24 -->

**2021**

- [**Omnidata：从 3D 扫描构建多任务中层视觉数据集的可扩展流水线**（Omnidata: A Scalable Pipeline for Making Multi-Task Mid-Level Vision Datasets from 3D Scans） ![Paper][venue-iccv]](https://arxiv.org/abs/2110.04994) [![Star](https://img.shields.io/github/stars/EPFL-VILAB/omnidata.svg?style=social&label=Star)](https://github.com/EPFL-VILAB/omnidata) <!-- 10-21 -->
- [**NeuS：通过体渲染学习神经隐式表面用于多视图重建**（NeuS: Learning Neural Implicit Surfaces by Volume Rendering for Multi-view Reconstruction） ![Paper][venue-neurips]](https://arxiv.org/abs/2106.10689) [![Star](https://img.shields.io/github/stars/Totoro97/NeuS.svg?style=social&label=Star)](https://github.com/Totoro97/NeuS) <!-- 06-21 -->

**2020**

- [**Hypersim：用于整体室内场景理解的逼真合成数据集**（Hypersim: A Photorealistic Synthetic Dataset for Holistic Indoor Scene Understanding） ![Paper][venue-iccv]](https://arxiv.org/abs/2011.02523) [![Star](https://img.shields.io/github/stars/apple-aiml-research/ml-hypersim.svg?style=social&label=Star)](https://github.com/apple-aiml-research/ml-hypersim) <!-- 11-20 -->

<a name="sec-6-2-3"></a>

#### 6.2.3. 高度与距离估计

<p align="center">
  <img src="assets/figures/fig-6-9.jpg" width="72%" alt="图 6.9 — 支持高度与距离估计的几何子任务：（a）利用街道两侧的平行边线确定一个消失点，（b）利用已知平面图案的多视角图像估计相机内参与镜头畸变，（c）地平面的消失线经过各水平方向的消失点。">
</p>
<p align="center"><sub><b>图 6.9.</b> 支持高度与距离估计的几何子任务：（a）利用街道两侧的平行边线确定一个消失点，（b）利用已知平面图案的多视角图像估计相机内参与镜头畸变，（c）地平面的消失线经过各水平方向的消失点。</sub></p>

**2023**

- [**Metric3D：迈向单张图像的零样本度量 3D 预测**（Metric3D: Towards Zero-shot Metric 3D Prediction from A Single Image） ![Paper][venue-iccv]](https://arxiv.org/abs/2307.10984) [![Star](https://img.shields.io/github/stars/YvanYin/Metric3D.svg?style=social&label=Star)](https://github.com/YvanYin/Metric3D) <!-- 07-23 -->

**2021**

- [**RAFT-Stereo：用于立体匹配的多级循环场变换**（RAFT-Stereo: Multilevel Recurrent Field Transforms for Stereo Matching） ![Paper][venue-3dv]](https://arxiv.org/abs/2109.07547) [![Star](https://img.shields.io/github/stars/princeton-vl/RAFT-Stereo.svg?style=social&label=Star)](https://github.com/princeton-vl/RAFT-Stereo) <!-- 09-21 -->
- [**FCOS3D：全卷积单阶段单目 3D 目标检测**（FCOS3D: Fully Convolutional One-Stage Monocular 3D Object Detection） ![Paper][venue-iccvw]](https://arxiv.org/abs/2104.10956) [![Star](https://img.shields.io/github/stars/open-mmlab/mmdetection3d.svg?style=social&label=Star)](https://github.com/open-mmlab/mmdetection3d/tree/main/configs/fcos3d) <!-- 04-21 -->

**2020**

- [**BDD100K：面向异构多任务学习的多样化驾驶数据集**（BDD100K: A Diverse Driving Dataset for Heterogeneous Multitask Learning） ![Paper][venue-cvpr]](https://openaccess.thecvf.com/content_CVPR_2020/html/Yu_BDD100K_A_Diverse_Driving_Dataset_for_Heterogeneous_Multitask_Learning_CVPR_2020_paper.html) [![Star](https://img.shields.io/github/stars/SysCV/bdd100k-models.svg?style=social&label=Star)](https://github.com/SysCV/bdd100k-models) <!-- 20 -->

**2020 年以前**

- [**用于类别级 6D 物体位姿与尺寸估计的归一化物体坐标空间**（Normalized Object Coordinate Space for Category-Level 6D Object Pose and Size Estimation） ![Paper][venue-cvpr]](https://arxiv.org/abs/1901.02970) [![Star](https://img.shields.io/github/stars/hughw19/NOCS_CVPR2019.svg?style=social&label=Star)](https://github.com/hughw19/NOCS_CVPR2019) <!-- 01-19 -->
- [**2018 年 NVIDIA AI City 挑战赛**（The 2018 NVIDIA AI City Challenge） ![Paper][venue-cvpr]](https://openaccess.thecvf.com/content_cvpr_2018_workshops/w3/html/Naphade_The_2018_NVIDIA_CVPR_2018_paper.html) <!-- 18 -->
- [**用于自动单相机视觉测速的综合数据集**（Comprehensive Data Set for Automatic Single Camera Visual Speed Measurement） ![Paper][venue-arxiv]](https://arxiv.org/abs/1702.06441) <!-- 02-17 -->
- [**视觉与机器人学的交汇：KITTI 数据集**（Vision meets robotics: The KITTI dataset） ![Paper][venue-ijrr]](https://doi.org/10.1177/0278364913491297) <!-- 13 -->
- [**计算机视觉中的多视图几何**（Multiple View Geometry in Computer Vision） ![Paper][venue-book]](https://doi.org/10.1017/cbo9780511811685) <!-- 04 -->
- [**一种灵活的相机标定新技术**（A Flexible New Technique for Camera Calibration） ![Paper][venue-tpami]](https://doi.org/10.1109/34.888718) <!-- 00 -->
- [**单视图计量学**（Single View Metrology） ![Paper][venue-ijcv]](https://doi.org/10.1023/A:1026598000963) <!-- 00 -->

<a name="sec-6-2-4"></a>

#### 6.2.4. 视觉里程计与相机位姿估计

<p align="center">
  <img src="assets/figures/fig-6-11.jpg" width="60%" alt="图 6.11 — 视觉里程计与相机位姿估计">
</p>
<p align="center"><sub><b>图 6.11.</b> 视觉里程计与相机位姿估计。上图将视频或无序图像集映射为相对运动 ∆<b>T</b><sub><i>i</i>→<i>j</i></sub>、已知场景中的绝对位姿 <b>T</b><sub><i>q</i></sub>，或与场景结构联合估计的相机位姿 {<b>T</b><sub><i>t</i></sub>}。</sub></p>

**2024**

- [**Reloc3r：大规模训练相对相机位姿回归以实现可泛化、快速且准确的视觉定位**（Reloc3r: Large-Scale Training of Relative Camera Pose Regression for Generalizable, Fast, and Accurate Visual Localization） ![Paper][venue-cvpr]](https://arxiv.org/abs/2412.08376) [![Star](https://img.shields.io/github/stars/ffrivera0/reloc3r.svg?style=social&label=Star)](https://github.com/ffrivera0/reloc3r) <!-- 12-24 -->
- [**MonST3R：在存在运动的情况下估计几何结构的简单方法**（MonST3R: A Simple Approach for Estimating Geometry in the Presence of Motion） ![Paper][venue-iclr]](https://arxiv.org/abs/2410.03825) [![Star](https://img.shields.io/github/stars/Junyi42/monst3r.svg?style=social&label=Star)](https://github.com/Junyi42/monst3r) <!-- 10-24 -->
- [**重新审视从运动中恢复结构的全局方法**（Global Structure-from-Motion Revisited） ![Paper][venue-eccv]](https://arxiv.org/abs/2407.20219) [![Star](https://img.shields.io/github/stars/colmap/glomap.svg?style=social&label=Star)](https://github.com/colmap/glomap) <!-- 07-24 -->
- [**场景坐标重建：通过增量学习重定位器为图像集确定位姿**（Scene Coordinate Reconstruction: Posing of Image Collections via Incremental Learning of a Relocalizer） ![Paper][venue-eccv]](https://arxiv.org/abs/2404.14351) <!-- 04-24 -->

**2021**

- [**DROID-SLAM：面向单目、双目和 RGB-D 相机的深度视觉 SLAM**（DROID-SLAM: Deep Visual SLAM for Monocular, Stereo, and RGB-D Cameras） ![Paper][venue-neurips]](https://arxiv.org/abs/2108.10869) [![Star](https://img.shields.io/github/stars/princeton-vl/DROID-SLAM.svg?style=social&label=Star)](https://github.com/princeton-vl/DROID-SLAM) <!-- 08-21 -->

**2020 年以前**

- [**重新审视运动恢复结构（SfM）**（Structure-from-Motion Revisited） ![Paper][venue-cvpr]](https://doi.org/10.1109/CVPR.2016.445) [![Star](https://img.shields.io/github/stars/colmap/colmap.svg?style=social&label=Star)](https://github.com/colmap/colmap) <!-- 16 -->
- [**PoseNet：用于实时 6-DOF 相机重定位的卷积网络**（PoseNet: A Convolutional Network for Real-Time 6-DOF Camera Relocalization） ![Paper][venue-iccv]](https://doi.org/10.1109/ICCV.2015.336) <!-- 15 -->
- [**用于 RGB-D 图像中相机重定位的场景坐标回归森林**（Scene Coordinate Regression Forests for Camera Relocalization in RGB-D Images） ![Paper][venue-cvpr]](https://doi.org/10.1109/CVPR.2013.377) <!-- 13 -->

<a name="sec-6-2-5"></a>

#### 6.2.5. 位姿估计

<p align="center">
  <img src="assets/figures/fig-6-12.jpg" width="72%" alt="图 6.12 — 6-DoF 目标位姿估计">
</p>
<p align="center"><sub><b>图 6.12.</b> 6-DoF 目标位姿估计。上图中，给定 CAD 网格、规范坐标系或少量参考视图，恢复 RGB(-D) 图像中每个刚体的位姿 <b>T</b><sub><i>o</i></sub> ∈ SE(3)。</sub></p>

**2026**

- [**BOP-Refer：单目 3D 和 2D 物体定位基准**（BOP-Refer: Benchmark for Monocular 3D and 2D Object Grounding） ![Paper][venue-arxiv]](https://arxiv.org/abs/2611.34862) [![Star](https://img.shields.io/github/stars/thodan/bop_refer_toolkit.svg?style=social&label=Star)](https://github.com/thodan/bop_refer_toolkit) <!-- 11-26 -->

**2025**

- [**面向基于模型与无模型的 6D 物体位姿估计的 BOP Challenge 2024**（BOP Challenge 2024 on Model-Based and Model-Free 6D Object Pose Estimation） ![Paper][venue-arxiv]](https://arxiv.org/abs/2504.02812) [![Star](https://img.shields.io/github/stars/thodan/bop_toolkit.svg?style=social&label=Star)](https://github.com/thodan/bop_toolkit) <!-- 04-25 -->
- [**Any6D：新物体的无模型 6D 位姿估计**（Any6D: Model-free 6D Pose Estimation of Novel Objects） ![Paper][venue-cvpr]](https://arxiv.org/abs/2503.18673) [![Star](https://img.shields.io/github/stars/taeyeopl/Any6D.svg?style=social&label=Star)](https://github.com/taeyeopl/Any6D) <!-- 03-25 -->
- [**Diff9D：基于扩散的域泛化类别级 9-DoF 物体位姿估计**（Diff9D: Diffusion-Based Domain-Generalized Category-Level 9-DoF Object Pose Estimation） ![Paper][venue-tpami]](https://arxiv.org/abs/2502.02525) [![Star](https://img.shields.io/github/stars/CNJianLiu/Diff9D.svg?style=social&label=Star)](https://github.com/CNJianLiu/Diff9D) <!-- 02-25 -->

**2024**

- [**FreeZe：利用几何与视觉基础模型的免训练零样本 6D 位姿估计**（FreeZe: Training-Free Zero-Shot 6D Pose Estimation with Geometric and Vision Foundation Models） ![Paper][venue-eccv]](https://doi.org/10.1007/978-3-031-73226-3_24) <!-- 24 -->

**2023**

- [**FoundationPose：新物体的统一 6D 位姿估计与跟踪**（FoundationPose: Unified 6D Pose Estimation and Tracking of Novel Objects） ![Paper][venue-cvpr]](https://arxiv.org/abs/2312.08344) [![Star](https://img.shields.io/github/stars/NVlabs/FoundationPose.svg?style=social&label=Star)](https://github.com/NVlabs/FoundationPose) <!-- 12-23 -->
- [**GigaPose：通过单个对应关系实现快速且鲁棒的新物体位姿估计**（GigaPose: Fast and Robust Novel Object Pose Estimation via One Correspondence） ![Paper][venue-cvpr]](https://arxiv.org/abs/2311.14155) [![Star](https://img.shields.io/github/stars/nv-nguyen/gigapose.svg?style=social&label=Star)](https://github.com/nv-nguyen/gigapose) <!-- 11-23 -->

**2022**

- [**OnePose：无需 CAD 模型的单样本物体位姿估计**（OnePose: One-Shot Object Pose Estimation without CAD Models） ![Paper][venue-cvpr]](https://arxiv.org/abs/2205.12257) [![Star](https://img.shields.io/github/stars/zju3dv/OnePose.svg?style=social&label=Star)](https://github.com/zju3dv/OnePose) <!-- 05-22 -->
- [**EPro-PnP：用于单目物体位姿估计的广义端到端概率透视 n 点法**（EPro-PnP: Generalized End-to-End Probabilistic Perspective-n-Points for Monocular Object Pose Estimation） ![Paper][venue-cvpr]](https://arxiv.org/abs/2203.13254) [![Star](https://img.shields.io/github/stars/tjiiv-cprg/EPro-PnP.svg?style=social&label=Star)](https://github.com/tjiiv-cprg/EPro-PnP) <!-- 03-22 -->

**2021**

- [**GDR-Net：面向单目 6D 物体位姿估计的几何引导直接回归网络**（GDR-Net: Geometry-Guided Direct Regression Network for Monocular 6D Object Pose Estimation） ![Paper][venue-cvpr]](https://doi.org/10.1109/cvpr46437.2021.01634) [![Star](https://img.shields.io/github/stars/THU-DA-6D-Pose-Group/GDR-Net.svg?style=social&label=Star)](https://github.com/THU-DA-6D-Pose-Group/GDR-Net) <!-- 21 -->

**2020 年以前**

- [**航天器位姿估计数据集（SPEED）**（Spacecraft Pose Estimation Dataset (SPEED)） ![Paper][venue-paper]](https://purl.stanford.edu/dz692fn7184) <!-- 19 -->
- [**BOP：6D 物体位姿估计基准**（BOP: Benchmark for 6D Object Pose Estimation） ![Paper][venue-eccv]](https://arxiv.org/abs/1808.08319) [![Star](https://img.shields.io/github/stars/thodan/bop_toolkit.svg?style=social&label=Star)](https://github.com/thodan/bop_toolkit) <!-- 08-18 -->
- [**PoseCNN：用于杂乱场景中 6D 物体位姿估计的卷积神经网络**（PoseCNN: A Convolutional Neural Network for 6D Object Pose Estimation in Cluttered Scenes） ![Paper][venue-rss]](https://arxiv.org/abs/1711.00199) <!-- 11-17 -->
- [**T-LESS：用于无纹理物体 6D 位姿估计的 RGB-D 数据集**（T-LESS: An RGB-D Dataset for 6D Pose Estimation of Texture-Less Objects） ![Paper][venue-wacv]](https://arxiv.org/abs/1701.05498) [![Star](https://img.shields.io/github/stars/thodan/t-less_toolkit.svg?style=social&label=Star)](https://github.com/thodan/t-less_toolkit) <!-- 01-17 -->
- [**利用 3D 物体坐标学习 6D 物体位姿估计**（Learning 6D Object Pose Estimation Using 3D Object Coordinates） ![Paper][venue-eccv]](https://doi.org/10.1007/978-3-319-10605-2_35) <!-- 14 -->

<a name="sec-6-3"></a>

### 6.3. 空间结构构建

<a name="sec-6-3-1"></a>

#### 6.3.1. 空间关系抽取

<p align="center">
  <img src="assets/figures/fig-6-13.jpg" width="60%" alt="图 6.13 — 空间关系抽取">
</p>
<p align="center"><sub><b>图 6.13.</b> 空间关系抽取。上图中，给定视觉场景（图像、视频、点云或 RGB-D）与两个目标对象（<i>O</i><sub>1</sub>, <i>O</i><sub>2</sub>），预测（a）闭集关系标签（VSC）、（b）自由形式描述（VSD）或（c）定量的度量估计值。</sub></p>

**2025**

- [**利用自适应多模态模型提升道路事件检测**（Boosting Road Event Detection with Adaptive Multi-Modal Models） ![Paper][venue-icme]](https://doi.org/10.1109/ICME59968.2025.11210207) <!-- 25 -->
- [**利用交通场景图评估碰撞风险的边特征增强网络**（Edge Feature-Enhanced Network for Collision Risk Assessment Using Traffic Scene Graphs） ![Paper][venue-its-magazine]](https://doi.org/10.1109/MITS.2024.3458393) <!-- 25 -->
- [**面向机器人学的空间关系感知数据集**（A Spatial Relationship Aware Dataset for Robotics） ![Paper][venue-acmmm]](https://arxiv.org/abs/2506.12525) [![Star](https://img.shields.io/github/stars/PengPaulWang/SpatialAwareRobotDataset.svg?style=social&label=Star)](https://github.com/PengPaulWang/SpatialAwareRobotDataset) <!-- 06-25 -->
- [**SpatialLLM：面向空间智能大型多模态模型的复合式 3D 信息设计**（SpatialLLM: A Compound 3D-Informed Design towards Spatially-Intelligent Large Multimodal Models） ![Paper][venue-cvpr]](https://arxiv.org/abs/2505.00788) <!-- 05-25 -->

**2024**

- [**LLaVA-SpaceSGG：面向带有增强空间关系的开放词汇场景图生成的视觉指令微调**（LLaVA-SpaceSGG: Visual Instruct Tuning for Open-Vocabulary Scene Graph Generation with Enhanced Spatial Relations） ![Paper][venue-wacv]](https://arxiv.org/abs/2412.06322) [![Star](https://img.shields.io/github/stars/Endlinc/LLaVA-SpaceSGG.svg?style=social&label=Star)](https://github.com/Endlinc/LLaVA-SpaceSGG) <!-- 12-24 -->
- [**SpatialBot：利用视觉语言模型实现精确空间理解**（SpatialBot: Precise Spatial Understanding with Vision Language Models） ![Paper][venue-icra]](https://arxiv.org/abs/2406.13642) [![Star](https://img.shields.io/github/stars/BAAI-DCAI/SpatialBot.svg?style=social&label=Star)](https://github.com/BAAI-DCAI/SpatialBot) <!-- 06-24 -->
- [**SpatialRGPT：视觉语言模型中基于视觉定位的空间推理**（SpatialRGPT: Grounded Spatial Reasoning in Vision-Language Models） ![Paper][venue-neurips]](https://arxiv.org/abs/2406.01584) <!-- 06-24 -->
- [**SpatialVLM：赋予视觉语言模型空间推理能力**（SpatialVLM: Endowing Vision-Language Models with Spatial Reasoning Capabilities） ![Paper][venue-cvpr]](https://arxiv.org/abs/2401.12168) <!-- 01-24 -->

**2023**

- [**通过整体 3D 场景理解生成视觉空间描述**（Generating Visual Spatial Description via Holistic 3D Scene Understanding） ![Paper][venue-acl]](https://arxiv.org/abs/2305.11768) [![Star](https://img.shields.io/github/stars/zhaoyucs/VSD.svg?style=social&label=Star)](https://github.com/zhaoyucs/VSD) <!-- 05-23 -->

**2022**

- [**视觉空间描述：面向空间的可控图像到文本生成**（Visual Spatial Description: Controlled Spatial-Oriented Image-to-Text Generation） ![Paper][venue-emnlp]](https://arxiv.org/abs/2210.11109) [![Star](https://img.shields.io/github/stars/zhaoyucs/VSD.svg?style=social&label=Star)](https://github.com/zhaoyucs/VSD) <!-- 10-22 -->

**2021**

- [**roadscene2vec：用于提取和嵌入道路场景图的工具**（roadscene2vec: A tool for extracting and embedding road scene-graphs） ![Paper][venue-kbs]](https://arxiv.org/abs/2109.01183) [![Star](https://img.shields.io/github/stars/AICPS/roadscene2vec.svg?style=social&label=Star)](https://github.com/AICPS/roadscene2vec) <!-- 09-21 -->

**2020 年以前**

- [**SpatialSense：用于空间关系识别的对抗性众包基准**（SpatialSense: An Adversarially Crowdsourced Benchmark for Spatial Relation Recognition） ![Paper][venue-iccv]](https://arxiv.org/abs/1908.02660) [![Star](https://img.shields.io/github/stars/princeton-vl/SpatialSense.svg?style=social&label=Star)](https://github.com/princeton-vl/SpatialSense) <!-- 08-19 -->

<a name="sec-6-3-2"></a>

#### 6.3.2. 场景图生成

<p align="center">
  <img src="assets/figures/fig-6-14.jpg" width="72%" alt="图 6.14 — 按输入模态（上）与子任务设置（下）划分的场景图生成。">
</p>
<p align="center"><sub><b>图 6.14.</b> 按输入模态（上）与子任务设置（下）划分的场景图生成。</sub></p>

**2025**

- [**STAR：首个面向大幅卫星影像场景图生成的数据集与大规模基准**（STAR: A First-Ever Dataset and a Large-Scale Benchmark for Scene Graph Generation in Large-Size Satellite Imagery） ![Paper][venue-tpami]](https://doi.org/10.1109/TPAMI.2024.3508072) [![Star](https://img.shields.io/github/stars/VisionXLab/STAR-MMRotate.svg?style=social&label=Star)](https://github.com/VisionXLab/STAR-MMRotate) <!-- 25 -->
- [**结合 3D 场景图与机器人本体论构建可指导行动的机器人知识库**（Generating Actionable Robot Knowledge Bases by Combining 3D Scene Graphs with Robot Ontologies） ![Paper][venue-iros]](https://arxiv.org/abs/2507.11770) <!-- 07-25 -->
- [**DiscoSG：通过迭代图细化迈向篇章级文本场景图解析**（DiscoSG: Towards Discourse-Level Text Scene Graph Parsing through Iterative Graph Refinement） ![Paper][venue-emnlp]](https://arxiv.org/abs/2506.15583) [![Star](https://img.shields.io/github/stars/ShaoqLin/DiscoSG.svg?style=social&label=Star)](https://github.com/ShaoqLin/DiscoSG) <!-- 06-25 -->
- [**EgoExOR：以第一视角与外部视角为核心、面向手术活动理解的手术室数据集**（EgoExOR: An Ego-Exo-Centric Operating Room Dataset for Surgical Activity Understanding） ![Paper][venue-neurips]](https://arxiv.org/abs/2505.24287) [![Star](https://img.shields.io/github/stars/ardamamur/EgoExOR.svg?style=social&label=Star)](https://github.com/ardamamur/EgoExOR) <!-- 05-25 -->
- [**LLM 遇上场景图：大语言模型能否理解并生成场景图？一项基准与实证研究**（LLM Meets Scene Graph: Can Large Language Models Understand and Generate Scene Graphs? A Benchmark and Empirical Study） ![Paper][venue-acl]](https://arxiv.org/abs/2505.19510) [![Star](https://img.shields.io/github/stars/docworlds/tsg-bench.svg?style=social&label=Star)](https://github.com/docworlds/tsg-bench) <!-- 05-25 -->
- [**MM-OR：用于高强度手术环境语义理解的大型多模态手术室数据集**（MM-OR: A Large Multimodal Operating Room Dataset for Semantic Understanding of High-Intensity Surgical Environments） ![Paper][venue-cvpr]](https://arxiv.org/abs/2503.02579) [![Star](https://img.shields.io/github/stars/egeozsoy/MM-OR.svg?style=social&label=Star)](https://github.com/egeozsoy/MM-OR) <!-- 03-25 -->
- [**通用场景图生成**（Universal Scene Graph Generation） ![Paper][venue-cvpr]](https://arxiv.org/abs/2503.15005) <!-- 03-25 -->

**2024**

- [**结合隐式与显式先验知识的分层家庭动作理解**（Hierarchical Home Action Understanding with Implicit and Explicit Prior Knowledge） ![Paper][venue-icassp]](https://doi.org/10.1109/ICASSP48485.2024.10445997) <!-- 24 -->
- [**RoboHop：面向开放世界视觉导航的基于分割区域的拓扑地图表征**（RoboHop: Segment-based Topological Map Representation for Open-World Visual Navigation） ![Paper][venue-icra]](https://arxiv.org/abs/2405.05792) <!-- 05-24 -->
- [**EGTR：从 Transformer 中提取图用于场景图生成**（EGTR: Extracting Graph from Transformer for Scene Graph Generation） ![Paper][venue-cvpr]](https://arxiv.org/abs/2404.02072) [![Star](https://img.shields.io/github/stars/naver-ai/egtr.svg?style=social&label=Star)](https://github.com/naver-ai/egtr) <!-- 04-24 -->
- [**用于语言引导机器人导航的分层开放词汇 3D 场景图**（Hierarchical Open-Vocabulary 3D Scene Graphs for Language-Grounded Robot Navigation） ![Paper][venue-rss]](https://arxiv.org/abs/2403.17846) <!-- 03-24 -->

**2023**

- [**基于交互增强场景图学习行人碰撞风险评估**（Learning From Interaction-Enhanced Scene Graph for Pedestrian Collision Risk Assessment） ![Paper][venue-t--iv]](https://doi.org/10.1109/TIV.2023.3309274) <!-- 23 -->
- [**全景视频场景图生成**（Panoptic Video Scene Graph Generation） ![Paper][venue-cvpr]](https://arxiv.org/abs/2311.17058) [![Star](https://img.shields.io/github/stars/LilyDaytoy/OpenPVSG.svg?style=social&label=Star)](https://github.com/LilyDaytoy/OpenPVSG) <!-- 11-23 -->
- [**FACTUAL：面向忠实且一致的文本场景图解析的基准**（FACTUAL: A Benchmark for Faithful and Consistent Textual Scene Graph Parsing） ![Paper][venue-acl]](https://arxiv.org/abs/2305.17497) [![Star](https://img.shields.io/github/stars/zhuang-li/FactualSceneGraph.svg?style=social&label=Star)](https://github.com/zhuang-li/FactualSceneGraph) <!-- 05-23 -->

**2022**

- [**迈向驾驶场景理解：第一视角交通场景图表示的范式与基准数据集**（Toward Driving Scene Understanding: A Paradigm and Benchmark Dataset for Ego-Centric Traffic Scene Graph Representation） ![Paper][venue-paper]](https://doi.org/10.1109/jrfid.2022.3207017) <!-- 22 -->
- [**全景场景图生成**（Panoptic Scene Graph Generation） ![Paper][venue-eccv]](https://arxiv.org/abs/2207.11247) [![Star](https://img.shields.io/github/stars/Jingkang50/OpenPSG.svg?style=social&label=Star)](https://github.com/Jingkang50/OpenPSG) <!-- 07-22 -->
- [**CLIP-Event：利用事件结构连接文本与图像**（CLIP-Event: Connecting Text and Images with Event Structures） ![Paper][venue-cvpr]](https://arxiv.org/abs/2201.05078) [![Star](https://img.shields.io/github/stars/limanling/clip-event.svg?style=social&label=Star)](https://github.com/limanling/clip-event) <!-- 01-22 -->

**2021**

- [**面向视频场景图生成的目标自适应上下文聚合**（Target Adaptive Context Aggregation for Video Scene Graph Generation） ![Paper][venue-iccv]](https://arxiv.org/abs/2108.08121) [![Star](https://img.shields.io/github/stars/MCG-NJU/TRACE.svg?style=social&label=Star)](https://github.com/MCG-NJU/TRACE) <!-- 08-21 -->
- [**用于动态场景图生成的时空 Transformer**（Spatial-Temporal Transformer for Dynamic Scene Graph Generation） ![Paper][venue-iccv]](https://arxiv.org/abs/2107.12309) [![Star](https://img.shields.io/github/stars/yrcong/STTran.svg?style=social&label=Star)](https://github.com/yrcong/STTran) <!-- 07-21 -->
- [**用于无偏场景图生成的带自适应消息传递的二分图网络**（Bipartite Graph Network With Adaptive Message Passing for Unbiased Scene Graph Generation） ![Paper][venue-cvpr]](https://arxiv.org/abs/2104.00308) <!-- 04-21 -->
- [**SceneGraphFusion：从 RGB-D 序列进行增量 3D 场景图预测**（SceneGraphFusion: Incremental 3D Scene Graph Prediction From RGB-D Sequences） ![Paper][venue-cvpr]](https://arxiv.org/abs/2103.14898) [![Star](https://img.shields.io/github/stars/ShunChengWu/SceneGraphFusion.svg?style=social&label=Star)](https://github.com/ShunChengWu/SceneGraphFusion) <!-- 03-21 -->

**2020**

- [**从 3D 室内重建学习 3D 语义场景图**（Learning 3D Semantic Scene Graphs From 3D Indoor Reconstructions） ![Paper][venue-cvpr]](https://arxiv.org/abs/2004.03967) <!-- 04-20 -->

**2020 年以前**

- [**ConceptNet 5.5：开放的多语言通用知识图谱**（ConceptNet 5.5: An Open Multilingual Graph of General Knowledge） ![Paper][venue-aaai]](https://doi.org/10.1609/aaai.v31i1.11164) [![Star](https://img.shields.io/github/stars/commonsense/conceptnet5.svg?style=social&label=Star)](https://github.com/commonsense/conceptnet5) <!-- 17 -->
- [**Neural Motifs：结合全局上下文的场景图解析**（Neural Motifs: Scene Graph Parsing With Global Context） ![Paper][venue-cvpr]](https://arxiv.org/abs/1711.06640) [![Star](https://img.shields.io/github/stars/rowanz/neural-motifs.svg?style=social&label=Star)](https://github.com/rowanz/neural-motifs) <!-- 11-17 -->
- [**基于场景图的图像检索**（Image retrieval using scene graphs） ![Paper][venue-cvpr]](https://doi.org/10.1109/CVPR.2015.7298990) <!-- 15 -->

<a name="sec-6-3-3"></a>

#### 6.3.3. 布局估计与房间解析

<p align="center">
  <img src="assets/figures/fig-6-15.jpg" width="72%" alt="图 6.15 — 结构布局估计的输入与输出表征。">
</p>
<p align="center"><sub><b>图 6.15.</b> 结构布局估计的输入与输出表征。</sub></p>

**2021**

- [**利用注意力机制进行视角投影：通过跨视角变换估计单目道路场景布局**（Projecting Your View Attentively: Monocular Road Scene Layout Estimation via Cross-View Transformation） ![Paper][venue-cvpr]](https://openaccess.thecvf.com/content/CVPR2021/html/Yang_Projecting_Your_View_Attentively_Monocular_Road_Scene_Layout_Estimation_via_CVPR_2021_paper.html) [![Star](https://img.shields.io/github/stars/JonDoe-297/cross-view.svg?style=social&label=Star)](https://github.com/JonDoe-297/cross-view) <!-- 21 -->
- [**LED2-Net：通过可微深度渲染的单目 360 度布局估计**（LED2-Net: Monocular 360deg Layout Estimation via Differentiable Depth Rendering） ![Paper][venue-cvpr]](https://arxiv.org/abs/2104.00568) [![Star](https://img.shields.io/github/stars/fuenwang/LED2-Net.svg?style=social&label=Star)](https://github.com/fuenwang/LED2-Net) <!-- 04-21 -->

**2020**

- [**AtlantaNet：超越曼哈顿世界假设，从单张 360° 图像推断 3D 室内布局**（AtlantaNet: Inferring the 3D Indoor Layout from a Single 360° Image Beyond the Manhattan World Assumption） ![Paper][venue-eccv]](https://doi.org/10.1007/978-3-030-58598-3_26) [![Star](https://img.shields.io/github/stars/crs4/AtlantaNet.svg?style=social&label=Star)](https://github.com/crs4/AtlantaNet) <!-- 20 -->
- [**GeoLayout：基于平面深度图的几何驱动房间布局估计**（GeoLayout: Geometry Driven Room Layout Estimation Based on Depth Maps of Planes） ![Paper][venue-eccv]](https://arxiv.org/abs/2008.06286) <!-- 08-20 -->

**2020 年以前**

- [**HorizonNet：利用 1D 表征与全景拉伸数据增强学习房间布局**（HorizonNet: Learning Room Layout With 1D Representation and Pano Stretch Data Augmentation） ![Paper][venue-cvpr]](https://arxiv.org/abs/1901.03861) [![Star](https://img.shields.io/github/stars/sunset1995/HorizonNet.svg?style=social&label=Star)](https://github.com/sunset1995/HorizonNet) <!-- 01-19 -->
- [**LayoutNet：从单张 RGB 图像重建 3D 房间布局**（LayoutNet: Reconstructing the 3D Room Layout From a Single RGB Image） ![Paper][venue-cvpr]](https://arxiv.org/abs/1803.08999) [![Star](https://img.shields.io/github/stars/zouchuhang/LayoutNet.svg?style=social&label=Star)](https://github.com/zouchuhang/LayoutNet) <!-- 03-18 -->
- [**学习信息丰富的边缘图用于室内场景布局预测**（Learning Informative Edge Maps for Indoor Scene Layout Prediction） ![Paper][venue-iccv]](https://doi.org/10.1109/ICCV.2015.113) <!-- 15 -->
- [**恢复杂乱房间的空间布局**（Recovering the spatial layout of cluttered rooms） ![Paper][venue-iccv]](https://doi.org/10.1109/ICCV.2009.5459411) <!-- 09 -->

<a name="sec-6-3-4"></a>

#### 6.3.4. 动作检测

<p align="center">
  <img src="assets/figures/fig-6-17.jpg" width="72%" alt="图 6.17 — 动作检测：未裁剪视频中的每个动作实例都被定位到 [t (s), t (e)] 并标注类别 c（上）。">
</p>
<p align="center"><sub><b>图 6.17.</b> 动作检测：未裁剪视频中的每个动作实例都被定位到 [<i>t</i><sub><i>s</i></sub>, <i>t</i><sub><i>e</i></sub>] 并标注类别 <i>c</i>（上）。</sub></p>

**2026**

- [**协同的音频-文本线索：弱监督时序动作定位的跨模态框架**（Synergistic audio-textual cues: A cross-modal framework for weakly-supervised temporal action localization） ![Paper][venue-pattern-recognition]](https://doi.org/10.1016/j.patcog.2026.113526) <!-- 26 -->

**2025**

- [**感知姿态的弱监督动作分割**（Pose-Aware Weakly-Supervised Action Segmentation） ![Paper][venue-cvprw]](https://arxiv.org/abs/2504.05700) <!-- 04-25 -->

**2024**

- [**为点级弱监督时序动作定位重新对齐置信度与时序显著性信息**（Realigning Confidence with Temporal Saliency Information for Point-Level Weakly-Supervised Temporal Action Localization） ![Paper][venue-cvpr]](https://doi.org/10.1109/CVPR52733.2024.01745) [![Star](https://img.shields.io/github/stars/zyxia1009/CVPR2024-TSPNet.svg?style=social&label=Star)](https://github.com/zyxia1009/CVPR2024-TSPNet) <!-- 24 -->
- [**利用 VLM 的可定位性与语义进行开放词汇动作检测**（Exploiting VLM Localizability and Semantics for Open Vocabulary Action Detection） ![Paper][venue-wacv]](https://arxiv.org/abs/2411.10922) [![Star](https://img.shields.io/github/stars/Cogito2012/OpenMixer.svg?style=social&label=Star)](https://github.com/Cogito2012/OpenMixer) <!-- 11-24 -->
- [**从观察者凝视中学习：面向人-物交互识别的零样本注意力预测**（Learning from Observer Gaze: Zero-Shot Attention Prediction Oriented by Human-Object Interaction Recognition） ![Paper][venue-cvpr]](https://arxiv.org/abs/2405.09931) <!-- 05-24 -->
- [**用于多标签时序动作检测的双 DETR**（Dual DETRs for Multi-Label Temporal Action Detection） ![Paper][venue-cvpr]](https://arxiv.org/abs/2404.00653) <!-- 03-24 -->

**2022**

- [**FineAction：用于时序动作定位的细粒度视频数据集**（FineAction: A Fine-Grained Video Dataset for Temporal Action Localization） ![Paper][venue-tip]](https://doi.org/10.1109/TIP.2022.3217368) [![Star](https://img.shields.io/github/stars/Richard-61/FineAction.svg?style=social&label=Star)](https://github.com/Richard-61/FineAction) <!-- 22 -->
- [**ReAct：基于关系查询的时序动作检测**（ReAct: Temporal Action Detection with Relational Queries） ![Paper][venue-eccv]](https://arxiv.org/abs/2207.07097) [![Star](https://img.shields.io/github/stars/dingfengshi/ReAct.svg?style=social&label=Star)](https://github.com/dingfengshi/ReAct) <!-- 07-22 -->

**2021**

- [**MoVi：大型多用途人体运动与视频数据集**（MoVi: A large multi-purpose human motion and video dataset） ![Paper][venue-plos-one]](https://doi.org/10.1371/journal.pone.0253157) [![Star](https://img.shields.io/github/stars/saeed1262/MoVi-Toolbox.svg?style=social&label=Star)](https://github.com/saeed1262/MoVi-Toolbox) <!-- 21 -->
- [**CoLA：基于片段对比学习的弱监督时序动作定位**（CoLA: Weakly-Supervised Temporal Action Localization With Snippet Contrastive Learning） ![Paper][venue-cvpr]](https://arxiv.org/abs/2103.16392) [![Star](https://img.shields.io/github/stars/zhang-can/CoLA.svg?style=social&label=Star)](https://github.com/zhang-can/CoLA) <!-- 03-21 -->
- [**学习显著边界特征用于无锚框时序动作定位**（Learning Salient Boundary Feature for Anchor-free Temporal Action Localization） ![Paper][venue-cvpr]](https://arxiv.org/abs/2103.13137) [![Star](https://img.shields.io/github/stars/TencentYoutuResearch/ActionDetection-AFSD.svg?style=social&label=Star)](https://github.com/TencentYoutuResearch/ActionDetection-AFSD) <!-- 03-21 -->

**2020 年以前**

- [**BSN：用于生成时序动作候选片段的边界敏感网络**（BSN: Boundary Sensitive Network for Temporal Action Proposal Generation） ![Paper][venue-eccv]](https://arxiv.org/abs/1806.02964) [![Star](https://img.shields.io/github/stars/wzmsltw/BSN-boundary-sensitive-network.pytorch.svg?style=social&label=Star)](https://github.com/wzmsltw/BSN-boundary-sensitive-network.pytorch) <!-- 06-18 -->
- [**深入审视用于动作识别的时空卷积**（A Closer Look at Spatiotemporal Convolutions for Action Recognition） ![Paper][venue-cvpr]](https://arxiv.org/abs/1711.11248) [![Star](https://img.shields.io/github/stars/facebookresearch/VMZ.svg?style=social&label=Star)](https://github.com/facebookresearch/VMZ) <!-- 11-17 -->
- [**时序分段网络：探索深度动作识别的良好实践**（Temporal Segment Networks: Towards Good Practices for Deep Action Recognition） ![Paper][venue-eccv]](https://arxiv.org/abs/1608.00859) [![Star](https://img.shields.io/github/stars/yjxiong/temporal-segment-networks.svg?style=social&label=Star)](https://github.com/yjxiong/temporal-segment-networks) <!-- 08-16 -->
- [**ActivityNet：面向人类活动理解的大规模视频基准**（ActivityNet: A large-scale video benchmark for human activity understanding） ![Paper][venue-cvpr]](https://doi.org/10.1109/CVPR.2015.7298698) <!-- 15 -->
- [**每一刻都重要：复杂视频中动作的密集详细标注**（Every Moment Counts: Dense Detailed Labeling of Actions in Complex Videos） ![Paper][venue-ijcv]](https://arxiv.org/abs/1507.05738) <!-- 07-15 -->
- [**用于视频动作识别的双流卷积网络**（Two-Stream Convolutional Networks for Action Recognition in Videos） ![Paper][venue-neurips]](https://arxiv.org/abs/1406.2199) <!-- 06-14 -->

<a name="sec-6-3-5"></a>

#### 6.3.5. 建图与 SLAM

<p align="center">
  <img src="assets/figures/fig-6-20.jpg" width="82%" alt="图 6.20 — SLAM 模块数据流">
</p>
<p align="center"><sub><b>图 6.20.</b> SLAM 模块间的数据流。传感器观测结果输入里程计和地点识别模块，里程计约束和经过验证的重访约束则用于后端优化。</sub></p>

**2025**

- [**CU-Multi：多机器人数据关联数据集**（CU-Multi: A Dataset for Multi-Robot Data Association） ![Paper][venue-arxiv]](https://arxiv.org/abs/2505.17576) <!-- 05-25 -->
- [**AirSwarm：利用 COTS 无人机实现高性价比的多 UAV 研究**（AirSwarm: Enabling Cost-Effective Multi-UAV Research with COTS drones） ![Paper][venue-iros]](https://arxiv.org/abs/2503.06890) [![Star](https://img.shields.io/github/stars/vvEverett/tello_ros.svg?style=social&label=Star)](https://github.com/vvEverett/tello_ros) <!-- 03-25 -->
- [**KISS-SLAM：简单、鲁棒且精确的 3D 激光雷达 SLAM 系统，具有增强的泛化能力**（KISS-SLAM: A Simple, Robust, and Accurate 3D LiDAR SLAM System With Enhanced Generalization Capabilities） ![Paper][venue-iros]](https://arxiv.org/abs/2503.12660) <!-- 03-25 -->

**2024**

- [**MASt3R-SLAM：具有 3D 重建先验的实时稠密 SLAM**（MASt3R-SLAM: Real-Time Dense SLAM with 3D Reconstruction Priors） ![Paper][venue-cvpr]](https://arxiv.org/abs/2412.12392) [![Star](https://img.shields.io/github/stars/rmurai0610/MASt3R-SLAM.svg?style=social&label=Star)](https://github.com/rmurai0610/MASt3R-SLAM) <!-- 12-24 -->
- [**借助 MASt3R 在 3D 空间中建立图像匹配的几何依据**（Grounding Image Matching in 3D with MASt3R） ![Paper][venue-eccv]](https://arxiv.org/abs/2406.09756) [![Star](https://img.shields.io/github/stars/naver/mast3r.svg?style=social&label=Star)](https://github.com/naver/mast3r) <!-- 06-24 -->

**2023**

- [**DUSt3R：让几何 3D 视觉变得简单**（DUSt3R: Geometric 3D Vision Made Easy） ![Paper][venue-cvpr]](https://arxiv.org/abs/2312.14132) [![Star](https://img.shields.io/github/stars/naver/dust3r.svg?style=social&label=Star)](https://github.com/naver/dust3r) <!-- 12-23 -->
- [**SplaTAM：面向稠密 RGB-D SLAM 的 3D 高斯溅射、跟踪与建图**（SplaTAM: Splat, Track & Map 3D Gaussians for Dense RGB-D SLAM） ![Paper][venue-cvpr]](https://arxiv.org/abs/2312.02126) [![Star](https://img.shields.io/github/stars/spla-tam/SplaTAM.svg?style=social&label=Star)](https://github.com/spla-tam/SplaTAM) <!-- 12-23 -->

**2021**

- [**NICE-SLAM：面向 SLAM 的神经隐式可扩展编码**（NICE-SLAM: Neural Implicit Scalable Encoding for SLAM） ![Paper][venue-cvpr]](https://arxiv.org/abs/2112.12130) [![Star](https://img.shields.io/github/stars/cvg/nice-slam.svg?style=social&label=Star)](https://github.com/cvg/nice-slam) <!-- 12-21 -->

**2020 年以前**

- [**SuperGlue：利用图神经网络学习特征匹配**（SuperGlue: Learning Feature Matching With Graph Neural Networks） ![Paper][venue-cvpr]](https://arxiv.org/abs/1911.11763) [![Star](https://img.shields.io/github/stars/magicleap/SuperGluePretrainedNetwork.svg?style=social&label=Star)](https://github.com/magicleap/SuperGluePretrainedNetwork) <!-- 11-19 -->
- [**SuperPoint：自监督兴趣点检测与描述**（SuperPoint: Self-Supervised Interest Point Detection and Description） ![Paper][venue-cvprw]](https://arxiv.org/abs/1712.07629) [![Star](https://img.shields.io/github/stars/magicleap/SuperPointPretrainedNetwork.svg?style=social&label=Star)](https://github.com/magicleap/SuperPointPretrainedNetwork) <!-- 12-17 -->

<a name="sec-6-4"></a>

### 6.4. 时空感知

<a name="sec-6-4-1"></a>

#### 6.4.1. 场景流估计

<p align="center">
  <img src="assets/figures/fig-6-21.jpg" width="72%" alt="图 6.21 — 基于图像与视频的场景流">
</p>
<p align="center"><sub><b>图 6.21.</b> 基于图像与视频的场景流。顶行：观测设定与监督信号。</sub></p>

**2023**

- [**用于实时动态场景渲染的 4D 高斯溅射**（4D Gaussian Splatting for Real-Time Dynamic Scene Rendering） ![Paper][venue-cvpr]](https://arxiv.org/abs/2310.08528) [![Star](https://img.shields.io/github/stars/hustvl/4DGaussians.svg?style=social&label=Star)](https://github.com/hustvl/4DGaussians) <!-- 10-23 -->
- [**DINOv2：在无监督条件下学习鲁棒的视觉特征**（DINOv2: Learning Robust Visual Features without Supervision） ![Paper][venue-tmlr]](https://arxiv.org/abs/2304.07193) [![Star](https://img.shields.io/github/stars/facebookresearch/dinov2.svg?style=social&label=Star)](https://github.com/facebookresearch/dinov2) <!-- 04-23 -->

**2020**

- [**RAFT-3D：使用刚体运动嵌入的场景流**（RAFT-3D: Scene Flow Using Rigid-Motion Embeddings） ![Paper][venue-cvpr]](https://arxiv.org/abs/2012.00726) [![Star](https://img.shields.io/github/stars/princeton-vl/RAFT-3D.svg?style=social&label=Star)](https://github.com/princeton-vl/RAFT-3D) <!-- 12-20 -->
- [**D-NeRF：用于动态场景的神经辐射场**（D-NeRF: Neural Radiance Fields for Dynamic Scenes） ![Paper][venue-cvpr]](https://arxiv.org/abs/2011.13961) <!-- 11-20 -->
- [**Nerfies：可变形神经辐射场**（Nerfies: Deformable Neural Radiance Fields） ![Paper][venue-iccv]](https://arxiv.org/abs/2011.12948) [![Star](https://img.shields.io/github/stars/google/nerfies.svg?style=social&label=Star)](https://github.com/google/nerfies) <!-- 11-20 -->
- [**用于动态场景时空视图合成的神经场景流场**（Neural Scene Flow Fields for Space-Time View Synthesis of Dynamic Scenes） ![Paper][venue-cvpr]](https://arxiv.org/abs/2011.13084) <!-- 11-20 -->

**2020 年以前**

- [**SENSE：用于场景流估计的共享编码器网络**（SENSE: A Shared Encoder Network for Scene-Flow Estimation） ![Paper][venue-iccv]](https://arxiv.org/abs/1910.12361) [![Star](https://img.shields.io/github/stars/NVlabs/SENSE.svg?style=social&label=Star)](https://github.com/NVlabs/SENSE) <!-- 10-19 -->
- [**基于分段刚体场景模型的 3D 场景流估计**（3D Scene Flow Estimation with a Piecewise Rigid Scene Model） ![Paper][venue-ijcv]](https://doi.org/10.1007/s11263-015-0806-0) <!-- 15 -->

<a name="sec-6-4-2"></a>

#### 6.4.2. 目标跟踪

<p align="center">
  <img src="assets/figures/fig-6-22.jpg" width="72%" alt="图 6.22 — 目标跟踪子任务：（a）从初始边界框开始的单目标跟踪（SOT），（b）保持边界框对应目标身份一致的多目标跟踪（MOT），（c）使用逐帧掩码的多目标跟踪与分割（MOTS），（d）基于激光雷达（LiDAR）或相机输入跟踪有向边界框的 3D 多目标跟踪（3D-MOT），（e）位姿与地标跟踪，以及（f）为不可数背景区域（stuff）标注语义类别、为可数物体（things）保留持久实例 ID 的全景跟踪。">
</p>
<p align="center"><sub><b>图 6.22.</b> 目标跟踪子任务：（a）从初始边界框开始的单目标跟踪（SOT），（b）保持边界框对应目标身份一致的多目标跟踪（MOT），（c）使用逐帧掩码的多目标跟踪与分割（MOTS），（d）基于激光雷达（LiDAR）或相机输入跟踪有向边界框的 3D 多目标跟踪（3D-MOT），（e）位姿与地标跟踪，以及（f）为不可数背景区域（stuff）标注语义类别、为可数物体（things）保留持久实例 ID 的全景跟踪。</sub></p>

**2025**

- [**UASTrack：单目标跟踪中模态定制的统一自适应选择框架**（UASTrack: A Unified Adaptive Selection Framework with Modality-Customization in Single Object Tracking） ![Paper][venue-arxiv]](https://arxiv.org/abs/2502.18220) <!-- 02-25 -->

**2024**

- [**SAM 2：在图像和视频中分割一切**（SAM 2: Segment Anything in Images and Videos） ![Paper][venue-iclr]](https://arxiv.org/abs/2408.00714) [![Star](https://img.shields.io/github/stars/facebookresearch/sam2.svg?style=social&label=Star)](https://github.com/facebookresearch/sam2) <!-- 08-24 -->
- [**LaMOT：语言引导的多目标跟踪**（LaMOT: Language-Guided Multi-Object Tracking） ![Paper][venue-icra]](https://arxiv.org/abs/2406.08324) [![Star](https://img.shields.io/github/stars/Nathan-Li123/LaMOT.svg?style=social&label=Star)](https://github.com/Nathan-Li123/LaMOT) <!-- 06-24 -->
- [**OneTracker：利用基础模型与高效微调统一视觉目标跟踪**（OneTracker: Unifying Visual Object Tracking with Foundation Models and Efficient Tuning） ![Paper][venue-cvpr]](https://arxiv.org/abs/2403.09634) <!-- 03-24 -->
- [**UniVS：以提示为查询的统一通用视频分割**（UniVS: Unified and Universal Video Segmentation with Prompts as Queries） ![Paper][venue-cvpr]](https://arxiv.org/abs/2402.18115) [![Star](https://img.shields.io/github/stars/MinghanLi/UniVS.svg?style=social&label=Star)](https://github.com/MinghanLi/UniVS) <!-- 02-24 -->

**2023**

- [**单模型与任意模态的视频目标跟踪**（Single-Model and Any-Modality for Video Object Tracking） ![Paper][venue-cvpr]](https://arxiv.org/abs/2311.15851) [![Star](https://img.shields.io/github/stars/Zongwei97/UnTrack.svg?style=social&label=Star)](https://github.com/Zongwei97/UnTrack) <!-- 11-23 -->
- [**分割一切**（Segment Anything） ![Paper][venue-iccv]](https://arxiv.org/abs/2304.02643) [![Star](https://img.shields.io/github/stars/facebookresearch/segment-anything.svg?style=social&label=Star)](https://github.com/facebookresearch/segment-anything) <!-- 04-23 -->

**2022**

- [**视频目标分割层次传播中的特征解耦**（Decoupling Features in Hierarchical Propagation for Video Object Segmentation） ![Paper][venue-neurips]](https://arxiv.org/abs/2210.09782) [![Star](https://img.shields.io/github/stars/z-x-yang/AOT.svg?style=social&label=Star)](https://github.com/z-x-yang/AOT) <!-- 10-22 -->
- [**迈向目标跟踪的大统一**（Towards Grand Unification of Object Tracking） ![Paper][venue-eccv]](https://arxiv.org/abs/2207.07078) [![Star](https://img.shields.io/github/stars/MasterBin-IIAU/Unicorn.svg?style=social&label=Star)](https://github.com/MasterBin-IIAU/Unicorn) <!-- 07-22 -->
- [**XMem：基于 Atkinson-Shiffrin 记忆模型的长期视频目标分割**（XMem: Long-Term Video Object Segmentation with an Atkinson-Shiffrin Memory Model） ![Paper][venue-eccv]](https://arxiv.org/abs/2207.07115) [![Star](https://img.shields.io/github/stars/hkchengrex/XMem.svg?style=social&label=Star)](https://github.com/hkchengrex/XMem) <!-- 07-22 -->
- [**面向跟踪的联合特征学习与关系建模：单流框架**（Joint Feature Learning and Relation Modeling for Tracking: A One-Stream Framework） ![Paper][venue-eccv]](https://arxiv.org/abs/2203.11991) [![Star](https://img.shields.io/github/stars/botaoye/OSTrack.svg?style=social&label=Star)](https://github.com/botaoye/OSTrack) <!-- 03-22 -->
- [**用于目标跟踪的统一 Transformer 跟踪器**（Unified Transformer Tracker for Object Tracking） ![Paper][venue-cvpr]](https://arxiv.org/abs/2203.15175) [![Star](https://img.shields.io/github/stars/Flowerfan/Trackron.svg?style=social&label=Star)](https://github.com/Flowerfan/Trackron) <!-- 03-22 -->

**2021**

- [**FairMOT：论多目标跟踪中检测与重识别的公平性**（FairMOT: On the Fairness of Detection and Re-identification in Multiple Object Tracking） ![Paper][venue-ijcv]](https://doi.org/10.1007/s11263-021-01513-4) [![Star](https://img.shields.io/github/stars/ifzhang/FairMOT.svg?style=social&label=Star)](https://github.com/ifzhang/FairMOT) <!-- 21 -->
- [**DanceTrack：外观一致、运动多样的多目标跟踪**（DanceTrack: Multi-Object Tracking in Uniform Appearance and Diverse Motion） ![Paper][venue-cvpr]](https://arxiv.org/abs/2111.14690) [![Star](https://img.shields.io/github/stars/DanceTrack/DanceTrack.svg?style=social&label=Star)](https://github.com/DanceTrack/DanceTrack) <!-- 11-21 -->
- [**ByteTrack：通过关联每个检测框进行多目标跟踪**（ByteTrack: Multi-object Tracking by Associating Every Detection Box） ![Paper][venue-eccv]](https://arxiv.org/abs/2110.06864) [![Star](https://img.shields.io/github/stars/FoundationVision/ByteTrack.svg?style=social&label=Star)](https://github.com/FoundationVision/ByteTrack) <!-- 10-21 -->
- [**不同的跟踪任务是否需要不同的外观模型？**（Do Different Tracking Tasks Require Different Appearance Models?） ![Paper][venue-neurips]](https://arxiv.org/abs/2107.02156) [![Star](https://img.shields.io/github/stars/Zhongdao/UniTrack.svg?style=social&label=Star)](https://github.com/Zhongdao/UniTrack) <!-- 07-21 -->
- [**MOTR：基于 Transformer 的端到端多目标跟踪**（MOTR: End-to-End Multiple-Object Tracking with Transformer） ![Paper][venue-eccv]](https://arxiv.org/abs/2105.03247) [![Star](https://img.shields.io/github/stars/megvii-research/MOTR.svg?style=social&label=Star)](https://github.com/megvii-research/MOTR) <!-- 05-21 -->
- [**学习用于视觉跟踪的时空 Transformer**（Learning Spatio-Temporal Transformer for Visual Tracking） ![Paper][venue-iccv]](https://arxiv.org/abs/2103.17154) [![Star](https://img.shields.io/github/stars/researchmm/Stark.svg?style=social&label=Star)](https://github.com/researchmm/Stark) <!-- 03-21 -->
- [**迈向更灵活、更准确的自然语言目标跟踪：算法与基准**（Towards More Flexible and Accurate Object Tracking With Natural Language: Algorithms and Benchmark） ![Paper][venue-cvpr]](https://arxiv.org/abs/2103.16746) [![Star](https://img.shields.io/github/stars/wangxiao5791509/TNL2K_evaluation_toolkit.svg?style=social&label=Star)](https://github.com/wangxiao5791509/TNL2K_evaluation_toolkit) <!-- 03-21 -->
- [**Transformer 跟踪**（Transformer Tracking） ![Paper][venue-cvpr]](https://arxiv.org/abs/2103.15436) [![Star](https://img.shields.io/github/stars/chenxin-dlut/TransT.svg?style=social&label=Star)](https://github.com/chenxin-dlut/TransT) <!-- 03-21 -->
- [**TrackFormer：基于 Transformer 的多目标跟踪**（TrackFormer: Multi-Object Tracking with Transformers） ![Paper][venue-cvpr]](https://arxiv.org/abs/2101.02702) [![Star](https://img.shields.io/github/stars/timmeinhardt/trackformer.svg?style=social&label=Star)](https://github.com/timmeinhardt/trackformer) <!-- 01-21 -->

**2020**

- [**基于中心的 3D 目标检测与跟踪**（Center-Based 3D Object Detection and Tracking） ![Paper][venue-cvpr]](https://arxiv.org/abs/2006.11275) [![Star](https://img.shields.io/github/stars/tianweiy/CenterPoint.svg?style=social&label=Star)](https://github.com/tianweiy/CenterPoint) <!-- 06-20 -->
- [**RoboTHOR：开放的仿真到现实具身智能平台**（RoboTHOR: An Open Simulation-to-Real Embodied AI Platform） ![Paper][venue-cvpr]](https://arxiv.org/abs/2004.06799) [![Star](https://img.shields.io/github/stars/allenai/ai2thor.svg?style=social&label=Star)](https://github.com/allenai/ai2thor) <!-- 04-20 -->
- [**将目标作为点进行跟踪**（Tracking Objects as Points） ![Paper][venue-eccv]](https://arxiv.org/abs/2004.01177) [![Star](https://img.shields.io/github/stars/xingyizhou/CenterTrack.svg?style=social&label=Star)](https://github.com/xingyizhou/CenterTrack) <!-- 04-20 -->

**2020 年以前**

- [**自动驾驶感知中的可扩展性：Waymo 开放数据集**（Scalability in Perception for Autonomous Driving: Waymo Open Dataset） ![Paper][venue-cvpr]](https://arxiv.org/abs/1912.04838) <!-- 12-19 -->
- [**学习用于跟踪的判别模型预测**（Learning Discriminative Model Prediction for Tracking） ![Paper][venue-iccv]](https://arxiv.org/abs/1904.07220) [![Star](https://img.shields.io/github/stars/visionml/pytracking.svg?style=social&label=Star)](https://github.com/visionml/pytracking) <!-- 04-19 -->
- [**LaSOT：大规模单目标跟踪的高质量基准**（LaSOT: A High-Quality Benchmark for Large-Scale Single Object Tracking） ![Paper][venue-cvpr]](https://arxiv.org/abs/1809.07845) <!-- 09-18 -->

<a name="sec-6-4-3"></a>

#### 6.4.3. 时序定位

<p align="center">
  <img src="assets/figures/fig-6-25.jpg" width="72%" alt="图 6.25 — 时序定位的六种设定">
</p>
<p align="center"><sub><b>图 6.25.</b> 时序定位的六种设定。第一行（TAL）展示（a）离线检测 <i>K</i> 类动作，（b）在线检测动作起始时刻，（c）利用视频级标签进行弱监督训练。</sub></p>

**2024**

- [**TE-TAD：通过时间对齐坐标表达迈向全端到端时序动作检测**（TE-TAD: Towards Full End-to-End Temporal Action Detection via Time-Aligned Coordinate Expression） ![Paper][venue-cvpr]](https://arxiv.org/abs/2404.02405) [![Star](https://img.shields.io/github/stars/Dotori-HJ/TE-TAD.svg?style=social&label=Star)](https://github.com/Dotori-HJ/TE-TAD) <!-- 04-24 -->
- [**测试时零样本时序动作定位**（Test-Time Zero-Shot Temporal Action Localization） ![Paper][venue-cvpr]](https://arxiv.org/abs/2404.05426) [![Star](https://img.shields.io/github/stars/benedettaliberatori/T3AL.svg?style=social&label=Star)](https://github.com/benedettaliberatori/T3AL) <!-- 04-24 -->

**2023**

- [**TriDet：基于相对边界建模的时序动作检测**（TriDet: Temporal Action Detection with Relative Boundary Modeling） ![Paper][venue-cvpr]](https://arxiv.org/abs/2303.07347) [![Star](https://img.shields.io/github/stars/dingfengshi/TriDet.svg?style=social&label=Star)](https://github.com/dingfengshi/TriDet) <!-- 03-23 -->
- [**VideoMAE V2：通过双重掩码扩展视频掩码自编码器**（VideoMAE V2: Scaling Video Masked Autoencoders with Dual Masking） ![Paper][venue-cvpr]](https://arxiv.org/abs/2303.16727) [![Star](https://img.shields.io/github/stars/OpenGVLab/VideoMAEv2.svg?style=social&label=Star)](https://github.com/OpenGVLab/VideoMAEv2) <!-- 03-23 -->

**2022**

- [**AxIoU：具有公理依据的视频片段检索评价指标**（AxIoU: An Axiomatically Justified Measure for Video Moment Retrieval） ![Paper][venue-cvpr]](https://arxiv.org/abs/2203.16062) <!-- 03-22 -->
- [**VideoMAE：掩码自编码器是用于自监督视频预训练的数据高效学习器**（VideoMAE: Masked Autoencoders are Data-Efficient Learners for Self-Supervised Video Pre-Training） ![Paper][venue-neurips]](https://arxiv.org/abs/2203.12602) [![Star](https://img.shields.io/github/stars/MCG-NJU/VideoMAE.svg?style=social&label=Star)](https://github.com/MCG-NJU/VideoMAE) <!-- 03-22 -->

**2021**

- [**QVHighlights：通过自然语言查询检测视频片段与精彩片段**（QVHighlights: Detecting Moments and Highlights in Videos via Natural Language Queries） ![Paper][venue-neurips]](https://arxiv.org/abs/2107.09609) [![Star](https://img.shields.io/github/stars/jayleicn/moment_detr.svg?style=social&label=Star)](https://github.com/jayleicn/moment_detr) <!-- 07-21 -->

**2020**

- [**TVR：面向视频与字幕片段检索的大规模数据集**（TVR: A Large-Scale Dataset for Video-Subtitle Moment Retrieval） ![Paper][venue-eccv]](https://arxiv.org/abs/2001.09099) [![Star](https://img.shields.io/github/stars/jayleicn/TVCaption.svg?style=social&label=Star)](https://github.com/jayleicn/TVCaption) <!-- 01-20 -->

**2020 年以前**

- [**使用自然语言定位视频片段**（Localizing Moments in Video with Natural Language） ![Paper][venue-iccv]](https://arxiv.org/abs/1708.01641) <!-- 08-17 -->
- [**TALL：通过语言查询的时序活动定位**（TALL: Temporal Activity Localization via Language Query） ![Paper][venue-iccv]](https://arxiv.org/abs/1705.02101) [![Star](https://img.shields.io/github/stars/jiyanggao/TALL.svg?style=social&label=Star)](https://github.com/jiyanggao/TALL) <!-- 05-17 -->

<a name="sec-6-5"></a>

### 6.5. 多模态空间感知

<a name="sec-6-5-1"></a>

#### 6.5.1. 视听空间定位

<p align="center">
  <img src="assets/figures/fig-6-26.jpg" width="72%" alt="图 6.26 — 音视频空间定位">
</p>
<p align="center"><sub><b>图 6.26.</b> 视听空间定位。上图展示（i）VSSL、（ii）ASD、（iii）AV-SELD、（iv）2.5D 定位与（v）3D 定位与跟踪的任务输出。</sub></p>

**2023**

- [**STARSS23：真实场景空间录音的音视频数据集，附带声事件的时空标注**（STARSS23: An Audio-Visual Dataset of Spatial Recordings of Real Scenes with Spatiotemporal Annotations of Sound Events） ![Paper][venue-neurips]](https://arxiv.org/abs/2306.09126) [![Star](https://img.shields.io/github/stars/sony/audio-visual-seld-dcase2023.svg?style=social&label=Star)](https://github.com/sony/audio-visual-seld-dcase2023) <!-- 06-23 -->

**2022**

- [**深入审视弱监督音视频声源定位**（A Closer Look at Weakly-Supervised Audio-Visual Source Localization） ![Paper][venue-neurips]](https://arxiv.org/abs/2209.09634) [![Star](https://img.shields.io/github/stars/stoneMo/SLAVC.svg?style=social&label=Star)](https://github.com/stoneMo/SLAVC) <!-- 08-22 -->

**2021**

- [**有人在说话吗？探索用于视听活跃说话人检测的长期时序特征**（Is Someone Speaking?: Exploring Long-term Temporal Features for Audio-visual Active Speaker Detection） ![Paper][venue-acmmm]](https://arxiv.org/abs/2107.06592) [![Star](https://img.shields.io/github/stars/TaoRuijie/TalkNet-ASD.svg?style=social&label=Star)](https://github.com/TaoRuijie/TalkNet-ASD) <!-- 07-21 -->
- [**如何为自然场景中的视听活跃说话人检测设计三阶段架构**（How to Design a Three-Stage Architecture for Audio-Visual Active Speaker Detection in the Wild） ![Paper][venue-iccv]](https://arxiv.org/abs/2106.03932) [![Star](https://img.shields.io/github/stars/okankop/ASDNet.svg?style=social&label=Star)](https://github.com/okankop/ASDNet) <!-- 06-21 -->
- [**用更具挑战性的方法定位画面中的声源**（Localizing Visual Sounds the Hard Way） ![Paper][venue-cvpr]](https://arxiv.org/abs/2104.02691) <!-- 04-21 -->

**2020**

- [**SoundSpaces：3D 环境中的音视频导航**（SoundSpaces: Audio-Visual Navigation in 3D Environments） ![Paper][venue-eccv]](https://doi.org/10.1007/978-3-030-58539-6_2) [![Star](https://img.shields.io/github/stars/facebookresearch/sound-spaces.svg?style=social&label=Star)](https://github.com/facebookresearch/sound-spaces) <!-- 20 -->
- [**从粗到细的多声源定位**（Multiple Sound Sources Localization from Coarse to Fine） ![Paper][venue-eccv]](https://arxiv.org/abs/2007.06355) [![Star](https://img.shields.io/github/stars/shvdiwnkozbw/Multi-Source-Sound-Localization.svg?style=social&label=Star)](https://github.com/shvdiwnkozbw/Multi-Source-Sound-Localization) <!-- 07-20 -->
- [**VisualEchoes：通过回声定位进行空间图像表征学习**（VisualEchoes: Spatial Image Representation Learning Through Echolocation） ![Paper][venue-eccv]](https://arxiv.org/abs/2005.01616) <!-- 05-20 -->

<a name="sec-6-5-2"></a>

#### 6.5.2. 视觉语言定位

<p align="center">
  <img src="assets/figures/fig-6-27.jpg" width="82%" alt="图 6.27 — 视觉与语言定位任务的不同形式：（i）REC / RES，（ii）具有零个、一个或多个目标的广义 REC / RES，（iii）推理定位，（iv）视频指代与推理定位，（v）3D 与具身定位。">
</p>
<p align="center"><sub><b>图 6.27.</b> 视觉与语言定位任务的不同形式：（i）REC / RES，（ii）具有零个、一个或多个目标的广义 REC / RES，（iii）推理定位，（iv）视频指代与推理定位，（v）3D 与具身定位。</sub></p>

**2026**

- [**图像生成器是通用视觉学习器**（Image Generators are Generalist Vision Learners） ![Paper][venue-arxiv]](https://arxiv.org/abs/2604.20329) <!-- 04-26 -->
- [**Moondream Segmentation：从文字到掩码**（Moondream Segmentation: From Words to Masks） ![Paper][venue-arxiv]](https://arxiv.org/abs/2604.02593) <!-- 04-26 -->
- [**3D-DRES：详细 3D 指称表达分割**（3D-DRES: Detailed 3D Referring Expression Segmentation） ![Paper][venue-aaai]](https://arxiv.org/abs/2603.02896) <!-- 03-26 -->
- [**Ref-Adv：探索 MLLM 在指称表达任务中的视觉推理**（Ref-Adv: Exploring MLLM Visual Reasoning in Referring Expression Tasks） ![Paper][venue-iclr]](https://arxiv.org/abs/2602.23898) [![Star](https://img.shields.io/github/stars/dddraxxx/Ref-Adv.svg?style=social&label=Star)](https://github.com/dddraxxx/Ref-Adv) <!-- 02-26 -->

**2025**

- [**解耦运动表达的视频分割**（Decoupled Motion Expression Video Segmentation） ![Paper][venue-cvpr]](https://openaccess.thecvf.com/content/CVPR2025/html/Fang_Decoupled_Motion_Expression_Video_Segmentation_CVPR_2025_paper.html) <!-- 25 -->
- [**使用视觉-语言提示指称任意分割掩码组**（Refer to Any Segmentation Mask Group with Vision-Language Prompts） ![Paper][venue-iccv]](https://doi.org/10.1109/ICCV51701.2025.02029) <!-- 25 -->
- [**GroundingME：通过多维评估揭示 MLLM 的视觉定位差距**（GroundingME: Exposing the Visual Grounding Gap in MLLMs through Multi-Dimensional Evaluation） ![Paper][venue-cvpr]](https://arxiv.org/abs/2512.17495) [![Star](https://img.shields.io/github/stars/lirang04/GroundingME.svg?style=social&label=Star)](https://github.com/lirang04/GroundingME) <!-- 12-25 -->
- [**SAM 3：以概念分割一切**（SAM 3: Segment Anything with Concepts） ![Paper][venue-iclr]](https://arxiv.org/abs/2511.16719) [![Star](https://img.shields.io/github/stars/facebookresearch/sam3.svg?style=social&label=Star)](https://github.com/facebookresearch/sam3) <!-- 11-25 -->
- [**Dr.V：通过细粒度时空定位诊断视频幻觉的层次化感知-时序-认知框架**（Dr.V : A Hierarchical Perception-Temporal-Cognition Framework to Diagnose Video Hallucination by Fine-Grained Spatial-Temporal Grounding） ![Paper][venue-ijcv]](https://arxiv.org/abs/2509.11866) [![Star](https://img.shields.io/github/stars/Eurekaleo/Dr.V.svg?style=social&label=Star)](https://github.com/Eurekaleo/Dr.V) <!-- 09-25 -->
- [**DeepEyes：通过强化学习激励“以图像思考”**（DeepEyes: Incentivizing "Thinking with Images" via Reinforcement Learning） ![Paper][venue-iclr]](https://arxiv.org/abs/2505.14362) [![Star](https://img.shields.io/github/stars/Visual-Agent/DeepEyes.svg?style=social&label=Star)](https://github.com/Visual-Agent/DeepEyes) <!-- 05-25 -->
- [**Seed1.5-VL 技术报告**（Seed1.5-VL Technical Report） ![Paper][venue-arxiv]](https://arxiv.org/abs/2505.07062) [![Star](https://img.shields.io/github/stars/ByteDance-Seed/Seed1.5-VL.svg?style=social&label=Star)](https://github.com/ByteDance-Seed/Seed1.5-VL) <!-- 05-25 -->
- [**InternVL3：探索开源多模态模型的先进训练与测试时方法**（InternVL3: Exploring Advanced Training and Test-Time Recipes for Open-Source Multimodal Models） ![Paper][venue-arxiv]](https://arxiv.org/abs/2504.10479) [![Star](https://img.shields.io/github/stars/OpenGVLab/InternVL.svg?style=social&label=Star)](https://github.com/OpenGVLab/InternVL) <!-- 04-25 -->
- [**MMR：面向多目标与多粒度推理分割的大规模基准数据集**（MMR: A Large-scale Benchmark Dataset for Multi-target and Multi-granularity Reasoning Segmentation） ![Paper][venue-iclr]](https://arxiv.org/abs/2503.13881) [![Star](https://img.shields.io/github/stars/jdg900/MMR.svg?style=social&label=Star)](https://github.com/jdg900/MMR) <!-- 03-25 -->
- [**SegAgent：通过模仿人类标注者轨迹探索 MLLM 的像素理解能力**（SegAgent: Exploring Pixel Understanding Capabilities in MLLMs by Imitating Human Annotator Trajectories） ![Paper][venue-cvpr]](https://arxiv.org/abs/2503.08625) [![Star](https://img.shields.io/github/stars/aim-uofa/SegAgent.svg?style=social&label=Star)](https://github.com/aim-uofa/SegAgent) <!-- 03-25 -->
- [**Qwen2.5-VL 技术报告**（Qwen2.5-VL Technical Report） ![Paper][venue-arxiv]](https://arxiv.org/abs/2502.13923) [![Star](https://img.shields.io/github/stars/QwenLM/Qwen3-VL.svg?style=social&label=Star)](https://github.com/QwenLM/Qwen3-VL) <!-- 02-25 -->
- [**Sa2VA：将 SAM2 与 MLLM 结合，实现图像和视频的稠密定位理解**（Sa2VA: Marrying SAM2 with MLLM for Dense Grounded Understanding of Images and Videos） ![Paper][venue-tpami]](https://arxiv.org/abs/2501.04001) [![Star](https://img.shields.io/github/stars/bytedance/Sa2VA.svg?style=social&label=Star)](https://github.com/bytedance/Sa2VA) <!-- 01-25 -->

**2024**

- [**通过模型、数据和测试时扩展拓展开源多模态模型的性能边界**（Expanding Performance Boundaries of Open-Source Multimodal Models with Model, Data, and Test-Time Scaling） ![Paper][venue-arxiv]](https://arxiv.org/abs/2412.05271) [![Star](https://img.shields.io/github/stars/OpenGVLab/InternVL.svg?style=social&label=Star)](https://github.com/OpenGVLab/InternVL) <!-- 12-24 -->
- [**ReferevErything：迈向对视频中一切可用语言描述的事物进行分割**（ReferevErything: Towards Segmenting Everything we can Speak of in Videos） ![Paper][venue-iccv]](https://arxiv.org/abs/2410.23287) <!-- 10-24 -->
- [**VISA：通过大语言模型进行推理的视频目标分割**（VISA: Reasoning Video Object Segmentation via Large Language Models） ![Paper][venue-eccv]](https://arxiv.org/abs/2407.11325) [![Star](https://img.shields.io/github/stars/cilinyan/VISA.svg?style=social&label=Star)](https://github.com/cilinyan/VISA) <!-- 07-24 -->
- [**大模型时代的指称表达理解评估再审视**（Revisiting Referring Expression Comprehension Evaluation in the Era of Large Multimodal Models） ![Paper][venue-cvprw]](https://arxiv.org/abs/2406.16866) [![Star](https://img.shields.io/github/stars/JierunChen/Ref-L4.svg?style=social&label=Star)](https://github.com/JierunChen/Ref-L4) <!-- 06-24 -->
- [**3D-VLA：3D 视觉-语言-动作生成式世界模型**（3D-VLA: A 3D Vision-Language-Action Generative World Model） ![Paper][venue-icml]](https://arxiv.org/abs/2403.09631) <!-- 03-24 -->
- [**Grounded SAM：组装开放世界模型以应对多样视觉任务**（Grounded SAM: Assembling Open-World Models for Diverse Visual Tasks） ![Paper][venue-arxiv]](https://arxiv.org/abs/2401.14159) [![Star](https://img.shields.io/github/stars/IDEA-Research/Grounded-Segment-Anything.svg?style=social&label=Star)](https://github.com/IDEA-Research/Grounded-Segment-Anything) <!-- 01-24 -->

**2023**

- [**Florence-2：推进面向多种视觉任务的统一表征**（Florence-2: Advancing a Unified Representation for a Variety of Vision Tasks） ![Paper][venue-cvpr]](https://arxiv.org/abs/2311.06242) [![Star](https://img.shields.io/github/stars/retkowsky/florence-2.svg?style=social&label=Star)](https://github.com/retkowsky/florence-2) <!-- 11-23 -->
- [**Ferret：以任意粒度指称并定位任意位置上的任何事物**（Ferret: Refer and Ground Anything Anywhere at Any Granularity） ![Paper][venue-iclr]](https://arxiv.org/abs/2310.07704) [![Star](https://img.shields.io/github/stars/apple-aiml-research/ml-ferret.svg?style=social&label=Star)](https://github.com/apple-aiml-research/ml-ferret) <!-- 10-23 -->
- [**LISA：通过大语言模型的推理分割**（LISA: Reasoning Segmentation via Large Language Model） ![Paper][venue-cvpr]](https://arxiv.org/abs/2308.00692) [![Star](https://img.shields.io/github/stars/JIA-Lab-research/LISA.svg?style=social&label=Star)](https://github.com/JIA-Lab-research/LISA) <!-- 08-23 -->
- [**超越一对一：重新思考指代表达图像分割**（Beyond One-to-One: Rethinking the Referring Image Segmentation） ![Paper][venue-iccv]](https://arxiv.org/abs/2308.13853) [![Star](https://img.shields.io/github/stars/toggle1995/RIS-DMMI.svg?style=social&label=Star)](https://github.com/toggle1995/RIS-DMMI) <!-- 08-23 -->
- [**GRES：广义指称表达分割**（GRES: Generalized Referring Expression Segmentation） ![Paper][venue-cvpr]](https://arxiv.org/abs/2306.00968) [![Star](https://img.shields.io/github/stars/henghuiding/ReLA.svg?style=social&label=Star)](https://github.com/henghuiding/ReLA) <!-- 06-23 -->
- [**Grounding DINO：将 DINO 与定位预训练结合用于开放集目标检测**（Grounding DINO: Marrying DINO with Grounded Pre-training for Open-Set Object Detection） ![Paper][venue-eccv]](https://arxiv.org/abs/2303.05499) [![Star](https://img.shields.io/github/stars/IDEA-Research/GroundingDINO.svg?style=social&label=Star)](https://github.com/IDEA-Research/GroundingDINO) <!-- 03-23 -->

<a name="sec-7"></a>

## 7. 空间推理

[阅读第 7 章](https://spatial-agi.github.io/read/chapter-7/) · [本章参考文献](bib/chapters/07.zh-CN.md) · [本章英文清单](README.md#sec-7)

<a name="sec-7-1"></a>

### 7.1. 基于规则的符号空间推理

<a name="sec-7-1-1"></a>

#### 7.1.1. 几何与代数推理

<p align="center">
  <img src="assets/figures/fig-7-1.jpg" width="82%" alt="图 7.1 — 几何与代数推理任务的抽象描述：（i）局部空间测量结果与系统模型通过（ii）由一组可复用的符号形式体系构成的核心，映射为（iii）可分析、可验证的空间输出。">
</p>
<p align="center"><sub><b>图 7.1.</b> 几何与代数推理任务的抽象描述：（i）局部空间测量结果与系统模型通过（ii）由一组可复用的符号形式体系构成的核心，映射为（iii）可分析、可验证的空间输出。</sub></p>

**2026**

- [**RichMap：均衡精度、效率与灵活性的可达性地图，服务于丰富机器人操作任务**（RichMap: A Reachability Map Balancing Precision, Efficiency, and Flexibility for Rich Robot Manipulation Tasks） ![Paper][venue-arxiv]](https://arxiv.org/abs/2604.06778) <!-- 04-26 -->

**2021**

- [**Habitat-Matterport 3D 数据集（HM3D）：面向具身智能的 1000 个大规模 3D 环境**（Habitat-Matterport 3D Dataset (HM3D): 1000 Large-scale 3D Environments for Embodied AI） ![Paper][venue-neurips]](https://arxiv.org/abs/2109.08238) [![Star](https://img.shields.io/github/stars/facebookresearch/habitat-matterport3d-dataset.svg?style=social&label=Star)](https://github.com/facebookresearch/habitat-matterport3d-dataset) <!-- 09-21 -->
- [**基于双四元数的逐传感器自运动在线外参标定**（Online Extrinsic Calibration Based on Per-Sensor Ego-Motion Using Dual Quaternions） ![Paper][venue-ra--l]](https://arxiv.org/abs/2101.11440) [![Star](https://img.shields.io/github/stars/uulm-mrm/excalibur.svg?style=social&label=Star)](https://github.com/uulm-mrm/excalibur) <!-- 01-21 -->

**2020**

- [**4Seasons：面向自动驾驶多天气 SLAM 的跨季节数据集**（4Seasons: A Cross-Season Dataset for Multi-Weather SLAM in Autonomous Driving） ![Paper][venue-gcpr]](https://arxiv.org/abs/2009.06364) <!-- 09-20 -->

**2020 年以前**

- [**评测环境条件变化下的六自由度（6DOF）室外视觉定位**（Benchmarking 6DOF Outdoor Visual Localization in Changing Conditions） ![Paper][venue-cvpr]](https://openaccess.thecvf.com/content_cvpr_2018/html/Sattler_Benchmarking_6DOF_Outdoor_CVPR_2018_paper.html) <!-- 18 -->
- [**机器人状态估计中的李理论简明入门**（A micro Lie theory for state estimation in robotics） ![Paper][venue-arxiv]](https://arxiv.org/abs/1812.01537) [![Star](https://img.shields.io/github/stars/artivis/manif.svg?style=social&label=Star)](https://github.com/artivis/manif) <!-- 12-18 -->
- [**现代机器人学：力学、规划与控制**（Modern Robotics: Mechanics, Planning, and Control） ![Paper][venue-book]](https://doi.org/10.1017/9781316661239) <!-- 17 -->
- [**用于多视图立体视觉的大规模数据**（Large-Scale Data for Multiple-View Stereopsis） ![Paper][venue-ijcv]](https://doi.org/10.1007/s11263-016-0902-9) <!-- 16 -->
- [**RGB-D SLAM 系统评估基准**（A benchmark for the evaluation of RGB-D SLAM systems） ![Paper][venue-iros]](https://doi.org/10.1109/IROS.2012.6385773) <!-- 12 -->
- [**概率机器人学**（Probabilistic Robotics） ![Paper][venue-book]](https://books.google.com/books?vid=ISBN9780262201629) <!-- 05 -->
- [**五点相对位姿问题的高效解法**（An Efficient Solution to the Five-Point Relative Pose Problem） ![Paper][venue-tpami]](https://doi.org/10.1109/TPAMI.2004.17) <!-- 04 -->
- [**使用双四元数的手眼标定**（Hand-Eye Calibration Using Dual Quaternions） ![Paper][venue-ijrr]](https://doi.org/10.1177/02783649922066213) <!-- 99 -->
- [**为八点算法辩护**（In Defense of the Eight-Point Algorithm） ![Paper][venue-tpami]](https://doi.org/10.1109/34.601246) <!-- 97 -->
- [**机械臂运动与力控制的统一方法：操作空间建模**（A unified approach for motion and force control of robot manipulators: The operational space formulation） ![Paper][venue-t--ro]](https://doi.org/10.1109/JRA.1987.1087068) <!-- 87 -->
- [**艺术画廊定理与算法**（Art Gallery Theorems and Algorithms） ![Paper][venue-book]](https://openalex.org/W2094658339) <!-- 87 -->
- [**机械臂控制中对奇异位形具有鲁棒性的逆运动学解**（Inverse Kinematic Solutions With Singularity Robustness for Robot Manipulator Control） ![Paper][venue-paper]](https://doi.org/10.1115/1.3143764) <!-- 86 -->
- [**使用四元数曲线制作旋转动画**（Animating rotation with quaternion curves） ![Paper][venue-siggraph]](https://doi.org/10.1145/325334.325242) <!-- 85 -->
- [**一种从两幅投影重建场景的计算机算法**（A computer algorithm for reconstructing a scene from two projections） ![Paper][venue-nature]](https://doi.org/10.1038/293133a0) <!-- 81 -->
- [**随机抽样一致：模型拟合范式及其在图像分析与自动制图中的应用**（Random Sample Consensus: A Paradigm for Model Fitting with Applications to Image Analysis and Automated Cartography） ![Paper][venue-cacm]](https://doi.org/10.1145/358669.358692) <!-- 81 -->

<a name="sec-7-1-2"></a>

#### 7.1.2. 物理推理

<p align="center">
  <img src="assets/figures/fig-7-2.jpg" width="82%" alt="图 7.2 — 机器人学中的物理感知空间推理：（a）由接触力与摩擦锥判断抓取稳定性，（b）准静态假设下的平面推动，以及（c）平衡与支撑约束下的堆叠稳定性。">
</p>
<p align="center"><sub><b>图 7.2.</b> 机器人学中的物理感知空间推理：（a）由接触力与摩擦锥判断抓取稳定性，（b）准静态假设下的平面推动，以及（c）平衡与支撑约束下的堆叠稳定性。</sub></p>

**2022**

- [**ComPhy：从视频中进行物体与事件的组合物理推理**（ComPhy: Compositional Physical Reasoning of Objects and Events from Videos） ![Paper][venue-iclr]](https://arxiv.org/abs/2205.01089) <!-- 05-22 -->

**2021**

- [**PlasticineLab：采用可微物理仿真的软体物体操作基准**（PlasticineLab: A Soft-Body Manipulation Benchmark with Differentiable Physics） ![Paper][venue-iclr]](https://arxiv.org/abs/2104.03311) [![Star](https://img.shields.io/github/stars/hzaskywalker/PlasticineLab.svg?style=social&label=Star)](https://github.com/hzaskywalker/PlasticineLab) <!-- 04-21 -->

**2020**

- [**PhyNet：用于预测装配过程中颗粒阻力的物理引导神经网络**（PhyNet: Physics Guided Neural Networks for Particle Drag Force Prediction in Assembly） ![Paper][venue-sdm]](https://doi.org/10.1137/1.9781611976236.63) <!-- 20 -->

**2020 年以前**

- [**CLEVRER：用于视频表征与推理的碰撞事件**（CLEVRER: Collision Events for Video Representation and Reasoning） ![Paper][venue-iclr]](https://arxiv.org/abs/1910.01442) <!-- 10-19 -->
- [**PHYRE：物理推理的新基准**（PHYRE: A New Benchmark for Physical Reasoning） ![Paper][venue-neurips]](https://arxiv.org/abs/1908.05656) [![Star](https://img.shields.io/github/stars/facebookresearch/phyre.svg?style=social&label=Star)](https://github.com/facebookresearch/phyre) <!-- 08-19 -->
- [**ShapeStacks：学习基于视觉的物理直觉，使物体堆叠能力泛化**（ShapeStacks: Learning Vision-Based Physical Intuition for Generalised Object Stacking） ![Paper][venue-eccv]](https://arxiv.org/abs/1804.08018) [![Star](https://img.shields.io/github/stars/ogroth/shapestacks.svg?style=social&label=Star)](https://github.com/ogroth/shapestacks) <!-- 04-18 -->
- [**IntPhys：基于视觉的直觉物理推理框架与评测基准**（IntPhys: A Framework and Benchmark for Visual Intuitive Physics Reasoning） ![Paper][venue-arxiv]](https://arxiv.org/abs/1803.07616) [![Star](https://img.shields.io/github/stars/rronan/IntPhys-Baselines.svg?style=social&label=Star)](https://github.com/rronan/IntPhys-Baselines) <!-- 03-18 -->
- [**MuJoCo：面向基于模型控制的物理引擎**（MuJoCo: A physics engine for model-based control） ![Paper][venue-iros]](https://doi.org/10.1109/IROS.2012.6386109) [![Star](https://img.shields.io/github/stars/google-deepmind/mujoco.svg?style=social&label=Star)](https://github.com/google-deepmind/mujoco) <!-- 12 -->

<a name="sec-7-1-3"></a>

#### 7.1.3. 拓扑推理与基于图的推理

<p align="center">
  <img src="assets/figures/fig-7-3.jpg" width="82%" alt="图 7.3 — 拓扑推理与基于图的推理任务的抽象描述：（i）自由空间、感知信息、起始状态与目标状态以及约束，经过（ii）图 G = (V, E, w) 的构建和图上搜索，转化为（iii）可直接用于决策的图结构结果，例如无碰撞路径、拓扑地图、协调一致的多智能体轨迹和覆盖规划。">
</p>
<p align="center"><sub><b>图 7.3.</b> 拓扑推理与基于图的推理任务的抽象描述：（i）自由空间、感知信息、起始状态与目标状态以及约束，经过（ii）图 <i>G</i> = (<i>V</i>, <i>E</i>, <i>w</i>) 的构建和图上搜索，转化为（iii）可直接用于决策的图结构结果，例如无碰撞路径、拓扑地图、协调一致的多智能体轨迹和覆盖规划。</sub></p>

**2023**

- [**通过控制障碍函数对具有不确定模型的机器人系统进行安全关键控制**（Safety‐critical control for robotic systems with uncertain model via control barrier function） ![Paper][venue-paper]](https://doi.org/10.1002/rnc.6585) <!-- 23 -->

**2021**

- [**基于一阶逻辑的神经符号强化学习**（Neuro-Symbolic Reinforcement Learning with First-Order Logic） ![Paper][venue-emnlp]](https://arxiv.org/abs/2110.10963) <!-- 10-21 -->

**2020**

- [**EECBS：多智能体路径规划的有界次优搜索**（EECBS: A Bounded-Suboptimal Search for Multi-Agent Path Finding） ![Paper][venue-aaai]](https://arxiv.org/abs/2010.01367) [![Star](https://img.shields.io/github/stars/Jiaoyang-Li/EECBS.svg?style=social&label=Star)](https://github.com/Jiaoyang-Li/EECBS) <!-- 10-20 -->

**2020 年以前**

- [**多智能体路径规划：定义、变体与基准**（Multi-Agent Pathfinding: Definitions, Variants, and Benchmarks） ![Paper][venue-socs]](https://arxiv.org/abs/1906.08291) <!-- 06-19 -->
- [**1 年，1000 公里：Oxford RobotCar 数据集**（1 year, 1000 km: The Oxford RobotCar dataset） ![Paper][venue-ijrr]](https://doi.org/10.1177/0278364916679498) <!-- 17 -->
- [**批量启发树（BIT\*）：通过启发式搜索隐式随机几何图实现基于采样的最优规划**（Batch Informed Trees (BIT\*): Sampling-based optimal planning via the heuristically guided search of implicit random geometric graphs） ![Paper][venue-icra]](https://doi.org/10.1109/ICRA.2015.7139620) <!-- 15 -->
- [**用于最优多智能体路径规划的冲突搜索**（Conflict-based search for optimal multi-agent pathfinding） ![Paper][venue-aij]](https://doi.org/10.1016/j.artint.2014.11.006) <!-- 15 -->
- [**图上的最优多机器人路径规划：完备算法与有效的启发式方法**（Optimal Multirobot Path Planning on Graphs: Complete Algorithms and Effective Heuristics） ![Paper][venue-t--ro]](https://arxiv.org/abs/1507.03290) <!-- 07-15 -->
- [**多智能体路径规划问题中冲突搜索算法的次优变体**（Suboptimal Variants of the Conflict-Based Search Algorithm for the Multi-Agent Pathfinding Problem） ![Paper][venue-socs]](https://doi.org/10.1609/socs.v5i1.18315) <!-- 14 -->
- [**基于网格的路径规划基准**（Benchmarks for Grid-Based Pathfinding） ![Paper][venue-paper]](https://doi.org/10.1109/TCIAIG.2012.2197681) <!-- 12 -->
- [**最优运动规划的采样算法**（Sampling-based algorithms for optimal motion planning） ![Paper][venue-ijrr]](https://arxiv.org/abs/1105.1186) <!-- 05-11 -->
- [**收缩层次结构：更快速、更简单的路网分层路径规划**（Contraction Hierarchies: Faster and Simpler Hierarchical Routing in Road Networks） ![Paper][venue-wea]](https://doi.org/10.1007/978-3-540-68552-4_24) <!-- 08 -->
- [**D\* Lite** ![Paper][venue-aaai]](https://www.aaai.org/Library/AAAI/2002/aaai02-072.php) <!-- 02 -->
- [**基于传感器的探索：分层广义 Voronoi 图**（Sensor-Based Exploration: The Hierarchical Generalized Voronoi Graph） ![Paper][venue-ijrr]](https://doi.org/10.1177/02783640022066770) <!-- 00 -->
- [**高维构型空间中用于路径规划的概率路线图**（Probabilistic roadmaps for path planning in high-dimensional configuration spaces） ![Paper][venue-t--ro]](https://doi.org/10.1109/70.508439) <!-- 96 -->
- [**用启发式方法确定最小代价路径的形式化基础**（A Formal Basis for the Heuristic Determination of Minimum Cost Paths） ![Paper][venue-ieee-trans-syst-sci-cybern]](https://doi.org/10.1109/TSSC.1968.300136) <!-- 68 -->
- [**关于图的两个问题的札记**（A note on two problems in connexion with graphs） ![Paper][venue-numerische-mathematik]](https://doi.org/10.1007/BF01386390) <!-- 59 -->

<a name="sec-7-1-4"></a>

#### 7.1.4. 基于约束的空间求解

<p align="center">
  <img src="assets/figures/fig-7-4.jpg" width="82%" alt="图 7.4 — 基于约束的空间求解任务的抽象描述：（i）决策变量与约束，（ii）负责求解约束满足问题或优化问题的求解器核心，以及（iii）可行的轨迹、调度方案和装配序列，在求解器和问题形式允许的情况下，还会给出可行性或不可行性证明，以及最优性差距的界。">
</p>
<p align="center"><sub><b>图 7.4.</b> 基于约束的空间求解任务的抽象描述：（i）决策变量与约束，（ii）负责求解约束满足问题或优化问题的求解器核心，以及（iii）可行的轨迹、调度方案和装配序列，在求解器和问题形式允许的情况下，还会给出可行性或不可行性证明，以及最优性差距的界。</sub></p>

**2024**

- [**连续时间下的鲁棒多智能体路径规划**（Robust Multi-Agent Pathfinding with Continuous Time） ![Paper][venue-icaps]](https://doi.org/10.1609/icaps.v34i1.31519) <!-- 24 -->
- [**COAST：面向任务与运动规划的约束与流**（COAST: COnstraints And STreams for Task and Motion Planning） ![Paper][venue-icra]](https://arxiv.org/abs/2405.08572) <!-- 05-24 -->

**2023**

- [**R-LGP：面向移动操作器最优任务与运动规划的可达性引导逻辑-几何规划框架**（R-LGP: A Reachability-guided Logic-geometric Programming Framework for Optimal Task and Motion Planning on Mobile Manipulators） ![Paper][venue-icra]](https://arxiv.org/abs/2310.02791) <!-- 10-23 -->
- [**ASAP：具有物理可行性的复杂机器人装配自动序列规划**（ASAP: Automated Sequence Planning for Complex Robotic Assembly with Physical Feasibility） ![Paper][venue-icra]](https://arxiv.org/abs/2309.16909) <!-- 09-23 -->
- [**FurnitureBench：面向长时程复杂操作的可复现真实世界基准**（FurnitureBench: Reproducible Real-World Benchmark for Long-Horizon Complex Manipulation） ![Paper][venue-rss]](https://arxiv.org/abs/2305.12821) [![Star](https://img.shields.io/github/stars/clvrai/furniture-bench.svg?style=social&label=Star)](https://github.com/clvrai/furniture-bench) <!-- 05-23 -->
- [**无碰撞构型空间的可验证多面体分解**（Certified polyhedral decompositions of collision-free configuration space） ![Paper][venue-ijrr]](https://arxiv.org/abs/2302.12219) <!-- 02-23 -->

**2022**

- [**利用凸优化绕过障碍物的运动规划**（Motion planning around obstacles with convex optimization） ![Paper][venue-science-robotics]](https://arxiv.org/abs/2205.04422) [![Star](https://img.shields.io/github/stars/mpetersen94/gcs.svg?style=social&label=Star)](https://github.com/mpetersen94/gcs) <!-- 05-22 -->

**2021**

- [**凸集图中的最短路径**（Shortest Paths in Graphs of Convex Sets） ![Paper][venue-siam-j-optim]](https://arxiv.org/abs/2101.11565) [![Star](https://img.shields.io/github/stars/TobiaMarcucci/shortest-paths-in-graphs-of-convex-sets.svg?style=social&label=Star)](https://github.com/TobiaMarcucci/shortest-paths-in-graphs-of-convex-sets) <!-- 01-21 -->

**2020 年以前**

- [**PDDLStream：通过乐观自适应规划集成符号规划器与黑盒采样器**（PDDLStream: Integrating Symbolic Planners and Blackbox Samplers via Optimistic Adaptive Planning） ![Paper][venue-paper]](https://arxiv.org/abs/1802.08705) [![Star](https://img.shields.io/github/stars/caelan/pddlstream.svg?style=social&label=Star)](https://github.com/caelan/pddlstream) <!-- 02-18 -->
- [**逻辑-几何规划：结合任务与运动规划的优化方法**（Logic-Geometric Programming: An Optimization-Based Approach to Combined Task and Motion Planning） ![Paper][venue-ijcai]](https://ijcai.org/Abstract/15/274) <!-- 15 -->
- [**通过半定规划计算无障碍空间的大凸区域**（Computing Large Convex Regions of Obstacle-Free Space Through Semidefinite Programming） ![Paper][venue-wafr]](https://doi.org/10.1007/978-3-319-16595-0_7) <!-- 14 -->
- [**基于序列凸优化与凸碰撞检测的运动规划**（Motion planning with sequential convex optimization and convex collision checking） ![Paper][venue-ijrr]](https://doi.org/10.1177/0278364914528132) <!-- 14 -->
- [**CHOMP：用于运动规划的协变哈密顿优化**（CHOMP: Covariant Hamiltonian optimization for motion planning） ![Paper][venue-ijrr]](https://doi.org/10.1177/0278364913488805) <!-- 13 -->
- [**含障碍物的机会约束最优路径规划**（Chance-Constrained Optimal Path Planning With Obstacles） ![Paper][venue-t--ro]](https://doi.org/10.1109/TRO.2011.2161160) <!-- 11 -->

<a name="sec-7-1-5"></a>

#### 7.1.5. 基于规则的推理与程序化推理

<p align="center">
  <img src="assets/figures/fig-7-5.jpg" width="82%" alt="图 7.5 — 基于规则的推理与程序化推理任务的抽象描述：（i）符号化的任务结构，（ii）执行决策逻辑的四种表征，以及（iii）可执行计划、反应式策略和受到监控的执行轨迹，发生扰动后还会重新规划。">
</p>
<p align="center"><sub><b>图 7.5.</b> 基于规则的推理与程序化推理任务的抽象描述：（i）符号化的任务结构，（ii）执行决策逻辑的四种表征，以及（iii）可执行计划、反应式策略和受到监控的执行轨迹，发生扰动后还会重新规划。</sub></p>

**2024**

- [**柔性制造中的自主机器人任务执行：在 ARIAC 2023 中集成 PDDL 与行为树**（Autonomous Robot Task Execution in Flexible Manufacturing: Integrating PDDL and Behavior Trees in ARIAC 2023） ![Paper][venue-biomimetics]](https://doi.org/10.3390/biomimetics9100612) <!-- 24 -->
- [**BEHAVIOR-1K：以人为中心的具身智能基准，包含 1,000 项日常活动与逼真仿真**（BEHAVIOR-1K: A Human-Centered, Embodied AI Benchmark with 1,000 Everyday Activities and Realistic Simulation） ![Paper][venue-corl]](https://arxiv.org/abs/2403.09227) <!-- 03-24 -->

**2023**

- [**用于日常活动中机器人操作的 CRAM 认知架构**（The CRAM Cognitive Architecture for Robot Manipulation in Everyday Activities） ![Paper][venue-arxiv]](https://arxiv.org/abs/2304.14119) <!-- 04-23 -->

**2021**

- [**BEHAVIOR：虚拟、交互与生态环境中日常家务活动的基准**（BEHAVIOR: Benchmark for Everyday Household Activities in Virtual, Interactive, and Ecological Environments） ![Paper][venue-corl]](https://arxiv.org/abs/2108.03332) <!-- 08-21 -->
- [**Habitat 2.0：训练家庭助手重新布置其居住环境**（Habitat 2.0: Training Home Assistants to Rearrange their Habitat） ![Paper][venue-neurips]](https://arxiv.org/abs/2106.14405) [![Star](https://img.shields.io/github/stars/facebookresearch/habitat-lab.svg?style=social&label=Star)](https://github.com/facebookresearch/habitat-lab) <!-- 06-21 -->
- [**使用行为树优化执行 PDDL 计划**（Optimized Execution of PDDL Plans using Behavior Trees） ![Paper][venue-aamas]](https://arxiv.org/abs/2101.01964) <!-- 01-21 -->

**2020**

- [**集成任务与运动规划**（Integrated Task and Motion Planning） ![Paper][venue-annual-review-cras]](https://arxiv.org/abs/2010.01083) <!-- 10-20 -->

**2020 年以前**

- [**机器人与人工智能中的行为树：导论**（Behavior Trees in Robotics and AI: An Introduction） ![Paper][venue-book]](https://arxiv.org/abs/1709.00084) [![Star](https://img.shields.io/github/stars/miccol/Behavior-Tree.svg?style=social&label=Star)](https://github.com/miccol/Behavior-Tree) <!-- 08-17 -->
- [**行为树如何模块化混合系统中的鲁棒性与安全性**（How Behavior Trees modularize robustness and safety in hybrid systems） ![Paper][venue-iros]](https://doi.org/10.1109/IROS.2014.6942752) <!-- 14 -->
- [**迈向统一的机器人控制行为树框架**（Towards a unified behavior trees framework for robot control） ![Paper][venue-icra]](https://doi.org/10.1109/ICRA.2014.6907656) <!-- 14 -->
- [**移动机器人的鲁棒分层控制系统**（A robust layered control system for a mobile robot） ![Paper][venue-t--ro]](https://doi.org/10.1109/JRA.1986.1087032) <!-- 86 -->
- [**Rete：多模式/多对象模式匹配问题的快速算法**（Rete: A fast algorithm for the many pattern/many object pattern match problem） ![Paper][venue-artificial-intelligence]](https://doi.org/10.1016/0004-3702%2882%2990020-0) <!-- 82 -->
- [**STRIPS：将定理证明应用于问题求解的新方法**（STRIPS: A New Approach to the Application of Theorem Proving to Problem Solving） ![Paper][venue-aij]](https://doi.org/10.1016/0004-3702%2871%2990010-5) <!-- 71 -->

<a name="sec-7-1-6"></a>

#### 7.1.6. 因果推理

<p align="center">
  <img src="assets/figures/fig-7-6.jpg" width="72%" alt="图 7.6 — 面向空间智能的因果推理任务的抽象描述：（i）事件流、候选变量、先验知识与干预数据作为输入，经（ii）因果结构发现与验证方法处理，得到（iii）因果模型、解释、反事实问题的答案，以及干预或预防策略。">
</p>
<p align="center"><sub><b>图 7.6.</b> 面向空间智能的因果推理任务的抽象描述：（i）事件流、候选变量、先验知识与干预数据作为输入，经（ii）因果结构发现与验证方法处理，得到（iii）因果模型、解释、反事实问题的答案，以及干预或预防策略。</sub></p>

**2024**

- [**ContPhy：从视频中学习与推理连续物理概念**（ContPhy: Continuum Physical Concept Learning and Reasoning from Videos） ![Paper][venue-icml]](https://arxiv.org/abs/2402.06119) <!-- 02-24 -->

**2023**

- [**Py-Tetrad 与 RPy-Tetrad：面向 Tetrad 因果搜索的、支持 R 的新 Python 接口**（Py-Tetrad and RPy-Tetrad: A New Python Interface with R Support for Tetrad Causal Search） ![Paper][venue-caws]](https://arxiv.org/abs/2308.07346) [![Star](https://img.shields.io/github/stars/cmu-phil/py-tetrad.svg?style=social&label=Star)](https://github.com/cmu-phil/py-tetrad) <!-- 08-23 -->
- [**Causal-learn：Python 中的因果发现**（Causal-learn: Causal Discovery in Python） ![Paper][venue-jmlr]](https://arxiv.org/abs/2307.16405) [![Star](https://img.shields.io/github/stars/py-why/causal-learn.svg?style=social&label=Star)](https://github.com/py-why/causal-learn) <!-- 07-23 -->
- [**Physion++：评估需要在线推断不同物理属性的物理场景理解**（Physion++: Evaluating Physical Scene Understanding that Requires Online Inference of Different Physical Properties） ![Paper][venue-neurips]](https://arxiv.org/abs/2306.15668) <!-- 06-23 -->
- [**ManiSkill2：可泛化操作技能的统一基准**（ManiSkill2: A Unified Benchmark for Generalizable Manipulation Skills） ![Paper][venue-iclr]](https://arxiv.org/abs/2302.04659) [![Star](https://img.shields.io/github/stars/mani-skill/ManiSkill.svg?style=social&label=Star)](https://github.com/mani-skill/ManiSkill) <!-- 02-23 -->

**2022**

- [**DoWhy-GCM：DoWhy 在图因果模型中因果推断的扩展**（DoWhy-GCM: An Extension of DoWhy for Causal Inference in Graphical Causal Models） ![Paper][venue-jmlr]](https://arxiv.org/abs/2206.06821) [![Star](https://img.shields.io/github/stars/py-why/dowhy.svg?style=social&label=Star)](https://github.com/py-why/dowhy) <!-- 06-22 -->

**2021**

- [**NExT-QA：问答的下一阶段是解释动作的时序关系**（NExT-QA: Next Phase of Question-Answering to Explaining Temporal Actions） ![Paper][venue-cvpr]](https://arxiv.org/abs/2105.08276) [![Star](https://img.shields.io/github/stars/doc-doc/NExT-QA.svg?style=social&label=Star)](https://github.com/doc-doc/NExT-QA) <!-- 05-21 -->
- [**SUTD-TrafficQA：面向交通事件视频推理的问答基准与高效网络**（SUTD-TrafficQA: A Question Answering Benchmark and an Efficient Network for Video Reasoning Over Traffic Events） ![Paper][venue-cvpr]](https://arxiv.org/abs/2103.15538) [![Star](https://img.shields.io/github/stars/sutdcv/SUTD-TrafficQA.svg?style=social&label=Star)](https://github.com/sutdcv/SUTD-TrafficQA) <!-- 03-21 -->

**2020 年以前**

- [**因果推断要义：基础与学习算法**（Elements of Causal Inference: Foundations and Learning Algorithms） ![Paper][venue-book]](https://books.google.com/books?vid=ISBN9780262037310) <!-- 17 -->
- [**总代价目标下多智能体路径规划的高效 SAT 方法**（Efficient SAT Approach to Multi-Agent Path Finding Under the Sum of Costs Objective） ![Paper][venue-paper]](https://doi.org/10.3233/978-1-61499-672-9-810) <!-- 16 -->
- [**dReach：混合系统的 δ-可达性分析**（dReach: δ-Reachability Analysis for Hybrid Systems） ![Paper][venue-tacas]](https://doi.org/10.1007/978-3-662-46681-0_15) <!-- 15 -->
- [**顺序无关的基于约束的因果结构学习**（Order-Independent Constraint-Based Causal Structure Learning） ![Paper][venue-jmlr]](https://www.jmlr.org/papers/v15/colombo14a.html) <!-- 14 -->
- [**dReal：实数上非线性理论的 SMT 求解器**（dReal: An SMT Solver for Nonlinear Theories over the Reals） ![Paper][venue-cade]](https://doi.org/10.1007/978-3-642-38574-2_14) <!-- 13 -->
- [**使用 PC 算法估计高维有向无环图**（Estimating High-Dimensional Directed Acyclic Graphs with the PC-Algorithm） ![Paper][venue-jmlr]](https://www.jmlr.org/papers/v8/kalisch07a.html) <!-- 07 -->
- [**通过贪婪搜索的最优结构识别**（Optimal Structure Identification With Greedy Search） ![Paper][venue-jmlr]](https://jmlr.org/papers/v3/chickering02b.html) <!-- 02 -->

<a name="sec-7-2"></a>

### 7.2. 基于学习的空间推理

<a name="sec-7-2-1"></a>

#### 7.2.1. 隐式神经空间推理

<p align="center">
  <img src="assets/figures/fig-7-8.jpg" width="72%" alt="图 7.8 — 学习空间表征的四种机制：（a）关系聚合（Relation Network、GNN 消息传递），（b）带多尺度融合的空间注意力（FPN），（c）条件调制（FiLM），以及（d）几何感知的归纳偏置（胶囊路由、等变特征）。">
</p>
<p align="center"><sub><b>图 7.8.</b> 学习空间表征的四种机制：（a）关系聚合（Relation Network、GNN 消息传递），（b）带多尺度融合的空间注意力（FPN），（c）条件调制（FiLM），以及（d）几何感知的归纳偏置（胶囊路由、等变特征）。</sub></p>

**2021**

- [**Twins：重新审视 Vision Transformer 中的空间注意力设计**（Twins: Revisiting the Design of Spatial Attention in Vision Transformers） ![Paper][venue-neurips]](https://proceedings.neurips.cc/paper/2021/hash/4e0928de075538c593fbdabb0c5ef2c3-Abstract.html) [![Star](https://img.shields.io/github/stars/Meituan-AutoML/Twins.svg?style=social&label=Star)](https://github.com/Meituan-AutoML/Twins) <!-- 21 -->
- [**Swin Transformer：使用移位窗口的分层 Vision Transformer**（Swin Transformer: Hierarchical Vision Transformer using Shifted Windows） ![Paper][venue-iccv]](https://arxiv.org/abs/2103.14030) [![Star](https://img.shields.io/github/stars/microsoft/Swin-Transformer.svg?style=social&label=Star)](https://github.com/microsoft/Swin-Transformer) <!-- 03-21 -->
- [**Pyramid Vision Transformer：无卷积稠密预测的通用骨干网络**（Pyramid Vision Transformer: A Versatile Backbone for Dense Prediction without Convolutions） ![Paper][venue-iccv]](https://arxiv.org/abs/2102.12122) [![Star](https://img.shields.io/github/stars/whai362/PVT.svg?style=social&label=Star)](https://github.com/whai362/PVT) <!-- 02-21 -->

**2020 年以前**

- [**GQA：面向真实世界视觉推理与组合式问答的新数据集**（Gqa: A new dataset for real-world visual reasoning and compositional question answering） ![Paper][venue-cvpr]](https://openaccess.thecvf.com/content_CVPR_2019/html/Hudson_GQA_A_New_Dataset_for_Real-World_Visual_Reasoning_and_Compositional_CVPR_2019_paper.html) <!-- 19 -->
- [**用于关系推理的简单神经网络模块**（A simple neural network module for relational reasoning） ![Paper][venue-neurips]](https://arxiv.org/abs/1706.01427) <!-- 06-17 -->
- [**CLEVR：面向组合式语言与基础视觉推理的诊断数据集**（CLEVR: A Diagnostic Dataset for Compositional Language and Elementary Visual Reasoning） ![Paper][venue-cvpr]](https://arxiv.org/abs/1612.06890) <!-- 12-16 -->
- [**让 VQA 中的 V 真正重要：提升图像理解在视觉问答中的作用**（Making the V in VQA Matter: Elevating the Role of Image Understanding in Visual Question Answering） ![Paper][venue-cvpr]](https://arxiv.org/abs/1612.00837) <!-- 12-16 -->
- [**Visual7W：图像中的定位式问答**（Visual7W: Grounded Question Answering in Images） ![Paper][venue-cvpr]](https://arxiv.org/abs/1511.03416) <!-- 11-15 -->

<a name="sec-7-2-2"></a>

#### 7.2.2. 显式结构化神经推理

<p align="center">
  <img src="assets/figures/fig-7-10.jpg" width="82%" alt="图 7.10 — 显式结构化神经推理的四类方法，按各自呈现的中间结构 S 排列：（A）MAC 循环推理单元，（B）神经状态机，（C）基于程序的推理，即从解析到执行的流程，其中的执行器涵盖神经模块（NMN、IEP）、NS-VQA 的符号执行器和 NS-CL 的准符号执行器，以及（D）以大语言模型（LLM）为程序生成器、调用视觉工具的流程（如 ViperGPT、VisProg、Code-as-Policies）。">
</p>
<p align="center"><sub><b>图 7.10.</b> 显式结构化神经推理的四类方法，按各自呈现的中间结构 <i>S</i> 排列：（A）MAC 循环推理单元，（B）神经状态机，（C）基于程序的推理，即从解析到执行的流程，其中的执行器涵盖神经模块（NMN、IEP）、NS-VQA 的符号执行器和 NS-CL 的准符号执行器，以及（D）以大语言模型（LLM）为程序生成器、调用视觉工具的流程（如 ViperGPT、VisProg、Code-as-Policies）。</sub></p>

**2023**

- [**ViperGPT：通过 Python 执行实现推理的视觉推断**（ViperGPT: Visual Inference via Python Execution for Reasoning） ![Paper][venue-iccv]](https://arxiv.org/abs/2303.08128) [![Star](https://img.shields.io/github/stars/cvlab-columbia/viper.svg?style=social&label=Star)](https://github.com/cvlab-columbia/viper) <!-- 03-23 -->

**2022**

- [**视觉编程：无需训练的组合式视觉推理**（Visual Programming: Compositional visual reasoning without training） ![Paper][venue-cvpr]](https://arxiv.org/abs/2211.11559) [![Star](https://img.shields.io/github/stars/allenai/visprog.svg?style=social&label=Star)](https://github.com/allenai/visprog) <!-- 11-22 -->

**2020 年以前**

- [**通过抽象学习：神经状态机**（Learning by Abstraction: The Neural State Machine） ![Paper][venue-neurips]](https://arxiv.org/abs/1907.03950) <!-- 07-19 -->
- [**神经符号概念学习器：借助自然监督解释场景、词语和句子**（The Neuro-Symbolic Concept Learner: Interpreting Scenes, Words, and Sentences From Natural Supervision） ![Paper][venue-iclr]](https://arxiv.org/abs/1904.12584) [![Star](https://img.shields.io/github/stars/vacancy/NSCL-PyTorch-Release.svg?style=social&label=Star)](https://github.com/vacancy/NSCL-PyTorch-Release) <!-- 04-19 -->
- [**神经符号 VQA：将推理从视觉与语言理解中解耦**（Neural-Symbolic VQA: Disentangling Reasoning from Vision and Language Understanding） ![Paper][venue-neurips]](https://arxiv.org/abs/1810.02338) <!-- 10-18 -->
- [**面向机器推理的组合注意力网络**（Compositional Attention Networks for Machine Reasoning） ![Paper][venue-iclr]](https://arxiv.org/abs/1803.03067) [![Star](https://img.shields.io/github/stars/stanfordnlp/mac-network.svg?style=social&label=Star)](https://github.com/stanfordnlp/mac-network) <!-- 03-18 -->
- [**为视觉推理推断与执行程序**（Inferring and Executing Programs for Visual Reasoning） ![Paper][venue-iccv]](https://arxiv.org/abs/1705.03633) [![Star](https://img.shields.io/github/stars/facebookresearch/clevr-iep.svg?style=social&label=Star)](https://github.com/facebookresearch/clevr-iep) <!-- 05-17 -->
- [**神经模块网络**（Neural Module Networks） ![Paper][venue-cvpr]](https://doi.org/10.1109/CVPR.2016.12) <!-- 16 -->

<a name="sec-7-2-3"></a>

#### 7.2.3. 几何感知的神经空间推理

<p align="center">
  <img src="assets/figures/fig-7-11.jpg" width="72%" alt="图 7.11 — 由对称性驱动的任务（上）与几何神经网络机制（下）。">
</p>
<p align="center"><sub><b>图 7.11.</b> 由对称性驱动的任务（上）与几何神经网络机制（下）。</sub></p>

**2024**

- [**探索面向物理动力学仿真的 SE(3) 等变图神经网络几何归一化技术**（Towards Geometric Normalization Techniques in SE(3) Equivariant Graph Neural Networks for Physical Dynamics Simulations） ![Paper][venue-ijcai]](https://www.ijcai.org/proceedings/2024/661) <!-- 24 -->

**2022**

- [**MACE：面向快速准确力场的高阶等变消息传递神经网络**（MACE: Higher Order Equivariant Message Passing Neural Networks for Fast and Accurate Force Fields） ![Paper][venue-neurips]](https://arxiv.org/abs/2206.07697) [![Star](https://img.shields.io/github/stars/ACEsuit/mace.svg?style=social&label=Star)](https://github.com/ACEsuit/mace) <!-- 06-22 -->

**2021**

- [**Vector Neurons：SO(3) 等变网络的通用框架**（Vector Neurons: A General Framework for SO(3)-Equivariant Networks） ![Paper][venue-iccv]](https://arxiv.org/abs/2104.12229) [![Star](https://img.shields.io/github/stars/FlyingGiraffe/vnn.svg?style=social&label=Star)](https://github.com/FlyingGiraffe/vnn) <!-- 04-21 -->

**2020**

- [**SE(3)-Transformers：3D 旋转平移等变注意力网络**（SE(3)-Transformers: 3D Roto-Translation Equivariant Attention Networks） ![Paper][venue-neurips]](https://arxiv.org/abs/2006.10503) [![Star](https://img.shields.io/github/stars/FabianFuchsML/se3-transformer-public.svg?style=social&label=Star)](https://github.com/FabianFuchsML/se3-transformer-public) <!-- 06-20 -->

**2020 年以前**

- [**通用 E(2) 等变 Steerable CNN**（General E(2)-Equivariant Steerable CNNs） ![Paper][venue-neurips]](https://arxiv.org/abs/1911.08251) [![Star](https://img.shields.io/github/stars/QUVA-Lab/e2cnn.svg?style=social&label=Star)](https://github.com/QUVA-Lab/e2cnn) <!-- 11-19 -->
- [**深度集合**（Deep Sets） ![Paper][venue-neurips]](https://arxiv.org/abs/1703.06114) [![Star](https://img.shields.io/github/stars/manzilzaheer/DeepSets.svg?style=social&label=Star)](https://github.com/manzilzaheer/DeepSets) <!-- 03-17 -->
- [**PointNet：面向 3D 分类与分割的点集深度学习**（PointNet: Deep Learning on Point Sets for 3D Classification and Segmentation） ![Paper][venue-cvpr]](https://arxiv.org/abs/1612.00593) <!-- 12-16 -->
- [**可转向卷积神经网络**（Steerable CNNs） ![Paper][venue-iclr]](https://arxiv.org/abs/1612.08498) <!-- 12-16 -->
- [**群等变卷积网络**（Group Equivariant Convolutional Networks） ![Paper][venue-icml]](https://arxiv.org/abs/1602.07576) <!-- 02-16 -->

<a name="sec-7-2-4"></a>

#### 7.2.4. 面向空间推理的可微优化层

<p align="center">
  <img src="assets/figures/fig-7-12.jpg" width="82%" alt="图 7.12 — 面向空间推理的可微优化层">
</p>
<p align="center"><sub><b>图 7.12.</b> 面向空间推理的可微优化层。上图展示的任务包括（1）将数独中的二值分配问题松弛为二次规划（QP）问题，（2）可微凸模型预测控制（MPC），以及（3）将光束法平差表述为可微非线性最小二乘问题，用于端到端 SLAM。</sub></p>

**2023**

- [**为抽象视觉推理学习可微逻辑程序**（Learning differentiable logic programs for abstract visual reasoning） ![Paper][venue-machine-learning]](https://arxiv.org/abs/2307.00928) [![Star](https://img.shields.io/github/stars/ml-research/neumann.svg?style=social&label=Star)](https://github.com/ml-research/neumann) <!-- 07-23 -->

**2022**

- [**在深度声明式网络中利用问题结构：两个案例研究**（Exploiting Problem Structure in Deep Declarative Networks: Two Case Studies） ![Paper][venue-arxiv]](https://arxiv.org/abs/2202.12404) <!-- 02-22 -->

**2020**

- [**利用鲁棒可微几何优化端到端求解盲透视 n 点问题**（Solving the Blind Perspective-n-Point Problem End-to-End with Robust Differentiable Geometric Optimization） ![Paper][venue-eccv]](https://arxiv.org/abs/2007.14628) [![Star](https://img.shields.io/github/stars/dylan-campbell/bpnpnet.svg?style=social&label=Star)](https://github.com/dylan-campbell/bpnpnet) <!-- 07-20 -->

**2020 年以前**

- [**可微凸优化层**（Differentiable Convex Optimization Layers） ![Paper][venue-neurips]](https://arxiv.org/abs/1910.12430) [![Star](https://img.shields.io/github/stars/cvxpy/cvxpylayers.svg?style=social&label=Star)](https://github.com/cvxpy/cvxpylayers) <!-- 10-19 -->
- [**深度声明式网络：新希望**（Deep Declarative Networks: A New Hope） ![Paper][venue-tpami]](https://arxiv.org/abs/1909.04866) <!-- 09-19 -->
- [**SATNet：使用可微可满足性求解器连接深度学习与逻辑推理**（SATNet: Bridging deep learning and logical reasoning using a differentiable satisfiability solver） ![Paper][venue-icml]](https://arxiv.org/abs/1905.12149) [![Star](https://img.shields.io/github/stars/locuslab/SATNet.svg?style=social&label=Star)](https://github.com/locuslab/SATNet) <!-- 05-19 -->
- [**面向端到端规划与控制的可微 MPC**（Differentiable MPC for End-to-end Planning and Control） ![Paper][venue-neurips]](https://arxiv.org/abs/1810.13400) [![Star](https://img.shields.io/github/stars/locuslab/differentiable-mpc.svg?style=social&label=Star)](https://github.com/locuslab/differentiable-mpc) <!-- 10-18 -->
- [**OptNet：将可微优化作为神经网络中的层**（OptNet: Differentiable Optimization as a Layer in Neural Networks） ![Paper][venue-icml]](https://arxiv.org/abs/1703.00443) [![Star](https://img.shields.io/github/stars/locuslab/optnet.svg?style=social&label=Star)](https://github.com/locuslab/optnet) <!-- 03-17 -->

<a name="sec-7-2-5"></a>

#### 7.2.5. 具有空间归纳偏置的强化学习

<p align="center">
  <img src="assets/figures/fig-7-13.jpg" width="82%" alt="图 7.13 — 强化学习（RL）的一般框架：智能体作用于环境，接收观测与奖励，并依据这一反馈更新其策略。">
</p>
<p align="center"><sub><b>图 7.13.</b> 强化学习（RL）的一般框架：智能体作用于环境，接收观测与奖励，并依据这一反馈更新其策略。</sub></p>

**2025**

- [**Reason-RFT：面向视觉语言模型视觉推理的强化微调**（Reason-rft: Reinforcement fine-tuning for visual reasoning of vision language models） ![Paper][venue-neurips]](https://papers.nips.cc/paper_files/paper/2025/hash/08d70284b013c03ba89cd2b642bc864b-Abstract-Conference.html) <!-- 25 -->
- [**面向 MLLM 空间理解的空间偏好奖励**（Spatial Preference Rewarding for MLLMs Spatial Understanding） ![Paper][venue-iccv]](https://arxiv.org/abs/2510.14374) [![Star](https://img.shields.io/github/stars/hanqiu-hq/SPR.svg?style=social&label=Star)](https://github.com/hanqiu-hq/SPR) <!-- 10-25 -->
- [**OctoNav：迈向通用具身导航**（OctoNav: Towards Generalist Embodied Navigation） ![Paper][venue-cvpr]](https://arxiv.org/abs/2506.09839) <!-- 06-25 -->
- [**SpaceR：强化 MLLM 的视频空间推理**（SpaceR: Reinforcing MLLMs in Video Spatial Reasoning） ![Paper][venue-arxiv]](https://arxiv.org/abs/2504.01805) [![Star](https://img.shields.io/github/stars/OuyangKun10/SpaceR.svg?style=social&label=Star)](https://github.com/OuyangKun10/SpaceR) <!-- 04-25 -->
- [**LEGO-Puzzles：MLLM 的多步空间推理能力如何？**（LEGO-Puzzles: How Good Are MLLMs at Multi-step Spatial Reasoning?） ![Paper][venue-eccv]](https://arxiv.org/abs/2503.19990) [![Star](https://img.shields.io/github/stars/Tangkexian/LEGO-Puzzles.svg?style=social&label=Star)](https://github.com/Tangkexian/LEGO-Puzzles) <!-- 03-25 -->
- [**面向视觉语言长时程任务规划的结构化偏好优化**（Structured Preference Optimization for Vision-Language Long-Horizon Task Planning） ![Paper][venue-emnlp]](https://arxiv.org/abs/2502.20742) <!-- 02-25 -->
- [**DeepSeek-R1：通过强化学习激励 LLM 的推理能力**（DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning） ![Paper][venue-arxiv]](https://arxiv.org/abs/2501.12948) [![Star](https://img.shields.io/github/stars/deepseek-ai/DeepSeek-R1.svg?style=social&label=Star)](https://github.com/deepseek-ai/DeepSeek-R1) <!-- 01-25 -->

**2023**

- [**直接偏好优化：你的语言模型实际上是一个奖励模型**（Direct Preference Optimization: Your Language Model is Secretly a Reward Model） ![Paper][venue-neurips]](https://arxiv.org/abs/2305.18290) <!-- 05-23 -->

**2020 年以前**

- [**具有关系归纳偏置的深度强化学习**（Deep reinforcement learning with relational inductive biases） ![Paper][venue-iclr]](https://iclr.cc/virtual/2019/poster/995) <!-- 19 -->
- [**Gibson Env：面向具身智能体的真实世界感知**（Gibson Env: Real-World Perception for Embodied Agents） ![Paper][venue-cvpr]](https://arxiv.org/abs/1808.10654) [![Star](https://img.shields.io/github/stars/StanfordVL/GibsonEnv.svg?style=social&label=Star)](https://github.com/StanfordVL/GibsonEnv) <!-- 08-18 -->
- [**Matterport3D：室内环境中基于 RGB-D 数据的学习**（Matterport3D: Learning from RGB-D Data in Indoor Environments） ![Paper][venue-3dv]](https://arxiv.org/abs/1709.06158) [![Star](https://img.shields.io/github/stars/niessner/Matterport.svg?style=social&label=Star)](https://github.com/niessner/Matterport) <!-- 09-17 -->
- [**QMDP-Net：面向部分可观测下规划的深度学习**（QMDP-Net: Deep Learning for Planning under Partial Observability） ![Paper][venue-neurips]](https://arxiv.org/abs/1703.06692) [![Star](https://img.shields.io/github/stars/AdaCompNUS/qmdp-net.svg?style=social&label=Star)](https://github.com/AdaCompNUS/qmdp-net) <!-- 03-17 -->
- [**面向视觉导航的认知建图与规划**（Cognitive Mapping and Planning for Visual Navigation） ![Paper][venue-cvpr]](https://arxiv.org/abs/1702.03920) <!-- 02-17 -->
- [**价值迭代网络**（Value Iteration Networks） ![Paper][venue-neurips]](https://arxiv.org/abs/1602.02867) [![Star](https://img.shields.io/github/stars/avivt/VIN.svg?style=social&label=Star)](https://github.com/avivt/VIN) <!-- 02-16 -->

<a name="sec-7-2-6"></a>

#### 7.2.6. 多智能体空间推理

<p align="center">
  <img src="assets/figures/fig-7-20.jpg" width="72%" alt="图 7.20 — 多智能体空间推理任务（上）与机制（下）。">
</p>
<p align="center"><sub><b>图 7.20.</b> 多智能体空间推理任务（上）与机制（下）。</sub></p>

**2024**

- [**面向多机器人系统韧性分布式协调的基于图神经网络的多智能体强化学习**（Graph Neural Network-based Multi-agent Reinforcement Learning for Resilient Distributed Coordination of Multi-Robot Systems） ![Paper][venue-iros]](https://arxiv.org/abs/2403.13093) [![Star](https://img.shields.io/github/stars/NU-IDEAS-Lab/patrolling_zoo.svg?style=social&label=Star)](https://github.com/NU-IDEAS-Lab/patrolling_zoo) <!-- 03-24 -->

**2021**

- [**面向自动驾驶的大规模交互式运动预测：Waymo Open Motion 数据集**（Large Scale Interactive Motion Forecasting for Autonomous Driving : The Waymo Open Motion Dataset） ![Paper][venue-iccv]](https://arxiv.org/abs/2104.10133) <!-- 04-21 -->

**2020 年以前**

- [**Google Research Football：新颖的强化学习环境**（Google Research Football: A Novel Reinforcement Learning Environment） ![Paper][venue-aaai]](https://arxiv.org/abs/1907.11180) [![Star](https://img.shields.io/github/stars/google-research/football.svg?style=social&label=Star)](https://github.com/google-research/football) <!-- 07-19 -->
- [**nuScenes：面向自动驾驶的多模态数据集**（nuScenes: A Multimodal Dataset for Autonomous Driving） ![Paper][venue-cvpr]](https://arxiv.org/abs/1903.11027) [![Star](https://img.shields.io/github/stars/nutonomy/nuscenes-devkit.svg?style=social&label=Star)](https://github.com/nutonomy/nuscenes-devkit) <!-- 03-19 -->
- [**StarCraft 多智能体挑战赛**（The StarCraft Multi-Agent Challenge） ![Paper][venue-aamas]](https://arxiv.org/abs/1902.04043) [![Star](https://img.shields.io/github/stars/oxwhirl/smac.svg?style=social&label=Star)](https://github.com/oxwhirl/smac) <!-- 02-19 -->
- [**QMIX：面向深度多智能体强化学习的单调价值函数分解**（QMIX: Monotonic Value Function Factorisation for Deep Multi-Agent Reinforcement Learning） ![Paper][venue-icml]](https://arxiv.org/abs/1803.11485) [![Star](https://img.shields.io/github/stars/oxwhirl/pymarl.svg?style=social&label=Star)](https://github.com/oxwhirl/pymarl) <!-- 03-18 -->
- [**面向混合合作-竞争环境的多智能体 Actor-Critic**（Multi-Agent Actor-Critic for Mixed Cooperative-Competitive Environments） ![Paper][venue-neurips]](https://arxiv.org/abs/1706.02275) [![Star](https://img.shields.io/github/stars/openai/multiagent-particle-envs.svg?style=social&label=Star)](https://github.com/openai/multiagent-particle-envs) <!-- 06-17 -->
- [**反事实多智能体策略梯度**（Counterfactual Multi-Agent Policy Gradients） ![Paper][venue-aaai]](https://arxiv.org/abs/1705.08926) <!-- 05-17 -->

<a name="sec-7-3"></a>

### 7.3. 基础模型驱动的空间推理

<a name="sec-7-3-1"></a>

#### 7.3.1. 以 LLM/VLM 为中心的空间推理

<p align="center">
  <img src="assets/figures/fig-7-21.jpg" width="72%" alt="图 7.21 — 以 LLM/VLM 为核心的空间推理，以问题“哪个物体在灯的左边？”为例：（i）纯文本或视觉输入，可附加空间证据，（ii）预训练的 LLM/VLM，配有四种相互补充、无需依次实施的干预策略（提示、训练、数据、模型），以及（iii）答案、其他任务输出和评估类别。">
</p>
<p align="center"><sub><b>图 7.21.</b> 以 LLM/VLM 为核心的空间推理，以问题“哪个物体在灯的左边？”为例：（i）纯文本或视觉输入，可附加空间证据，（ii）预训练的 LLM/VLM，配有四种相互补充、无需依次实施的干预策略（提示、训练、数据、模型），以及（iii）答案、其他任务输出和评估类别。</sub></p>

**2026**

- [**SpatialSV：通过面向任务的视觉监督，使多模态大语言模型内化可解释的 3D 空间感知能力**（SpatialSV: Internalizing Interpretable 3D Spatial Awareness in MLLMs via Task-Oriented Visual Supervision） ![Paper][venue-ijcai]](https://arxiv.org/abs/2606.19915) <!-- 06-26 -->

**2025**

- [**解构视觉语言模型中的空间智能**（Deconstructing Spatial Intelligence in Vision-Language Models） ![Paper][venue-paper]](https://doi.org/10.36227/techrxiv.176231405.57942913/v1) <!-- 25 -->
- [**SpatialCLIP：从空间判别性语言中学习 3D 感知的图像表征**（SpatialCLIP: Learning 3D-aware Image Representations from Spatially Discriminative Language） ![Paper][venue-cvpr]](https://openaccess.thecvf.com/content/CVPR2025/html/Wang_SpatialCLIP_Learning_3D-aware_Image_Representations_from_Spatially_Discriminative_Language_CVPR_2025_paper.html) <!-- 25 -->
- [**理解大型视觉语言模型中的深度与高度感知**（Understanding Depth and Height Perception in Large Visual-Language Models） ![Paper][venue-cvprw]](https://openaccess.thecvf.com/content/CVPR2025W/MMFM/html/Azad_Understanding_Depth_and_Height_Perception_in_Large_Visual-Language_Models__CVPRW_2025_paper.html) <!-- 25 -->
- [**面向视觉语言模型空间智能的抽象 3D 感知**（Abstract 3D Perception for Spatial Intelligence in Vision-Language Models） ![Paper][venue-cvpr]](https://arxiv.org/abs/2511.10946) <!-- 11-25 -->
- [**看不见的逻辑：揭示视觉语言模型的逻辑盲区**（Logic Unseen: Revealing the Logical Blindspots of Vision-Language Models） ![Paper][venue-aaai]](https://arxiv.org/abs/2508.11317) <!-- 08-25 -->
- [**Spatial 3D-LLM：探索 3D 视觉语言模型中的空间感知**（Spatial 3D-LLM: Exploring Spatial Awareness in 3D Vision-Language Models） ![Paper][venue-icme]](https://arxiv.org/abs/2507.16524) <!-- 07-25 -->
- [**MindJourney：利用世界模型进行测试时扩展以实现空间推理**（MindJourney: Test-Time Scaling with World Models for Spatial Reasoning） ![Paper][venue-neurips]](https://arxiv.org/abs/2507.12508) <!-- 07-25 -->
- [**MindCube：从有限视角构建空间心智模型**（MindCube: Spatial Mental Modeling from Limited Views） ![Paper][venue-iclr]](https://arxiv.org/abs/2506.21458) [![Star](https://img.shields.io/github/stars/mll-lab-nu/MindCube.svg?style=social&label=Star)](https://github.com/mll-lab-nu/MindCube) <!-- 06-25 -->
- [**SVQA-R1：通过视角一致的奖励优化强化 MLLM 的空间推理**（SVQA-R1: Reinforcing Spatial Reasoning in MLLMs via View-Consistent Reward Optimization） ![Paper][venue-arxiv]](https://arxiv.org/abs/2506.01371) <!-- 06-25 -->
- [**细粒度偏好优化提升 VLM 的空间推理能力**（Fine-Grained Preference Optimization Improves Spatial Reasoning in VLMs） ![Paper][venue-neurips]](https://arxiv.org/abs/2506.21656) <!-- 06-25 -->
- [**通过交织思维与视觉绘图强化视觉语言模型中的空间推理**（Reinforcing Spatial Reasoning in Vision-Language Models with Interwoven Thinking and Visual Drawing） ![Paper][venue-neurips]](https://arxiv.org/abs/2506.09965) [![Star](https://img.shields.io/github/stars/AntResearchNLP/ViLaSR.svg?style=social&label=Star)](https://github.com/AntResearchNLP/ViLaSR) <!-- 06-25 -->
- [**基于空间情境化 VLM 的智能体式 3D 场景生成**（Agentic 3D Scene Generation with Spatially Contextualized VLMs） ![Paper][venue-arxiv]](https://arxiv.org/abs/2505.20129) <!-- 05-25 -->
- [**通过心理意象模拟实现视觉语言模型中的视角感知推理**（Perspective-Aware Reasoning in Vision-Language Models via Mental Imagery Simulation） ![Paper][venue-iccv]](https://arxiv.org/abs/2504.17207) [![Star](https://img.shields.io/github/stars/KAIST-Visual-AI-Group/APC-VLM.svg?style=social&label=Star)](https://github.com/KAIST-Visual-AI-Group/APC-VLM) <!-- 04-25 -->
- [**留意差距：评测视觉语言模型的空间推理能力**（Mind the Gap: Benchmarking Spatial Reasoning in Vision-Language Models） ![Paper][venue-arxiv]](https://arxiv.org/abs/2503.19707) [![Star](https://img.shields.io/github/stars/stogiannidis/srbench.svg?style=social&label=Star)](https://github.com/stogiannidis/srbench) <!-- 03-25 -->
- [**3DAxisPrompt：提升 GPT-4o 的 3D 定位与推理能力**（3DAxisPrompt: Promoting the 3D grounding and reasoning in GPT-4o） ![Paper][venue-neurocomputing]](https://arxiv.org/abs/2503.13185) <!-- 03-25 -->

**2024**

- [**CounterCurate：通过反事实样例增强物理与语义的视觉语言组合推理**（CounterCurate: Enhancing Physical and Semantic Visio-Linguistic Compositional Reasoning via Counterfactual Examples） ![Paper][venue-acl]](https://aclanthology.org/2024.findings-acl.915/) [![Star](https://img.shields.io/github/stars/HanSolo9682/CounterCurate.svg?style=social&label=Star)](https://github.com/HanSolo9682/CounterCurate) <!-- 24 -->
- [**SPA：3D 空间感知使有效的具身表征成为可能**（SPA: 3D Spatial-Awareness Enables Effective Embodied Representation） ![Paper][venue-iclr]](https://arxiv.org/abs/2410.08208) [![Star](https://img.shields.io/github/stars/HaoyiZhu/RealRobot.svg?style=social&label=Star)](https://github.com/HaoyiZhu/RealRobot) <!-- 10-24 -->
- [**Sparkle：在视觉语言模型中掌握基础空间能力可激发向空间推理的泛化**（Sparkle: Mastering Basic Spatial Capabilities in Vision Language Models Elicits Generalization to Spatial Reasoning） ![Paper][venue-emnlp]](https://arxiv.org/abs/2410.16162) [![Star](https://img.shields.io/github/stars/YihongT/Sparkle.svg?style=social&label=Star)](https://github.com/YihongT/Sparkle) <!-- 10-24 -->
- [**带有参照对象的推理路径激发大型视觉语言模型中的定量空间推理**（Reasoning Paths with Reference Objects Elicit Quantitative Spatial Reasoning in Large Vision-Language Models） ![Paper][venue-arxiv]](https://arxiv.org/abs/2409.09788) [![Star](https://img.shields.io/github/stars/andrewliao11/Q-Spatial-Bench-code.svg?style=social&label=Star)](https://github.com/andrewliao11/Q-Spatial-Bench-code) <!-- 09-24 -->
- [**Cambrian-1：完全开放、以视觉为中心的多模态 LLM 探索**（Cambrian-1: A Fully Open, Vision-Centric Exploration of Multimodal LLMs） ![Paper][venue-neurips]](https://arxiv.org/abs/2406.16860) [![Star](https://img.shields.io/github/stars/cambrian-mllm/cambrian.svg?style=social&label=Star)](https://github.com/cambrian-mllm/cambrian) <!-- 06-24 -->
- [**一图胜千言？深入探究视觉语言模型的空间推理**（Is A Picture Worth A Thousand Words? Delving Into Spatial Reasoning for Vision Language Models） ![Paper][venue-neurips]](https://arxiv.org/abs/2406.14852) [![Star](https://img.shields.io/github/stars/jiayuww/SpatialEval.svg?style=social&label=Star)](https://github.com/jiayuww/SpatialEval) <!-- 06-24 -->
- [**The All-Seeing Project V2：迈向开放世界的通用关系理解**（The All-Seeing Project V2: Towards General Relation Comprehension of the Open World） ![Paper][venue-eccv]](https://arxiv.org/abs/2402.19474) [![Star](https://img.shields.io/github/stars/OpenGVLab/all-seeing.svg?style=social&label=Star)](https://github.com/OpenGVLab/all-seeing) <!-- 02-24 -->

**2023**

- [**标记集提示激发了 GPT-4V 出色的视觉定位能力**（Set-of-Mark Prompting Unleashes Extraordinary Visual Grounding in GPT-4V） ![Paper][venue-arxiv]](https://arxiv.org/abs/2310.11441) [![Star](https://img.shields.io/github/stars/microsoft/SoM.svg?style=social&label=Star)](https://github.com/microsoft/SoM) <!-- 10-23 -->
- [**PaLM-E：具身多模态语言模型**（PaLM-E: An Embodied Multimodal Language Model） ![Paper][venue-icml]](https://arxiv.org/abs/2303.03378) [![Star](https://img.shields.io/github/stars/kyegomez/PALM-E.svg?style=social&label=Star)](https://github.com/kyegomez/PALM-E) <!-- 03-23 -->

**2022**

- [**视觉空间推理**（Visual Spatial Reasoning） ![Paper][venue-tacl]](https://arxiv.org/abs/2205.00363) [![Star](https://img.shields.io/github/stars/cambridgeltl/visual-spatial-reasoning.svg?style=social&label=Star)](https://github.com/cambridgeltl/visual-spatial-reasoning) <!-- 04-22 -->

<a name="sec-7-3-2"></a>

#### 7.3.2. 基于 VLA 的空间推理

<p align="center">
  <img src="assets/figures/fig-7-22.jpg" width="72%" alt="图 7.22 — 基于 VLA 的空间推理构成感知与行动的闭环：（i）具身输入，（ii）通过自回归、扩散（将 A (K) 逐步去噪至 A (0)）或二者的混合方式生成动作的 VLA 策略，还可选择用强化学习（RL）进一步优化，以及（iii）由控制器执行的动作表征，环境反馈使整个过程形成闭环。">
</p>
<p align="center"><sub><b>图 7.22.</b> 基于 VLA 的空间推理构成感知与行动的闭环：（i）具身输入，（ii）通过自回归、扩散（将 <i>A</i><sub><i>K</i></sub> 逐步去噪至 <i>A</i><sub>0</sub>）或二者的混合方式生成动作的 VLA 策略，还可选择用强化学习（RL）进一步优化，以及（iii）由控制器执行的动作表征，环境反馈使整个过程形成闭环。</sub></p>

**2025**

- [**视觉-语言-动作（VLA）模型：概念、进展、应用与挑战**（Vision-Language-Action (VLA) Models: Concepts, Progress, Applications and Challenges） ![Paper][venue-arxiv]](https://arxiv.org/abs/2505.04769) [![Star](https://img.shields.io/github/stars/Applied-AI-Research-Lab/Vision-Language-Action-Models-Concepts-Progress-Applications-and-Challenges.svg?style=social&label=Star)](https://github.com/Applied-AI-Research-Lab/Vision-Language-Action-Models-Concepts-Progress-Applications-and-Challenges) <!-- 05-25 -->
- [**ForceVLA：利用力感知 MoE 增强 VLA 模型以应对富接触操作**（ForceVLA: Enhancing VLA Models with a Force-aware MoE for Contact-rich Manipulation） ![Paper][venue-neurips]](https://arxiv.org/abs/2505.22159) <!-- 05-25 -->
- [**PointVLA：将 3D 世界注入视觉-语言-动作模型**（PointVLA: Injecting the 3D World Into Vision-Language-Action Models） ![Paper][venue-ra--l]](https://arxiv.org/abs/2503.07511) <!-- 03-25 -->
- [**SafeVLA：通过约束学习迈向视觉-语言-动作模型的安全对齐**（SafeVLA: Towards Safety Alignment of Vision-Language-Action Model via Constrained Learning） ![Paper][venue-neurips]](https://arxiv.org/abs/2503.03480) <!-- 03-25 -->

**2024**

- [**TraceVLA：视觉轨迹提示增强通用机器人策略的时空感知**（TraceVLA: Visual Trace Prompting Enhances Spatial-Temporal Awareness for Generalist Robotic Policies） ![Paper][venue-iclr]](https://arxiv.org/abs/2412.10345) <!-- 12-24 -->
- [**RoboPoint：面向机器人学的空间可供性预测视觉语言模型**（RoboPoint: A Vision-Language Model for Spatial Affordance Prediction for Robotics） ![Paper][venue-corl]](https://arxiv.org/abs/2406.10721) <!-- 06-24 -->
- [**LoTa-Bench：评测具身智能体中以语言为导向的任务规划器**（LoTa-Bench: Benchmarking Language-oriented Task Planners for Embodied Agents） ![Paper][venue-iclr]](https://arxiv.org/abs/2402.08178) [![Star](https://img.shields.io/github/stars/lbaa2022/LLMTaskPlanning.svg?style=social&label=Star)](https://github.com/lbaa2022/LLMTaskPlanning) <!-- 02-24 -->

**2022**

- [**VIMA：基于多模态提示的通用机器人操作**（VIMA: General Robot Manipulation with Multimodal Prompts） ![Paper][venue-icml]](https://arxiv.org/abs/2210.03094) [![Star](https://img.shields.io/github/stars/vimalabs/VIMABench.svg?style=social&label=Star)](https://github.com/vimalabs/VIMABench) <!-- 10-22 -->
- [**SE(3)-DiffusionFields：通过扩散学习用于联合抓取与运动优化的平滑代价函数**（SE(3)-DiffusionFields: Learning smooth cost functions for joint grasp and motion optimization through diffusion） ![Paper][venue-icra]](https://arxiv.org/abs/2209.03855) [![Star](https://img.shields.io/github/stars/robotgradient/grasp_diffusion.svg?style=social&label=Star)](https://github.com/robotgradient/grasp_diffusion) <!-- 09-22 -->

<a name="sec-7-3-3"></a>

#### 7.3.3. 用于空间推理的思维链

<p align="center">
  <img src="assets/figures/fig-7-23.jpg" width="72%" alt="图 7.23 — 空间推理任务（上）与中间轨迹结构（下）。">
</p>
<p align="center"><sub><b>图 7.23.</b> 空间推理任务（上）与中间轨迹结构（下）。</sub></p>

**2026**

- [**思维链会削弱多模态 LLM 的视觉空间推理能力**（Chain-of-Thought Degrades Visual Spatial Reasoning Capabilities of Multimodal LLMs） ![Paper][venue-acl]](https://arxiv.org/abs/2604.16060) <!-- 04-26 -->
- [**通过文本表征引导的推理激发多模态大语言模型的空间推理能力**（Unleashing Spatial Reasoning in Multimodal Large Language Models via Textual Representation Guided Reasoning） ![Paper][venue-acl]](https://arxiv.org/abs/2603.23404) <!-- 03-26 -->
- [**空间思维链：连接理解模型与生成模型，以生成空间推理过程**（Spatial Chain-of-Thought: Bridging Understanding and Generation Models for Spatial Reasoning Generation） ![Paper][venue-arxiv]](https://arxiv.org/abs/2602.11980) <!-- 02-26 -->
- [**ACoT-VLA：面向视觉-语言-动作模型的行动思维链**（ACoT-VLA: Action Chain-of-Thought for Vision-Language-Action Models） ![Paper][venue-cvpr]](https://arxiv.org/abs/2601.11404) [![Star](https://img.shields.io/github/stars/AgibotTech/ACoT-VLA.svg?style=social&label=Star)](https://github.com/AgibotTech/ACoT-VLA) <!-- 01-26 -->

**2025**

- [**通过提示工程缓解大语言模型在路径规划中的空间幻觉**（Mitigating Spatial Hallucination in Large Language Models for Path Planning via Prompt Engineering） ![Paper][venue-paper]](https://doi.org/10.21203/rs.3.rs-4609889/v1) <!-- 25 -->
- [**Nav-R1：具身场景中的推理与导航**（Nav-R1: Reasoning and Navigation in Embodied Scenes） ![Paper][venue-arxiv]](https://arxiv.org/abs/2509.10884) [![Star](https://img.shields.io/github/stars/AIGeeksGroup/Nav-R1.svg?style=social&label=Star)](https://github.com/AIGeeksGroup/Nav-R1) <!-- 09-25 -->
- [**通过思维链提示与强化学习增强视觉语言模型中的空间推理**（Enhancing Spatial Reasoning in Vision-Language Models via Chain-of-Thought Prompting and Reinforcement Learning） ![Paper][venue-arxiv]](https://arxiv.org/abs/2507.13362) [![Star](https://img.shields.io/github/stars/Yvonne511/spatial-vlm-investigator.svg?style=social&label=Star)](https://github.com/Yvonne511/spatial-vlm-investigator) <!-- 07-25 -->
- [**EmbodiedVSR：面向视觉空间任务的动态场景图引导思维链推理**（EmbodiedVSR: Dynamic Scene Graph-Guided Chain-of-Thought Reasoning for Visual Spatial Tasks） ![Paper][venue-arxiv]](https://arxiv.org/abs/2503.11089) <!-- 03-25 -->
- [**CoT-VLA：面向视觉-语言-动作模型的视觉思维链推理**（CoT-VLA: Visual Chain-of-Thought Reasoning for Vision-Language-Action Models） ![Paper][venue-cvpr]](https://arxiv.org/abs/2503.22020) <!-- 03-25 -->

**2024**

- [**NavCoT：通过学习解耦推理提升基于 LLM 的视觉与语言导航**（NavCoT: Boosting LLM-Based Vision-and-Language Navigation via Learning Disentangled Reasoning） ![Paper][venue-tpami]](https://arxiv.org/abs/2403.07376) [![Star](https://img.shields.io/github/stars/expectorlin/NavCoT.svg?style=social&label=Star)](https://github.com/expectorlin/NavCoT) <!-- 03-24 -->

<a name="sec-7-3-4"></a>

#### 7.3.4. 面向空间推理的代码/DSL 生成

<p align="center">
  <img src="assets/figures/fig-7-24.jpg" width="72%" alt="图 7.24 — 面向空间推理的代码或领域特定语言（DSL）生成有两种模式：在理解模式（上）中，计数问题转化为调用感知功能的程序，调用轨迹可供检查。在规划模式（下）中，指令转化为对机器人 API 的调用，执行反馈用于修订程序。">
</p>
<p align="center"><sub><b>图 7.24.</b> 面向空间推理的代码或领域特定语言（DSL）生成有两种模式：在理解模式（上）中，计数问题转化为调用感知功能的程序，调用轨迹可供检查。在规划模式（下）中，指令转化为对机器人 API 的调用，执行反馈用于修订程序。</sub></p>

**2025**

- [**借助动态 API 进行空间推理的视觉智能体 AI**（Visual Agentic AI for Spatial Reasoning with a Dynamic API） ![Paper][venue-cvpr]](https://arxiv.org/abs/2502.06787) [![Star](https://img.shields.io/github/stars/damianomarsili/VADAR.svg?style=social&label=Star)](https://github.com/damianomarsili/VADAR) <!-- 02-25 -->

**2024**

- [**可执行代码动作激发更好的 LLM 智能体**（Executable Code Actions Elicit Better LLM Agents） ![Paper][venue-icml]](https://arxiv.org/abs/2402.01030) [![Star](https://img.shields.io/github/stars/xingyaoww/code-act.svg?style=social&label=Star)](https://github.com/xingyaoww/code-act) <!-- 02-24 -->

**2023**

- [**还剩下什么？基于逻辑增强基础模型的概念定位**（What's Left? Concept Grounding with Logic-Enhanced Foundation Models） ![Paper][venue-neurips]](https://arxiv.org/abs/2310.16035) [![Star](https://img.shields.io/github/stars/joyhsu0504/LEFT.svg?style=social&label=Star)](https://github.com/joyhsu0504/LEFT) <!-- 10-23 -->
- [**LLM-Grounder：以大语言模型为智能体的开放词汇 3D 视觉定位**（LLM-Grounder: Open-Vocabulary 3D Visual Grounding with Large Language Model as an Agent） ![Paper][venue-icra]](https://arxiv.org/abs/2309.12311) [![Star](https://img.shields.io/github/stars/sled-group/chat-with-nerf.svg?style=social&label=Star)](https://github.com/sled-group/chat-with-nerf) <!-- 09-23 -->
- [**Voyager：基于大语言模型的开放式具身智能体**（Voyager: An Open-Ended Embodied Agent with Large Language Models） ![Paper][venue-tmlr]](https://arxiv.org/abs/2305.16291) [![Star](https://img.shields.io/github/stars/MineDojo/Voyager.svg?style=social&label=Star)](https://github.com/MineDojo/Voyager) <!-- 05-23 -->
- [**LERF：语言嵌入辐射场**（LERF: Language Embedded Radiance Fields） ![Paper][venue-iccv]](https://arxiv.org/abs/2303.09553) <!-- 03-23 -->

**2022**

- [**简单开放词汇目标检测**（Simple Open-Vocabulary Object Detection） ![Paper][venue-eccv]](https://doi.org/10.1007/978-3-031-20080-9_42) <!-- 22 -->
- [**OpenScene：基于开放词汇的 3D 场景理解**（OpenScene: 3D Scene Understanding with Open Vocabularies） ![Paper][venue-cvpr]](https://arxiv.org/abs/2211.15654) <!-- 11-22 -->
- [**以代码为策略：用于具身控制的语言模型程序**（Code as Policies: Language Model Programs for Embodied Control） ![Paper][venue-icra]](https://arxiv.org/abs/2209.07753) <!-- 09-22 -->

<a name="sec-7-3-5"></a>

#### 7.3.5. 工具增强推理

<p align="center">
  <img src="assets/figures/fig-7-25.jpg" width="72%" alt="图 7.25 — 工具增强的空间推理通过迭代方式调度黑盒工具：（i）场景、指令与工具目录 𝒯，（ii）LLM/VLM 选择工具 i (t) 和相应参数 q (t)，接收结果 r (t) 并将其追加到历史记录 h (t) 中，重复这一过程直至 STOP，（iii）答案或计划及其工具调用轨迹。">
</p>
<p align="center"><sub><b>图 7.25.</b> 工具增强的空间推理通过迭代方式调度黑盒工具：（i）场景、指令与工具目录 <i>𝒯</i>，（ii）LLM/VLM 选择工具 <i>i</i><sub><i>t</i></sub> 和相应参数 <i>q</i><sub><i>t</i></sub>，接收结果 <i>r</i><sub><i>t</i></sub> 并将其追加到历史记录 <i>h</i><sub><i>t</i></sub> 中，重复这一过程直至 STOP，（iii）答案或计划及其工具调用轨迹。</sub></p>

**2026**

- [**感知、交互、推理：构建用于空间推理的工具增强视觉智能体**（Perceive, Interact, Reason: Building Tool-Augmented Visual Agents for Spatial Reasoning） ![Paper][venue-neurips]](https://arxiv.org/abs/2606.12830) <!-- 06-26 -->
- [**S-Agent：空间工具使用激发空间智能推理**（S-Agent: Spatial Tool-Use Elicits Reasoning for Spatial Intelligence） ![Paper][venue-arxiv]](https://arxiv.org/abs/2606.20515) <!-- 06-26 -->
- [**SpatialClaw：重新思考面向智能体空间推理的动作接口**（SpatialClaw: Rethinking Action Interface for Agentic Spatial Reasoning） ![Paper][venue-arxiv]](https://arxiv.org/abs/2606.13673) [![Star](https://img.shields.io/github/stars/NVlabs/SpatialClaw.svg?style=social&label=Star)](https://github.com/NVlabs/SpatialClaw) <!-- 06-26 -->

**2025**

- [**SpaceTools：通过双交互 RL 实现工具增强空间推理**（SpaceTools: Tool-Augmented Spatial Reasoning via Double Interactive RL） ![Paper][venue-cvpr]](https://arxiv.org/abs/2512.04069) [![Star](https://img.shields.io/github/stars/spacetools/SpaceTools.svg?style=social&label=Star)](https://github.com/spacetools/SpaceTools) <!-- 12-25 -->
- [**Cambrian-S：迈向视频中的空间超感知**（Cambrian-S: Towards Spatial Supersensing in Video） ![Paper][venue-iclr]](https://arxiv.org/abs/2511.04670) [![Star](https://img.shields.io/github/stars/cambrian-mllm/cambrian-s.svg?style=social&label=Star)](https://github.com/cambrian-mllm/cambrian-s) <!-- 11-25 -->
- [**MemoTime：记忆增强时序知识图谱增强大语言模型推理**（MemoTime: Memory-Augmented Temporal Knowledge Graph Enhanced Large Language Model Reasoning） ![Paper][venue-www]](https://arxiv.org/abs/2510.13614) <!-- 10-25 -->
- [**面向基于 LLM 的具身任务完成智能体的计划验证**（Plan Verification for LLM-Based Embodied Task Completion Agents） ![Paper][venue-arxiv]](https://arxiv.org/abs/2509.02761) <!-- 09-25 -->
- [**神经符号人工智能：探索如何提升大语言模型的推理能力**（Neuro-Symbolic Artificial Intelligence: Towards Improving the Reasoning Abilities of Large Language Models） ![Paper][venue-ijcai]](https://arxiv.org/abs/2508.13678) <!-- 08-25 -->
- [**MemOS：面向 AI 系统的记忆操作系统**（MemOS: A Memory OS for AI System） ![Paper][venue-arxiv]](https://arxiv.org/abs/2507.03724) [![Star](https://img.shields.io/github/stars/MemTensor/MemOS.svg?style=social&label=Star)](https://github.com/MemTensor/MemOS) <!-- 07-25 -->
- [**规模扩展及其突破：提升多模态大语言模型的空间推理能力需要新方法**（Scaling and Beyond: Advancing Spatial Reasoning in MLLMs Requires New Recipes） ![Paper][venue-arxiv]](https://arxiv.org/abs/2504.15037) <!-- 04-25 -->
- [**面向社交机器人导航的多智能体 LLM Actor-Critic 框架**（Multi-Agent LLM Actor-Critic Framework for Social Robot Navigation） ![Paper][venue-arxiv]](https://arxiv.org/abs/2503.09758) <!-- 03-25 -->
- [**STMA：面向长时程具身任务规划的时空记忆智能体**（STMA: A Spatio-Temporal Memory Agent for Long-Horizon Embodied Task Planning） ![Paper][venue-arxiv]](https://arxiv.org/abs/2502.10177) <!-- 02-25 -->

**2024**

- [**ReMEmbR：为机器人导航构建并推理长时程时空记忆**（ReMEmbR: Building and Reasoning Over Long-Horizon Spatio-Temporal Memory for Robot Navigation） ![Paper][venue-icra]](https://arxiv.org/abs/2409.13682) [![Star](https://img.shields.io/github/stars/NVIDIA-AI-IOT/remembr.svg?style=social&label=Star)](https://github.com/NVIDIA-AI-IOT/remembr) <!-- 09-24 -->
- [**Visual Sketchpad：将草图作为多模态语言模型的视觉思维链**（Visual Sketchpad: Sketching as a Visual Chain of Thought for Multimodal Language Models） ![Paper][venue-neurips]](https://arxiv.org/abs/2406.09403) <!-- 06-24 -->

**2023**

- [**VoxPoser：利用语言模型构建用于机器人操作的可组合 3D 价值图**（VoxPoser: Composable 3D Value Maps for Robotic Manipulation with Language Models） ![Paper][venue-corl]](https://arxiv.org/abs/2307.05973) [![Star](https://img.shields.io/github/stars/huangwl18/VoxPoser.svg?style=social&label=Star)](https://github.com/huangwl18/VoxPoser) <!-- 07-23 -->

**2022**

- [**按我能做的去做，而非按我说的去做：将语言与机器人的可供性相联系**（Do As I Can, Not As I Say: Grounding Language in Robotic Affordances） ![Paper][venue-corl]](https://arxiv.org/abs/2204.01691) [![Star](https://img.shields.io/github/stars/Cassie-Lim/saycan.svg?style=social&label=Star)](https://github.com/Cassie-Lim/saycan) <!-- 04-22 -->

<a name="sec-7-3-6"></a>

#### 7.3.6. 检索与记忆增强的空间推理

<p align="center">
  <img src="assets/figures/fig-7-26.jpg" width="72%" alt="图 7.26 — 检索与记忆增强的空间推理：（i）查询和由向量记录、空间场景图及情节档案组成的记忆库，（ii）通过空间 RAG、动态 3D 场景图或分层记忆进行检索与更新，（iii）可供选择的不同输出形式，这些结果并非由同一次查询共同产生。">
</p>
<p align="center"><sub><b>图 7.26.</b> 检索与记忆增强的空间推理：（i）查询和由向量记录、空间场景图及情节档案组成的记忆库，（ii）通过空间 RAG、动态 3D 场景图或分层记忆进行检索与更新，（iii）可供选择的不同输出形式，这些结果并非由同一次查询共同产生。</sub></p>

**2025**

- [**3D-Mem：面向具身探索与推理的 3D 场景记忆**（3D-Mem: 3D Scene Memory for Embodied Exploration and Reasoning） ![Paper][venue-cvpr]](https://openaccess.thecvf.com/content/CVPR2025/html/Yang_3D-Mem_3D_Scene_Memory_for_Embodied_Exploration_and_Reasoning_CVPR_2025_paper.html) <!-- 25 -->
- [**从视觉到几何：面向序列化具身 MLLM 推理与探索的 3D 空间记忆**（Vision to Geometry: 3D Spatial Memory for Sequential Embodied MLLM Reasoning and Exploration） ![Paper][venue-neurips]](https://arxiv.org/abs/2512.02458) <!-- 12-25 -->
- [**面向空间推理的视觉语言记忆**（Vision-Language Memory for Spatial Reasoning） ![Paper][venue-eccv]](https://arxiv.org/abs/2511.20644) <!-- 11-25 -->
- [**Meta-Memory：检索与整合语义-空间记忆以用于机器人空间推理**（Meta-Memory: Retrieving and Integrating Semantic-Spatial Memories for Robot Spatial Reasoning） ![Paper][venue-arxiv]](https://arxiv.org/abs/2509.20754) <!-- 09-25 -->
- [**GoViG：通过多模态推理生成目标条件视觉导航指令**（GoViG: Goal-Conditioned Visual Navigation Instruction Generation via Multimodal Reasoning） ![Paper][venue-acl]](https://arxiv.org/abs/2508.09547) [![Star](https://img.shields.io/github/stars/UWMILab/GoViG.svg?style=social&label=Star)](https://github.com/UWMILab/GoViG) <!-- 08-25 -->
- [**RoboMemory：面向物理具身系统中交互式环境学习的类脑多记忆智能体框架**（RoboMemory: A Brain-inspired Multi-memory Agentic Framework for Interactive Environmental Learning in Physical Embodied Systems） ![Paper][venue-corl]](https://arxiv.org/abs/2508.01415) <!-- 08-25 -->
- [**SpaCE-10：面向组合式空间智能的多模态大语言模型综合基准**（SpaCE-10: A Comprehensive Benchmark for Multimodal Large Language Models in Compositional Spatial Intelligence） ![Paper][venue-iclr]](https://arxiv.org/abs/2506.07966) [![Star](https://img.shields.io/github/stars/VisionXLab/SpaCE-10.svg?style=social&label=Star)](https://github.com/VisionXLab/SpaCE-10) <!-- 06-25 -->
- [**3DLLM-Mem：面向具身 3D 大语言模型的长期时空记忆**（3DLLM-Mem: Long-Term Spatial-Temporal Memory for Embodied 3D Large Language Model） ![Paper][venue-neurips]](https://arxiv.org/abs/2505.22657) <!-- 05-25 -->
- [**SITE：迈向空间智能的全面评估**（SITE: Towards Spatial Intelligence Thorough Evaluation） ![Paper][venue-iccv]](https://arxiv.org/abs/2505.05456) <!-- 05-25 -->
- [**Spatial-RAG：面向真实世界地理空间推理问题的空间检索增强生成**（Spatial-RAG: Spatial Retrieval Augmented Generation for Real-World Geospatial Reasoning Questions） ![Paper][venue-acl]](https://arxiv.org/abs/2502.18470) <!-- 02-25 -->
- [**EmbodiedBench：面向视觉驱动具身智能体的多模态大语言模型综合基准测试**（EmbodiedBench: Comprehensive Benchmarking Multi-modal Large Language Models for Vision-Driven Embodied Agents） ![Paper][venue-icml]](https://arxiv.org/abs/2502.09560) [![Star](https://img.shields.io/github/stars/EmbodiedBench/EmbodiedBench.svg?style=social&label=Star)](https://github.com/EmbodiedBench/EmbodiedBench) <!-- 02-25 -->
- [**NavRAG：通过检索增强 LLM 生成具身导航的用户需求指令**（NavRAG: Generating User Demand Instructions for Embodied Navigation through Retrieval-Augmented LLM） ![Paper][venue-acl]](https://arxiv.org/abs/2502.11142) [![Star](https://img.shields.io/github/stars/MrZihan/NavRAG.svg?style=social&label=Star)](https://github.com/MrZihan/NavRAG) <!-- 02-25 -->

**2024**

- [**VisRAG：面向多模态文档的基于视觉的检索增强生成**（VisRAG: Vision-based Retrieval-augmented Generation on Multi-modality Documents） ![Paper][venue-iclr]](https://arxiv.org/abs/2410.10594) [![Star](https://img.shields.io/github/stars/OpenBMB/VisRAG.svg?style=social&label=Star)](https://github.com/OpenBMB/VisRAG) <!-- 10-24 -->

<a name="sec-7-3-7"></a>

#### 7.3.7. 基于智能体的空间推理

<p align="center">
  <img src="assets/figures/fig-7-27.jpg" width="72%" alt="图 7.27 — 作为闭环编排的智能体式空间推理">
</p>
<p align="center"><sub><b>图 7.27.</b> 基于智能体的空间推理采用闭环编排方式。上图展示（i）指令、观测、机器人状态、工具和记忆，（ii）在规划核心 <i>𝒫</i> 与策略 π 控制下的“感知–推理–行动–反思”循环，以及（iii）相互补充但不同时出现的输出形式，其中门的状态序列是预测结果，在台面上查找失败则是另一个步骤的反馈。</sub></p>

**2026**

- [**空间中的人：以人为中心的动态空间推理能力评测**（Humans in Space: Benchmarking Dynamic Human-Grounded Spatial Reasoning） ![Paper][venue-arxiv]](https://arxiv.org/abs/2612.00948) [![Star](https://img.shields.io/github/stars/fleurs03/humans-in-space.svg?style=social&label=Star)](https://github.com/fleurs03/humans-in-space) <!-- 12-26 -->
- [**World Pilot：利用世界-动作先验引导视觉-语言-动作模型**（World Pilot: Steering Vision-Language-Action Models with World-Action Priors） ![Paper][venue-arxiv]](https://arxiv.org/abs/2606.12403) [![Star](https://img.shields.io/github/stars/ZefuLin/WorldPilot.svg?style=social&label=Star)](https://github.com/ZefuLin/WorldPilot) <!-- 06-26 -->
- [**面向统一世界建模、语言推理与动作合成的世界-语言-动作模型**（World-Language-Action Model for Unified World Modeling, Language Reasoning, and Action Synthesis） ![Paper][venue-arxiv]](https://arxiv.org/abs/2606.05979) <!-- 06-26 -->

**2025**

- [**Genie 3：世界模型的新前沿**（Genie 3: A New Frontier for World Models） ![Paper][venue-google-deepmind]](https://deepmind.google/blog/genie-3-a-new-frontier-for-world-models/) <!-- 25 -->
- [**Spatial457：面向大型多模态模型 6D 空间推理的诊断基准**（Spatial457: A Diagnostic Benchmark for 6D Spatial Reasoning of Large Mutimodal Models） ![Paper][venue-cvpr]](https://openaccess.thecvf.com/content/CVPR2025/html/Wang_Spatial457_A_Diagnostic_Benchmark_for_6D_Spatial_Reasoning_of_Large_CVPR_2025_paper.html) <!-- 25 -->
- [**TIR-Bench：借助图像进行思考的智能体推理综合评测基准**（TIR-Bench: A Comprehensive Benchmark for Agentic Thinking-with-Images Reasoning） ![Paper][venue-eccv]](https://arxiv.org/abs/2511.01833) [![Star](https://img.shields.io/github/stars/agents-x-project/TIR-Bench.svg?style=social&label=Star)](https://github.com/agents-x-project/TIR-Bench) <!-- 11-25 -->
- [**DSI-Bench：动态空间智能基准**（DSI-Bench: A Benchmark for Dynamic Spatial Intelligence） ![Paper][venue-arxiv]](https://arxiv.org/abs/2510.18873) <!-- 10-25 -->
- [**Spatial-DISE：评估视觉语言模型空间推理的统一基准**（Spatial-DISE: A Unified Benchmark for Evaluating Spatial Reasoning in Vision-Language Models） ![Paper][venue-iclr]](https://arxiv.org/abs/2510.13394) [![Star](https://img.shields.io/github/stars/shinmohuang/SpatialDise.svg?style=social&label=Star)](https://github.com/shinmohuang/SpatialDise) <!-- 10-25 -->
- [**利用视觉语言世界模型进行推理式规划**（Planning with Reasoning using Vision Language World Model） ![Paper][venue-arxiv]](https://arxiv.org/abs/2509.02722) <!-- 09-25 -->
- [**Embodied-R1：面向通用机器人操作的强化具身推理**（Embodied-R1: Reinforced Embodied Reasoning for General Robotic Manipulation） ![Paper][venue-iclr]](https://arxiv.org/abs/2508.13998) <!-- 08-25 -->
- [**VLM4D：迈向视觉语言模型中的时空感知**（VLM4D: Towards Spatiotemporal Awareness in Vision Language Models） ![Paper][venue-iccv]](https://arxiv.org/abs/2508.02095) <!-- 08-25 -->
- [**InternSpatial：面向视觉语言模型空间推理的综合数据集**（InternSpatial: A Comprehensive Dataset for Spatial Reasoning in Vision-Language Models） ![Paper][venue-iclr]](https://arxiv.org/abs/2506.18385) <!-- 06-25 -->
- [**OmniSpatial：迈向视觉语言模型的综合空间推理基准**（OmniSpatial: Towards Comprehensive Spatial Reasoning Benchmark for Vision Language Models） ![Paper][venue-iclr]](https://arxiv.org/abs/2506.03135) [![Star](https://img.shields.io/github/stars/qizekun/OmniSpatial.svg?style=social&label=Star)](https://github.com/qizekun/OmniSpatial) <!-- 06-25 -->
- [**MMSI-Bench：多图像空间智能基准**（MMSI-Bench: A Benchmark for Multi-Image Spatial Intelligence） ![Paper][venue-iclr]](https://arxiv.org/abs/2505.23764) <!-- 05-25 -->
- [**从另一视角观察：评估 MLLM 的多视角理解**（Seeing from Another Perspective: Evaluating Multi-View Understanding in MLLMs） ![Paper][venue-aaai]](https://arxiv.org/abs/2504.15280) [![Star](https://img.shields.io/github/stars/Chenyu-Wang567/All-Angles-Bench.svg?style=social&label=Star)](https://github.com/Chenyu-Wang567/All-Angles-Bench) <!-- 04-25 -->
- [**Open3D-VQA：面向开放空间中多模态大语言模型综合空间推理的基准**（Open3D-VQA: A Benchmark for Comprehensive Spatial Reasoning with Multimodal Large Language Model in Open Space） ![Paper][venue-arxiv]](https://arxiv.org/abs/2503.11094) [![Star](https://img.shields.io/github/stars/EmbodiedCity/Open3D-VQA.code.svg?style=social&label=Star)](https://github.com/EmbodiedCity/Open3D-VQA.code) <!-- 03-25 -->
- [**STI-Bench：MLLM 是否已准备好实现精确的时空世界理解？**（STI-Bench: Are MLLMs Ready for Precise Spatial-Temporal World Understanding?） ![Paper][venue-iccv]](https://arxiv.org/abs/2503.23765) <!-- 03-25 -->
- [**iVISPAR：面向 VLM 的交互式视觉空间推理基准**（iVISPAR - An Interactive Visual-Spatial Reasoning Benchmark for VLMs） ![Paper][venue-emnlp]](https://arxiv.org/abs/2502.03214) [![Star](https://img.shields.io/github/stars/SharkyBamboozle/iVISPAR.svg?style=social&label=Star)](https://github.com/SharkyBamboozle/iVISPAR) <!-- 02-25 -->
- [**SpatialCoT：通过坐标对齐与思维链推进面向具身任务规划的空间推理**（SpatialCoT: Advancing Spatial Reasoning through Coordinate Alignment and Chain-of-Thought for Embodied Task Planning） ![Paper][venue-arxiv]](https://arxiv.org/abs/2501.10074) <!-- 01-25 -->

**2024**

- [**在空间中思考：多模态大语言模型如何看见、记忆与回忆空间**（Thinking in Space: How Multimodal Large Language Models See, Remember, and Recall Spaces） ![Paper][venue-cvpr]](https://arxiv.org/abs/2412.14171) [![Star](https://img.shields.io/github/stars/vision-x-nyu/thinking-in-space.svg?style=social&label=Star)](https://github.com/vision-x-nyu/thinking-in-space) <!-- 12-24 -->

**2023**

- [**RT-2：视觉-语言-动作模型将网络知识迁移至机器人控制**（RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control） ![Paper][venue-corl]](https://arxiv.org/abs/2307.15818) <!-- 07-23 -->
- [**描述、解释、规划与选择：基于大语言模型的交互式规划赋能开放世界多任务智能体**（Describe, Explain, Plan and Select: Interactive Planning with Large Language Models Enables Open-World Multi-Task Agents） ![Paper][venue-neurips]](https://arxiv.org/abs/2302.01560) [![Star](https://img.shields.io/github/stars/CraftJarvis/MC-Planner.svg?style=social&label=Star)](https://github.com/CraftJarvis/MC-Planner) <!-- 02-23 -->
- [**通过世界模型掌握多样化领域**（Mastering Diverse Domains through World Models） ![Paper][venue-arxiv]](https://arxiv.org/abs/2301.04104) [![Star](https://img.shields.io/github/stars/danijar/dreamerv3.svg?style=social&label=Star)](https://github.com/danijar/dreamerv3) <!-- 01-23 -->

<a name="sec-7-3-8"></a>

#### 7.3.8. 基于世界模型的空间推理

<p align="center">
  <img src="assets/figures/fig-7-28.jpg" width="72%" alt="图 7.28 — 从工具使用的角度理解基于世界模型的空间推理：（i）空间查询 q，附带上下文 c 和可选的动作序列 a (0:T−1)，（ii）预训练的世界模型（按第 8.6 节所述构建与训练），其预测反馈 f 有四种可能彼此交叉的形式，即（a）未来观测、（b）未来状态、（c）以动作为条件的轨迹和（d）预测性潜变量，以及（iii）读出结果 y = g(c, f)，给出推断出的关系（理解任务）或选定的方案（规划任务）。">
</p>
<p align="center"><sub><b>图 7.28.</b> 从工具使用的角度理解基于世界模型的空间推理：（i）空间查询 <i>q</i>，附带上下文 <i>c</i> 和可选的动作序列 <i>a</i><sub>0:<i>T</i>−1</sub>，（ii）预训练的世界模型（按第 8.6 节所述构建与训练），其预测反馈 <i>f</i> 有四种可能彼此交叉的形式，即（a）未来观测、（b）未来状态、（c）以动作为条件的轨迹和（d）预测性潜变量，以及（iii）读出结果 <i>y</i> = <i>g</i>(<i>c</i>, <i>f</i>)，给出推断出的关系（理解任务）或选定的方案（规划任务）。</sub></p>

**2026**

- [**从词语到世界：大语言模型能否成为基于文本的隐式世界模型？**（From Word to World: Can Large Language Models be Implicit Text-based World Models?） ![Paper][venue-acl]](https://aclanthology.org/2026.acl-long.366/) [![Star](https://img.shields.io/github/stars/X1AOX1A/Word2World.svg?style=social&label=Star)](https://github.com/X1AOX1A/Word2World) <!-- 26 -->
- [**World2VLM：将世界模型的想象能力蒸馏到视觉语言模型中，用于动态空间推理**（World2VLM: Distilling World Model Imagination into VLMs for Dynamic Spatial Reasoning） ![Paper][venue-arxiv]](https://arxiv.org/abs/2604.26934) [![Star](https://img.shields.io/github/stars/WanyueZhang-ai/World2VLM.svg?style=social&label=Star)](https://github.com/WanyueZhang-ai/World2VLM) <!-- 04-26 -->
- [**何时想象、想象多少：利用世界模型为视觉空间推理自适应地扩展测试时计算量**（When and How Much to Imagine: Adaptive Test-Time Scaling with World Models for Visual Spatial Reasoning） ![Paper][venue-arxiv]](https://arxiv.org/abs/2602.08236) <!-- 02-26 -->

**2025**

- [**通过测试时扩展探究世界模型对空间推理的有效性**（Probing the effectiveness of World Models for Spatial Reasoning through Test-time Scaling） ![Paper][venue-arxiv]](https://arxiv.org/abs/2512.05809) [![Star](https://img.shields.io/github/stars/chandar-lab/visa-for-mindjourney.svg?style=social&label=Star)](https://github.com/chandar-lab/visa-for-mindjourney) <!-- 12-25 -->
- [**SpatialDreamer：通过主动心理意象激励空间推理**（SpatialDreamer: Incentivizing Spatial Reasoning via Active Mental Imagery） ![Paper][venue-arxiv]](https://arxiv.org/abs/2512.07733) <!-- 12-25 -->
- [**VL-JEPA：面向视觉-语言的联合嵌入预测架构**（VL-JEPA: Joint Embedding Predictive Architecture for Vision-language） ![Paper][venue-iclr]](https://arxiv.org/abs/2512.10942) <!-- 12-25 -->
- [**用 3D 思考：基于几何想象从有限视角进行空间推理**（Think with 3D: Geometric Imagination Grounded Spatial Reasoning from Limited Views） ![Paper][venue-cvpr]](https://arxiv.org/abs/2510.18632) [![Star](https://img.shields.io/github/stars/zhangquanchen/3DThinker.svg?style=social&label=Star)](https://github.com/zhangquanchen/3DThinker) <!-- 10-25 -->
- [**VAGEN：为多轮 VLM 智能体强化世界模型推理**（VAGEN: Reinforcing World Model Reasoning for Multi-Turn VLM Agents） ![Paper][venue-neurips]](https://arxiv.org/abs/2510.16907) [![Star](https://img.shields.io/github/stars/mll-lab-nu/VAGEN.svg?style=social&label=Star)](https://github.com/mll-lab-nu/VAGEN) <!-- 10-25 -->
- [**DreamArt：从单张图像生成可交互的铰接物体**（DreamArt: Generating Interactable Articulated Objects from a Single Image） ![Paper][venue-arxiv]](https://arxiv.org/abs/2507.05763) <!-- 07-25 -->
- [**V-JEPA 2：自监督视频模型使理解、预测与规划成为可能**（V-JEPA 2: Self-Supervised Video Models Enable Understanding, Prediction and Planning） ![Paper][venue-arxiv]](https://arxiv.org/abs/2506.09985) [![Star](https://img.shields.io/github/stars/facebookresearch/vjepa2.svg?style=social&label=Star)](https://github.com/facebookresearch/vjepa2) <!-- 06-25 -->
- [**VMem：利用以面元为索引的视图记忆生成一致的交互式视频场景**（VMem: Consistent Interactive Video Scene Generation with Surfel-Indexed View Memory） ![Paper][venue-iccv]](https://arxiv.org/abs/2506.18903) [![Star](https://img.shields.io/github/stars/runjiali-rl/vmem.svg?style=social&label=Star)](https://github.com/runjiali-rl/vmem) <!-- 06-25 -->
- [**DreamGen：通过视频世界模型释放机器人学习中的泛化能力**（DreamGen: Unlocking Generalization in Robot Learning through Video World Models） ![Paper][venue-arxiv]](https://arxiv.org/abs/2505.12705) [![Star](https://img.shields.io/github/stars/NVIDIA/GR00T-Dreams.svg?style=social&label=Star)](https://github.com/NVIDIA/GR00T-Dreams) <!-- 05-25 -->
- [**Force Prompting：视频生成模型能够学习并泛化基于物理的控制信号**（Force Prompting: Video Generation Models Can Learn And Generalize Physics-based Control Signals） ![Paper][venue-neurips]](https://arxiv.org/abs/2505.19386) [![Star](https://img.shields.io/github/stars/brown-palm/force-prompting.svg?style=social&label=Star)](https://github.com/brown-palm/force-prompting) <!-- 05-25 -->
- [**学习 3D 持久具身世界模型**（Learning 3D Persistent Embodied World Models） ![Paper][venue-neurips]](https://arxiv.org/abs/2505.05495) <!-- 05-25 -->
- [**TesserAct：学习 4D 具身世界模型**（TesserAct: Learning 4D Embodied World Models） ![Paper][venue-iccv]](https://arxiv.org/abs/2504.20995) <!-- 04-25 -->
- [**让那个物体部件动起来（ATOP）：通过文本和运动个性化实现 3D 部件的关节运动**（Articulate That Object Part (ATOP): 3D Part Articulation via Text and Motion Personalization） ![Paper][venue-arxiv]](https://arxiv.org/abs/2502.07278) <!-- 02-25 -->

**2023**

- [**利用联合嵌入预测架构从图像中进行自监督学习**（Self-Supervised Learning from Images with a Joint-Embedding Predictive Architecture） ![Paper][venue-cvpr]](https://arxiv.org/abs/2301.08243) [![Star](https://img.shields.io/github/stars/facebookresearch/ijepa.svg?style=social&label=Star)](https://github.com/facebookresearch/ijepa) <!-- 01-23 -->

<a name="sec-7-4"></a>

### 7.4. 混合空间推理

<p align="center">
  <img src="assets/figures/fig-7-30.jpg" width="72%" alt="图 7.30 — 智能体混合编排模式示意图：以基础模型为核心的控制器在“感知–推理–行动–反思”的闭环中动态选择感知、世界建模、符号推理、记忆和行动工具。">
</p>
<p align="center"><sub><b>图 7.30.</b> 智能体混合编排模式示意图：以基础模型为核心的控制器在“感知–推理–行动–反思”的闭环中动态选择感知、世界建模、符号推理、记忆和行动工具。</sub></p>

**2025**

- [**迈向长时程视觉-语言-动作系统：推理、行动与记忆**（Towards Long-Horizon Vision-Language-Action System: Reasoning, Acting and Memory） ![Paper][venue-iccv]](https://doi.org/10.1109/ICCV51701.2025.00643) <!-- 25 -->
- [**DrawingBench：通过基于鼠标的绘图任务评估大语言模型的空间推理与 UI 交互能力**（DrawingBench: Evaluating Spatial Reasoning and UI Interaction Capabilities of Large Language Models through Mouse-Based Drawing Tasks） ![Paper][venue-arxiv]](https://arxiv.org/abs/2512.01174) [![Star](https://img.shields.io/github/stars/hyunjun1121/DrawingBench.svg?style=social&label=Star)](https://github.com/hyunjun1121/DrawingBench) <!-- 12-25 -->
- [**分割中的神经符号空间推理**（Neuro-Symbolic Spatial Reasoning in Segmentation） ![Paper][venue-arxiv]](https://arxiv.org/abs/2510.15841) <!-- 10-25 -->
- [**当心智遇见空间：从神经科学启发的视角重新思考智能体的空间智能**（Mind Meets Space: Rethinking Agentic Spatial Intelligence from a Neuroscience-inspired Perspective） ![Paper][venue-arxiv]](https://arxiv.org/abs/2509.09154) <!-- 09-25 -->
- [**ChronoLLM：定制语言模型以生成基于物理的仿真代码**（ChronoLLM: Customizing Language Models for Physics-Based Simulation Code Generation） ![Paper][venue-arxiv]](https://arxiv.org/abs/2508.13975) <!-- 08-25 -->
- [**MSNav：融合动态记忆与 LLM 空间推理的零样本视觉-语言导航**（MSNav: Zero-Shot Vision-and-Language Navigation with Dynamic Memory and LLM Spatial Reasoning） ![Paper][venue-arxiv]](https://arxiv.org/abs/2508.16654) <!-- 08-25 -->
- [**看见、说出、完成：用于生成组合式图表的智能体系统**（See it. Say it. Sorted: Agentic System for Compositional Diagram Generation） ![Paper][venue-arxiv]](https://arxiv.org/abs/2508.15222) [![Star](https://img.shields.io/github/stars/hantaoZhangrichard/see_it_say_it_sorted.svg?style=social&label=Star)](https://github.com/hantaoZhangrichard/see_it_say_it_sorted) <!-- 08-25 -->
- [**Embodied-R：通过强化学习激活基础模型具身空间推理的协作框架**（Embodied-R: Collaborative Framework for Activating Embodied Spatial Reasoning in Foundation Models via Reinforcement Learning） ![Paper][venue-acmmm]](https://arxiv.org/abs/2504.12680) [![Star](https://img.shields.io/github/stars/EmbodiedCity/Embodied-R.code.svg?style=social&label=Star)](https://github.com/EmbodiedCity/Embodied-R.code) <!-- 04-25 -->
- [**PhysVLM：使视觉语言模型理解机器人物理可达性**（PhysVLM: Enabling Visual Language Models to Understand Robotic Physical Reachability） ![Paper][venue-cvpr]](https://arxiv.org/abs/2503.08481) [![Star](https://img.shields.io/github/stars/jetteezhou/PhysVLM.svg?style=social&label=Star)](https://github.com/jetteezhou/PhysVLM) <!-- 03-25 -->

**2024**

- [**LLMPhy：结合大语言模型与物理引擎实现参数可辨识的物理推理**（LLMPhy: Parameter-Identifiable Physical Reasoning Combining Large Language Models and Physics Engines） ![Paper][venue-arxiv]](https://arxiv.org/abs/2411.08027) <!-- 11-24 -->

<a name="sec-7-5"></a>

### 7.5. 空间推理评测基准

**侧重物理的空间推理**

| 基准 | 年份 | 数量 | 模态 | 视角数量 | 观察视角 | 数据来源 | 任务 |
|:--|:--:|:--|:--|:--|:--|:--|:--|
| [IntPhys](https://arxiv.org/abs/1803.07616) · [代码](https://github.com/rronan/IntPhys-Baselines) | 2018 | 15k / 4.3k | 3D | 单视角 | 第三人称视角 | 合成 | 违背预期（VoE）合理性判断 |
| [IntPhys 2](https://arxiv.org/abs/2506.09849) | 2025 | 1,416 | 3D | 单视角 | 第三人称视角 | 合成 | 违背预期（VoE）合理性判断 |
| [Physion](https://arxiv.org/abs/2106.08261) | 2021 | ≈1.2k | 3D | 单视角 | 第三人称视角 | 合成 | 物理预测 / 选择 |
| [Physion++](https://arxiv.org/abs/2306.15668) | 2023 | ≈10k | 3D | 单视角 | 第三人称视角 | 合成 | 物理预测 / 选择 |
| [Physical Concepts Dataset](https://doi.org/10.1038/s41562-022-01394-8) | 2022 | 300k | 3D | 单视角 | 第三人称视角 | 合成 | 分类 |
| [Physics-IQ](https://arxiv.org/abs/2501.09038) · [代码](https://github.com/google-deepmind/physics-IQ-benchmark) | 2025 | 396 | 视频 | 单视角 | 第三人称视角 | 真实 | 生成式物理预测 |
| [SPhyR](https://arxiv.org/abs/2505.16048) | 2025 | 1,296 | 图像 | 单视角 | 未说明 | 合成 | 物理预测 / 补全 |

**基于视觉的空间推理**

| 基准 | 年份 | 数量 | 模态 | 视角数量 | 观察视角 | 数据来源 | 任务 |
|:--|:--:|:--|:--|:--|:--|:--|:--|
| [CLEVR](https://arxiv.org/abs/1612.06890) | 2017 | 853k | 图像 | 单视角 | 第三人称视角 | 仿真 | 视觉问答 |
| [VSR](https://arxiv.org/abs/2205.00363) · [代码](https://github.com/cambridgeltl/visual-spatial-reasoning) | 2023 | 10,972 | 图像 | 单视角 | 第三人称视角 | 真实 | 视觉问答 |
| [What's Up](https://arxiv.org/abs/2310.19785) · [代码](https://github.com/amitakamath/whatsup_vlms) | 2023 | ≈8,000 | 图像 | 单视角 | 第三人称视角 | 真实 | 视觉问答 |
| [RocketScience](https://arxiv.org/abs/2509.02175) · [代码](https://github.com/nilshoehing/rocketscience) | 2025 | 482 | 图像 | 单视角 | 第三人称视角 | 真实 | 视觉问答 |
| [SpaRE](https://arxiv.org/abs/2504.20648) | 2025 | 3.4M | 图像 | 单视角 | 第三人称视角 | 真实/仿真 | 视觉问答 |
| [RealWorldQA](https://x.ai/news/grok-1.5v) | 2024 | 765 | 图像 | 单视角 | 第一人称视角 | 真实 | 视觉问答 |
| [3DSRBench](https://arxiv.org/abs/2412.07825) | 2025 | 2,772 | 图像 | 单视角 | 第三人称视角 | 真实/仿真 | 视觉问答 |
| [InternSpatial-Bench](https://arxiv.org/abs/2506.18385) | 2025 | 6,008 | 图像 | 单视角 | 第三人称视角 | 真实 | 视觉问答 |
| [OmniSpatial](https://arxiv.org/abs/2506.03135) · [代码](https://github.com/qizekun/OmniSpatial) | 2025 | ≈8,400 | 图像 | 单视角 | 第一人称视角 / 第三人称视角 | 真实 | 视觉问答 |
| [Spatial457](https://openaccess.thecvf.com/content/CVPR2025/html/Wang_Spatial457_A_Diagnostic_Benchmark_for_6D_Spatial_Reasoning_of_Large_CVPR_2025_paper.html) | 2025 | 23,752 | 图像 | 单视角 | 未说明 | 真实 | 视觉问答 |
| [All-Angles Bench](https://arxiv.org/abs/2504.15280) · [代码](https://github.com/Chenyu-Wang567/All-Angles-Bench) | 2025 | ≈2,100 | 图像 | 多视角 | 未说明 | 真实 | 视觉问答 |
| [EmbSpatial-Bench](https://arxiv.org/abs/2406.05756) | 2024 | 3,640 | 图像 | 单视角 | 第一人称视角 | 真实 | 视觉问答 |
| [MMSI-Bench](https://arxiv.org/abs/2505.23764) | 2025 | 1,000 | 图像 | 多视角 | 未说明 | 真实 | 视觉问答 |
| [MindCube](https://arxiv.org/abs/2506.21458) · [代码](https://github.com/mll-lab-nu/MindCube) | 2025 | 21,154 | 图像 | 多视角 | 未说明 | 仿真 | 视觉问答 |
| [BLINK](https://arxiv.org/abs/2404.12390) | 2024 | 3,807 | 图像 | 单视角 | 第三人称视角 | 真实 | 视觉问答 |
| [NuScenes-SpatialQA](https://arxiv.org/abs/2504.03164) | 2025 | 3.3M+ | 视频 | 单视角 / 多视角 | 第一人称视角 / 第三人称视角 | 真实 | 视觉问答 |
| [VSI-Bench](https://arxiv.org/abs/2412.14171) · [代码](https://github.com/vision-x-nyu/thinking-in-space) | 2025 | 5,130 | 视频 | 单视角 | 第一人称视角 | 真实 | 视觉问答 |
| [HiSpace](https://arxiv.org/abs/2612.00948) · [代码](https://github.com/fleurs03/humans-in-space) | 2026 | 6,000 | 视频 | 单视角 | 第三人称视角 | 真实 | 视觉问答 |
| [VLM4D](https://arxiv.org/abs/2508.02095) | 2025 | ≈1,800 | 视频 | 单视角 | 第一人称视角 / 第三人称视角 | 真实 | 视觉问答 |
| [STI-Bench](https://arxiv.org/abs/2503.23765) | 2025 | 2,064 | 视频 | 单视角 | 第一人称视角 / 第三人称视角 | 真实 | 视觉问答 |
| [DSI-Bench](https://arxiv.org/abs/2510.18873) | 2025 | ≈1,700 | 视频 | 单视角 | 未说明 | 真实 | 视觉问答 |
| [SITE](https://arxiv.org/abs/2505.05456) | 2025 | 8,068 | 视频 | 单视角 | 未说明 | 真实/仿真 | 视觉问答 |
| [RoboSpatial](https://arxiv.org/abs/2411.16537) | 2025 | 3M | 图像/3D | 单视角 | 第一人称视角 | 真实/仿真 | 视觉问答 |
| [OSD](https://arxiv.org/abs/2406.01584) | 2024 | 未说明 | 图像 | 单视角 | 第三人称视角 | 真实 | 视觉问答 |
| [SpatialVLM](https://arxiv.org/abs/2401.12168) | 2024 | 2B | 图像 | 单视角 | 第三人称视角 | 真实/仿真 | 视觉问答 |
| [ProVision](https://arxiv.org/abs/2412.07012) · [代码](https://github.com/JieyuZ2/ProVision) | 2024 | 65k | 图像 | 单视角 | 第三人称视角 | 仿真 | 视觉问答 |
| [WhatIsWhere](https://www.ijcai.org/Abstract/16/483) | 2016 | 6,000 | 图像 | 单视角 | 第三人称视角 | 真实 | 视觉问答 |
| [SURDS](https://arxiv.org/abs/2411.13112) · [代码](https://github.com/XiandaGuo/Drive-MLLM) | 2024 | 9,250 | 图像 | 单视角 | 第一人称视角 | 真实 | 视觉问答 |
| [EarthSpatialBench](https://arxiv.org/abs/2602.15918) | 2026 | 325k+ | 图像 | 单视角 | 第三人称视角 | 真实 | 视觉问答 |
| [PureSpace](https://doi.org/10.1109/cvprf71909.2026.00194) | 2026 | 1,200 | 图像 | 单视角 | 未说明 | 仿真 | 视觉问答 |
| [SAT](https://arxiv.org/abs/2412.07755) | 2025 | 175k / 150 | 图像 | 多视角 | 第一人称视角 / 第三人称视角 | 仿真 | 视觉问答 |
| [SpatiaLQA](https://arxiv.org/abs/2602.20901) · [代码](https://github.com/xieyc99/SpatiaLQA) | 2026 | 9,605 | 图像 | 单视角 | 第三人称视角 | 真实 | 视觉问答 |
| [Q-Spatial++](https://arxiv.org/abs/2409.09788) · [代码](https://github.com/andrewliao11/Q-Spatial-Bench-code) · [SVQA-R1](https://arxiv.org/abs/2506.01371) | 2024 / 2025 | 101 | 图像 | 单视角 | 第三人称视角 | 真实 | 视觉问答 |

**侧重 3D 的空间推理**

| 基准 | 年份 | 数量 | 模态 | 视角数量 | 观察视角 | 数据来源 | 任务 |
|:--|:--:|:--|:--|:--|:--|:--|:--|
| [ScanQA](https://arxiv.org/abs/2112.10482) · [代码](https://github.com/ATR-DBI/ScanQA) | 2022 | 41,363 | 3D | 多视角 | 第三人称视角 | 真实（ScanNet） | 3D 视觉问答 |
| [SQA3D](https://arxiv.org/abs/2210.07474) | 2022 | 33,460 | 3D | 单视角 | 第一人称视角 | 真实（ScanNet） | 3D 视觉问答 |
| [MMScan QA](https://arxiv.org/abs/2406.09401) · [代码](https://github.com/Sage-PhysicalAI/EmbodiedScan) | 2024 | 295K | 3D+图像 | 单视角 / 多视角 | 第三人称视角 | 真实（EmbodiedScan） | 3D 视觉问答 |
| [OpenEQA](https://doi.org/10.1109/CVPR52733.2024.01560) · [代码](https://github.com/facebookresearch/open-eqa) | 2024 | 1,632 | 视频/3D | 单视角 | 第一人称视角 | 真实（HM3D、ScanNet） | 具身问答（EM / A 划分） |
| [Space3D-Bench](https://arxiv.org/abs/2408.16662) | 2024 | 1,000 | 3D | 单视角 | 第一人称视角 | 真实（Replica） | 3D 问答 |
| [Scan2Cap](https://arxiv.org/abs/2012.02206) | 2021 | 39,775 | 3D | 多视角 | 第三人称视角 | 真实（ScanNet） | 3D 描述生成 |
| [MMScan Captioning](https://arxiv.org/abs/2406.09401) · [代码](https://github.com/Sage-PhysicalAI/EmbodiedScan) | 2024 | 172k | 3D+图像 | 单视角 / 多视角 | 第三人称视角 | 真实（EmbodiedScan） | 3D 描述生成 |
| [ScanRefer](https://arxiv.org/abs/1912.08830) · [代码](https://github.com/daveredrum/ScanRefer) | 2020 | 51,583 | 3D | 多视角 | 第三人称视角 | 真实（ScanNet） | 3D 定位 |
| [Multi3DRefer](https://arxiv.org/abs/2309.05251) | 2023 | 42,735 | 3D | 多视角 | 第三人称视角 | 真实（ScanNet） | 3D 定位 |
| [SR3D](https://doi.org/10.1007/978-3-030-58452-8_25) · [代码](https://github.com/referit3d/referit3d) | 2020 | 83,572 | 3D | 多视角 | 第三人称视角 | 真实（ScanNet） | 3D 定位 |
| [NR3D](https://doi.org/10.1007/978-3-030-58452-8_25) · [代码](https://github.com/referit3d/referit3d) | 2020 | 41,503 | 3D | 多视角 | 第三人称视角 | 真实（ScanNet） | 3D 定位 |
| [SpaceEra++](https://arxiv.org/abs/2607.01784) | 2026 | 925k | 视频/3D | 多视角 | 第一人称视角 | 合成 | 3D 视觉问答 |
| [Ego3D-Bench](https://arxiv.org/abs/2509.06266) | 2025 | 8,600+ | 图像 | 多视角 | 第一人称视角 | 真实 | 视觉问答 |
| [SpatialScore](https://arxiv.org/abs/2505.17012) | 2025 | 28,093（其中困难样本 1,400） | 图像/3D | 多视角 | 未说明 | 真实/仿真 | 视觉问答 |
| [iVISPAR](https://arxiv.org/abs/2502.03214) · [代码](https://github.com/SharkyBamboozle/iVISPAR) | 2025 | 300 | 3D 环境 | 单视角 | 第三人称视角 | 仿真 | 交互式推理 |

**机器人**

| 基准 | 年份 | 数量 | 模态 | 视角数量 | 观察视角 | 数据来源 | 任务 |
|:--|:--:|:--|:--|:--|:--|:--|:--|
| [AI2-THOR](https://arxiv.org/abs/1712.05474) | 2017 | 120 个场景 | 3D 环境 | 多视角 | 第一人称视角 | 仿真 | 导航/操作 |
| [TDW](https://arxiv.org/abs/2007.04954) | 2020 | 无限 | 3D 环境 | 多视角 | 第一人称视角 / 第三人称视角 | 仿真 | 物理仿真 |
| [Habitat 2.0](https://arxiv.org/abs/2106.14405) · [代码](https://github.com/facebookresearch/habitat-lab) | 2021 | 100 个场景 | 3D 环境 | 多视角 | 第一人称视角 | 仿真 | 导航 |
| [iGibson 2.0](https://arxiv.org/abs/2108.03272) | 2021 | 15 个场景 | 3D 环境 | 多视角 | 第一人称视角 | 仿真 | 交互式导航 |
| [Habitat 3.0](https://arxiv.org/abs/2310.13724) | 2023 | 211 个场景 | 3D 环境 | 多视角 | 第一人称视角 | 仿真 | 社交导航 |
| [R2R](https://arxiv.org/abs/1711.07280) · [代码](https://github.com/peteanderson80/Matterport3DSimulator) | 2018 | 21,567 | 图像/路径 | 多视角 | 第一人称视角 | 真实 | 导航 |
| [RxR](https://arxiv.org/abs/2010.07954) | 2020 | 126,069 | 图像/路径 | 多视角 | 第一人称视角 | 真实 | 导航 |

<a name="sec-8"></a>

## 8. 空间重建与生成

[阅读第 8 章](https://spatial-agi.github.io/read/chapter-8/) · [本章参考文献](bib/chapters/08.zh-CN.md) · [本章英文清单](README.md#sec-8)

<a name="sec-8-1"></a>

### 8.1. 2D 空间生成

<a name="sec-8-1-1"></a>

#### 8.1.1. 文本到图像生成

<p align="center">
  <img src="assets/figures/fig-8-1.jpg" width="60%" alt="图 8.1 — 文本到图像生成的潜变量生成器视角">
</p>
<p align="center"><sub><b>图 8.1.</b> 从潜变量生成器的角度看文本到图像的生成。上图展示共用的处理流程，其中编码器 <i>E</i> 和虚线所示路径只在训练时使用。</sub></p>

**2025**

- [**WISE：面向文本到图像生成的世界知识驱动语义评估**（WISE: A World Knowledge-Informed Semantic Evaluation for Text-to-Image Generation） ![Paper][venue-icml]](https://arxiv.org/abs/2503.07265) [![Star](https://img.shields.io/github/stars/PKU-YuanGroup/WISE.svg?style=social&label=Star)](https://github.com/PKU-YuanGroup/WISE) <!-- 03-25 -->

**2024**

- [**GenAI-Bench：评估与改进组合式文本到视觉生成**（GenAI-Bench: Evaluating and Improving Compositional Text-to-Visual Generation） ![Paper][venue-cvprw]](https://arxiv.org/abs/2406.13743) [![Star](https://img.shields.io/github/stars/linzhiqiu/t2v_metrics.svg?style=social&label=Star)](https://github.com/linzhiqiu/t2v_metrics) <!-- 06-24 -->
- [**利用图像到文本生成评估文本到视觉生成**（Evaluating Text-to-Visual Generation with Image-to-Text Generation） ![Paper][venue-eccv]](https://arxiv.org/abs/2404.01291) [![Star](https://img.shields.io/github/stars/linzhiqiu/t2v_metrics.svg?style=social&label=Star)](https://github.com/linzhiqiu/t2v_metrics) <!-- 04-24 -->
- [**把它做对：提升文本到图像模型的空间一致性**（Getting it Right: Improving Spatial Consistency in Text-to-Image Models） ![Paper][venue-eccv]](https://arxiv.org/abs/2404.01197) [![Star](https://img.shields.io/github/stars/SPRIGHT-T2I/SPRIGHT.svg?style=social&label=Star)](https://github.com/SPRIGHT-T2I/SPRIGHT) <!-- 04-24 -->

**2023**

- [**文本到图像模型的整体评估**（Holistic Evaluation of Text-to-Image Models） ![Paper][venue-neurips]](https://arxiv.org/abs/2311.04287) [![Star](https://img.shields.io/github/stars/stanford-crfm/helm.svg?style=social&label=Star)](https://github.com/stanford-crfm/helm) <!-- 11-23 -->
- [**GenEval：以对象为中心的文本到图像对齐评估框架**（GenEval: An object-focused framework for evaluating text-to-image alignment） ![Paper][venue-neurips]](https://arxiv.org/abs/2310.11513) [![Star](https://img.shields.io/github/stars/djghosh13/geneval.svg?style=social&label=Star)](https://github.com/djghosh13/geneval) <!-- 10-23 -->
- [**Pick-a-Pic：面向文本到图像生成的用户偏好开放数据集**（Pick-a-Pic: An Open Dataset of User Preferences for Text-to-Image Generation） ![Paper][venue-neurips]](https://arxiv.org/abs/2305.01569) [![Star](https://img.shields.io/github/stars/yuvalkirstain/PickScore.svg?style=social&label=Star)](https://github.com/yuvalkirstain/PickScore) <!-- 05-23 -->
- [**HRS-Bench：面向文本到图像模型的整体、可靠且可扩展基准**（HRS-Bench: Holistic, Reliable and Scalable Benchmark for Text-to-Image Models） ![Paper][venue-iccv]](https://arxiv.org/abs/2304.05390) [![Star](https://img.shields.io/github/stars/eslambakr/HRS_benchmark.svg?style=social&label=Star)](https://github.com/eslambakr/HRS_benchmark) <!-- 04-23 -->
- [**ImageReward：学习与评估人类对文本到图像生成的偏好**（ImageReward: Learning and Evaluating Human Preferences for Text-to-Image Generation） ![Paper][venue-neurips]](https://arxiv.org/abs/2304.05977) [![Star](https://img.shields.io/github/stars/zai-org/ImageReward.svg?style=social&label=Star)](https://github.com/zai-org/ImageReward) <!-- 04-23 -->
- [**一致性模型**（Consistency Models） ![Paper][venue-icml]](https://arxiv.org/abs/2303.01469) [![Star](https://img.shields.io/github/stars/openai/consistency_models.svg?style=social&label=Star)](https://github.com/openai/consistency_models) <!-- 03-23 -->
- [**TIFA：基于问答的准确且可解释的文本到图像忠实度评估**（TIFA: Accurate and Interpretable Text-to-Image Faithfulness Evaluation with Question Answering） ![Paper][venue-iccv]](https://arxiv.org/abs/2303.11897) [![Star](https://img.shields.io/github/stars/Yushi-Hu/tifa.svg?style=social&label=Star)](https://github.com/Yushi-Hu/tifa) <!-- 03-23 -->

**2022**

- [**文本到图像生成中空间关系的基准测试**（Benchmarking Spatial Relationships in Text-to-Image Generation） ![Paper][venue-arxiv]](https://arxiv.org/abs/2212.10015) [![Star](https://img.shields.io/github/stars/microsoft/VISOR.svg?style=social&label=Star)](https://github.com/microsoft/VISOR) <!-- 12-22 -->
- [**基于 Transformer 的可扩展扩散模型**（Scalable Diffusion Models with Transformers） ![Paper][venue-iccv]](https://arxiv.org/abs/2212.09748) [![Star](https://img.shields.io/github/stars/facebookresearch/DiT.svg?style=social&label=Star)](https://github.com/facebookresearch/DiT) <!-- 12-22 -->
- [**LAION-5B：用于训练下一代图像-文本模型的开放大规模数据集**（LAION-5B: An open large-scale dataset for training next generation image-text models） ![Paper][venue-neurips]](https://arxiv.org/abs/2210.08402) [![Star](https://img.shields.io/github/stars/mlfoundations/open_clip.svg?style=social&label=Star)](https://github.com/mlfoundations/open_clip) <!-- 10-22 -->

**2021**

- [**基于潜在扩散模型的高分辨率图像合成**（High-Resolution Image Synthesis with Latent Diffusion Models） ![Paper][venue-cvpr]](https://arxiv.org/abs/2112.10752) [![Star](https://img.shields.io/github/stars/CompVis/latent-diffusion.svg?style=social&label=Star)](https://github.com/CompVis/latent-diffusion) <!-- 12-21 -->

**2020 年以前**

- [**生成对抗网络**（Generative adversarial nets） ![Paper][venue-neurips]](https://papers.nips.cc/paper_files/paper/2014/hash/f033ed80deb0234979a61f95710dbe25-Abstract.html) [![Star](https://img.shields.io/github/stars/goodfeli/adversarial.svg?style=social&label=Star)](https://github.com/goodfeli/adversarial) <!-- 14 -->

<a name="sec-8-1-2"></a>

#### 8.1.2. 具备 2D 空间感知能力的图像生成

<p align="center">
  <img src="assets/figures/fig-8-2.jpg" width="60%" alt="图 8.2 — 向文本到图像去噪器注入空间条件 κ(c) 的五种机制：(a) 侧分支控制（ControlNet），(b) 轻量级适配器（T2I-Adapter），(c) 门控定位（GLIGEN），(d) 布局感知交叉注意力（LayoutDiffusion），(e) 推理时引导（BoxDiff）。">
</p>
<p align="center"><sub><b>图 8.2.</b> 向文本到图像去噪器注入空间条件 κ(<i>c</i>) 的五种机制：(a) 侧分支控制（ControlNet），(b) 轻量级适配器（T2I-Adapter），(c) 门控定位（GLIGEN），(d) 布局感知交叉注意力（LayoutDiffusion），(e) 推理时引导（BoxDiff）。</sub></p>

**2024**

- [**精通文本到图像扩散：利用多模态 LLM 重新描述、规划与生成**（Mastering Text-to-Image Diffusion: Recaptioning, Planning, and Generating with Multimodal LLMs） ![Paper][venue-icml]](https://arxiv.org/abs/2401.11708) [![Star](https://img.shields.io/github/stars/YangLing0818/RPG-DiffusionMaster.svg?style=social&label=Star)](https://github.com/YangLing0818/RPG-DiffusionMaster) <!-- 01-24 -->

**2023**

- [**SDXL：改进潜在扩散模型以实现高分辨率图像合成**（SDXL: Improving Latent Diffusion Models for High-Resolution Image Synthesis） ![Paper][venue-iclr]](https://arxiv.org/abs/2307.01952) [![Star](https://img.shields.io/github/stars/Stability-AI/generative-models.svg?style=social&label=Star)](https://github.com/Stability-AI/generative-models) <!-- 07-23 -->
- [**BoxDiff：基于免训练框约束扩散的文本到图像合成**（BoxDiff: Text-to-Image Synthesis with Training-Free Box-Constrained Diffusion） ![Paper][venue-iccv]](https://arxiv.org/abs/2307.10816) [![Star](https://img.shields.io/github/stars/showlab/BoxDiff.svg?style=social&label=Star)](https://github.com/showlab/BoxDiff) <!-- 07-23 -->
- [**LayoutGPT：基于大语言模型的组合式视觉规划与生成**（LayoutGPT: Compositional Visual Planning and Generation with Large Language Models） ![Paper][venue-neurips]](https://arxiv.org/abs/2305.15393) [![Star](https://img.shields.io/github/stars/UCSB-AI/LayoutGPT.svg?style=social&label=Star)](https://github.com/UCSB-AI/LayoutGPT) <!-- 05-23 -->
- [**LayoutDiffusion：面向布局到图像生成的可控扩散模型**（LayoutDiffusion: Controllable Diffusion Model for Layout-to-Image Generation） ![Paper][venue-cvpr]](https://arxiv.org/abs/2303.17189) [![Star](https://img.shields.io/github/stars/ZGCTroy/LayoutDiffusion.svg?style=social&label=Star)](https://github.com/ZGCTroy/LayoutDiffusion) <!-- 03-23 -->
- [**T2I-Adapter：学习适配器以挖掘文本到图像扩散模型更多的可控能力**（T2I-Adapter: Learning Adapters to Dig Out More Controllable Ability for Text-to-Image Diffusion Models） ![Paper][venue-aaai]](https://arxiv.org/abs/2302.08453) [![Star](https://img.shields.io/github/stars/TencentARC/T2I-Adapter.svg?style=social&label=Star)](https://github.com/TencentARC/T2I-Adapter) <!-- 02-23 -->
- [**MultiDiffusion：融合扩散路径以实现受控图像生成**（MultiDiffusion: Fusing Diffusion Paths for Controlled Image Generation） ![Paper][venue-icml]](https://arxiv.org/abs/2302.08113) [![Star](https://img.shields.io/github/stars/omerbt/MultiDiffusion.svg?style=social&label=Star)](https://github.com/omerbt/MultiDiffusion) <!-- 02-23 -->
- [**GLIGEN：开放集定位的文本到图像生成**（GLIGEN: Open-Set Grounded Text-to-Image Generation） ![Paper][venue-cvpr]](https://arxiv.org/abs/2301.07093) [![Star](https://img.shields.io/github/stars/gligen/GLIGEN.svg?style=social&label=Star)](https://github.com/gligen/GLIGEN) <!-- 01-23 -->

**2020 年以前**

- [**用于基于姿态的人体图像生成的可变形 GAN**（Deformable GANs for Pose-based Human Image Generation） ![Paper][venue-cvpr]](https://arxiv.org/abs/1801.00055) [![Star](https://img.shields.io/github/stars/AliaksandrSiarohin/pose-gan.svg?style=social&label=Star)](https://github.com/AliaksandrSiarohin/pose-gan) <!-- 12-17 -->

<a name="sec-8-1-3"></a>

#### 8.1.3. 2D 空间修补与编辑

<p align="center">
  <img src="assets/figures/fig-8-3.jpg" width="60%" alt="图 8.3 — 保持上下文的局部 2D 编辑（上）与五种编辑机制：(a) 掩码去噪，其中 M = 1 标出可编辑区域，(b) 反演与重写，(c) 指令微调编辑，(d) 样例/参考引导编辑，(e) 基于拖拽的优化。">
</p>
<p align="center"><sub><b>图 8.3.</b> 保持上下文的局部 2D 编辑（上）与五种编辑机制：(a) 掩码去噪，其中 <i>M</i> = 1 标出可编辑区域，(b) 反演与重写，(c) 指令微调编辑，(d) 样例/参考引导编辑，(e) 基于拖拽的优化。</sub></p>

**2023**

- [**Emu Edit：通过识别与生成任务实现精确图像编辑**（Emu Edit: Precise Image Editing via Recognition and Generation Tasks） ![Paper][venue-cvpr]](https://arxiv.org/abs/2311.10089) <!-- 11-23 -->
- [**DragDiffusion：借助扩散模型进行基于点的交互式图像编辑**（DragDiffusion: Harnessing Diffusion Models for Interactive Point-Based Image Editing） ![Paper][venue-cvpr]](https://arxiv.org/abs/2306.14435) [![Star](https://img.shields.io/github/stars/Yujun-Shi/DragDiffusion.svg?style=social&label=Star)](https://github.com/Yujun-Shi/DragDiffusion) <!-- 06-23 -->
- [**MagicBrush：面向指令引导图像编辑的人工标注数据集**（MagicBrush: A Manually Annotated Dataset for Instruction-Guided Image Editing） ![Paper][venue-neurips]](https://arxiv.org/abs/2306.10012) [![Star](https://img.shields.io/github/stars/OSU-NLP-Group/MagicBrush.svg?style=social&label=Star)](https://github.com/OSU-NLP-Group/MagicBrush) <!-- 06-23 -->
- [**拖动你的 GAN：在生成图像流形上进行基于点的交互式操控**（Drag Your GAN: Interactive Point-based Manipulation on the Generative Image Manifold） ![Paper][venue-siggraph]](https://arxiv.org/abs/2305.10973) [![Star](https://img.shields.io/github/stars/XingangPan/DragGAN.svg?style=social&label=Star)](https://github.com/XingangPan/DragGAN) <!-- 05-23 -->

**2022**

- [**InstructPix2Pix：学习遵循图像编辑指令**（InstructPix2Pix: Learning to Follow Image Editing Instructions） ![Paper][venue-cvpr]](https://arxiv.org/abs/2211.09800) [![Star](https://img.shields.io/github/stars/timothybrooks/instruct-pix2pix.svg?style=social&label=Star)](https://github.com/timothybrooks/instruct-pix2pix) <!-- 11-22 -->
- [**利用引导扩散模型编辑真实图像的空文本反演**（Null-text Inversion for Editing Real Images using Guided Diffusion Models） ![Paper][venue-cvpr]](https://arxiv.org/abs/2211.09794) [![Star](https://img.shields.io/github/stars/google/prompt-to-prompt.svg?style=social&label=Star)](https://github.com/google/prompt-to-prompt/blob/main/null_text_w_ptp.ipynb) <!-- 11-22 -->
- [**Imagic：基于扩散模型的文本驱动真实图像编辑**（Imagic: Text-Based Real Image Editing with Diffusion Models） ![Paper][venue-cvpr]](https://arxiv.org/abs/2210.09276) <!-- 10-22 -->
- [**基于交叉注意力控制的 Prompt-to-Prompt 图像编辑**（Prompt-to-Prompt Image Editing with Cross-Attention Control） ![Paper][venue-iclr]](https://arxiv.org/abs/2208.01626) [![Star](https://img.shields.io/github/stars/google/prompt-to-prompt.svg?style=social&label=Star)](https://github.com/google/prompt-to-prompt) <!-- 08-22 -->

<a name="sec-8-2"></a>

### 8.2. 3D 空间重建与生成

<a name="sec-8-2-1"></a>

#### 8.2.1. 3D 物体合成

<p align="center">
  <img src="assets/figures/fig-8-5.jpg" width="60%" alt="图 8.5 — 3D 物体合成的四类范式：（P1）原生 3D 生成，（P2）从冻结的 2D 扩散先验中进行蒸馏（SDS），（P3）利用经过微调的先验生成多视图，再将其提升至 3D，以及（P4）通过学习直接生成 3D 的方法，具体可采用单次前向重建或迭代采样 3D 潜变量。">
</p>
<p align="center"><sub><b>图 8.5.</b> 3D 物体合成的四类范式：（P1）原生 3D 生成，（P2）从冻结的 2D 扩散先验中进行蒸馏（SDS），（P3）利用经过微调的先验生成多视图，再将其提升至 3D，以及（P4）通过学习直接生成 3D 的方法，具体可采用单次前向重建或迭代采样 3D 潜变量。</sub></p>

**2025**

- [**AR-1-to-3：通过下一视角预测从单张图像生成一致的 3D 物体**（AR-1-to-3: Single Image to Consistent 3D Object via Next-View Prediction） ![Paper][venue-iccv]](https://doi.org/10.1109/ICCV51701.2025.02438) <!-- 25 -->
- [**T23D-QA：面向文本驱动 3D 生成质量评估的开放数据集与基准**（T23D-QA: An Open Dataset and Benchmark for Text-driven 3D Generation Quality Assessment） ![Paper][venue-acmmm]](https://doi.org/10.1145/3746027.3758302) <!-- 25 -->
- [**Hunyuan3D-Omni：面向可控 3D 资产生成的统一框架**（Hunyuan3D-Omni: A Unified Framework for Controllable Generation of 3D Assets） ![Paper][venue-arxiv]](https://arxiv.org/abs/2509.21245) [![Star](https://img.shields.io/github/stars/Tencent-Hunyuan/Hunyuan3D-Omni.svg?style=social&label=Star)](https://github.com/Tencent-Hunyuan/Hunyuan3D-Omni) <!-- 09-25 -->
- [**Gen3DEval：利用 vLLM 自动评估生成的 3D 物体**（Gen3DEval: Using vLLMs for Automatic Evaluation of Generated 3D Objects） ![Paper][venue-cvpr]](https://arxiv.org/abs/2504.08125) <!-- 04-25 -->
- [**利用 RGBN 体高斯重建模型从单张图像高保真生成 3D 物体**（High-fidelity 3D Object Generation from Single Image with RGBN-Volume Gaussian Reconstruction Model） ![Paper][venue-cvpr]](https://arxiv.org/abs/2504.01512) <!-- 04-25 -->
- [**Hunyuan3D 2.0：扩展扩散模型以生成高分辨率带纹理 3D 资产**（Hunyuan3D 2.0: Scaling Diffusion Models for High Resolution Textured 3D Assets Generation） ![Paper][venue-arxiv]](https://arxiv.org/abs/2501.12202) [![Star](https://img.shields.io/github/stars/Tencent-Hunyuan/Hunyuan3D-2.svg?style=social&label=Star)](https://github.com/Tencent-Hunyuan/Hunyuan3D-2) <!-- 01-25 -->
- [**SPAR3D：基于单张图像的稳定点感知 3D 物体重建**（SPAR3D: Stable Point-Aware Reconstruction of 3D Objects from Single Images） ![Paper][venue-cvpr]](https://arxiv.org/abs/2501.04689) <!-- 01-25 -->

**2024**

- [**GaussianDreamer：桥接 2D 与 3D 扩散模型实现从文本到 3D 高斯体的快速生成**（GaussianDreamer: Fast Generation from Text to 3D Gaussians by Bridging 2D and 3D Diffusion Models） ![Paper][venue-cvpr]](https://doi.org/10.1109/CVPR52733.2024.00649) [![Star](https://img.shields.io/github/stars/hustvl/GaussianDreamer.svg?style=social&label=Star)](https://github.com/hustvl/GaussianDreamer) <!-- 24 -->
- [**评测并学习文本到 3D 生成的多维质量评估器**（Benchmarking and Learning Multi-Dimensional Quality Evaluator for Text-To-3D Generation） ![Paper][venue-iccv]](https://arxiv.org/abs/2412.11170) <!-- 12-24 -->
- [**GT23D-Bench：全面的通用文本到 3D 生成基准**（GT23D-Bench: A Comprehensive General Text-to-3D Generation Benchmark） ![Paper][venue-arxiv]](https://arxiv.org/abs/2412.09997) <!-- 12-24 -->
- [**用于可扩展且多用途 3D 生成的结构化 3D 潜在表示**（Structured 3D Latents for Scalable and Versatile 3D Generation） ![Paper][venue-cvpr]](https://arxiv.org/abs/2412.01506) [![Star](https://img.shields.io/github/stars/microsoft/TRELLIS.svg?style=social&label=Star)](https://github.com/microsoft/TRELLIS) <!-- 12-24 -->
- [**Hunyuan3D 1.0：面向文本到 3D 与图像到 3D 生成的统一框架**（Hunyuan3D 1.0: A Unified Framework for Text-to-3D and Image-to-3D Generation） ![Paper][venue-arxiv]](https://arxiv.org/abs/2411.02293) <!-- 11-24 -->
- [**3DTopia-XL：通过基元扩散扩展高质量 3D 资产生成**（3DTopia-XL: Scaling High-quality 3D Asset Generation via Primitive Diffusion） ![Paper][venue-cvpr]](https://arxiv.org/abs/2409.12957) [![Star](https://img.shields.io/github/stars/3DTopia/3DTopia-XL.svg?style=social&label=Star)](https://github.com/3DTopia/3DTopia-XL) <!-- 09-24 -->
- [**Meta 3D Gen** ![Paper][venue-arxiv]](https://arxiv.org/abs/2407.02599) <!-- 07-24 -->
- [**CLAY：用于创建高质量 3D 资产的可控大规模生成模型**（CLAY: A Controllable Large-scale Generative Model for Creating High-quality 3D Assets） ![Paper][venue-tog]](https://arxiv.org/abs/2406.13897) <!-- 05-24 -->
- [**InstantMesh：基于稀疏视角大型重建模型从单张图像高效生成 3D 网格**（InstantMesh: Efficient 3D Mesh Generation from a Single Image with Sparse-view Large Reconstruction Models） ![Paper][venue-arxiv]](https://arxiv.org/abs/2404.07191) [![Star](https://img.shields.io/github/stars/TencentARC/InstantMesh.svg?style=social&label=Star)](https://github.com/TencentARC/InstantMesh) <!-- 04-24 -->
- [**TripoSR：从单张图像快速重建 3D 物体**（TripoSR: Fast 3D Object Reconstruction from a Single Image） ![Paper][venue-arxiv]](https://arxiv.org/abs/2403.02151) [![Star](https://img.shields.io/github/stars/VAST-AI-Research/TripoSR.svg?style=social&label=Star)](https://github.com/VAST-AI-Research/TripoSR) <!-- 03-24 -->
- [**CRM：基于卷积重建模型从单张图像生成 3D 带纹理网格**（CRM: Single Image to 3D Textured Mesh with Convolutional Reconstruction Model） ![Paper][venue-eccv]](https://arxiv.org/abs/2403.05034) <!-- 03-24 -->
- [**LGM：面向高分辨率 3D 内容创建的大型多视角高斯模型**（LGM: Large Multi-view Gaussian Model for High-Resolution 3D Content Creation） ![Paper][venue-eccv]](https://arxiv.org/abs/2402.05054) [![Star](https://img.shields.io/github/stars/3DTopia/LGM.svg?style=social&label=Star)](https://github.com/3DTopia/LGM) <!-- 02-24 -->

**2023**

- [**LRM：面向单图到 3D 的大型重建模型**（LRM: Large Reconstruction Model for Single Image to 3D） ![Paper][venue-iclr]](https://arxiv.org/abs/2311.04400) [![Star](https://img.shields.io/github/stars/3DTopia/OpenLRM.svg?style=social&label=Star)](https://github.com/3DTopia/OpenLRM) <!-- 11-23 -->
- [**Zero123++：单图像到一致多视角扩散的基础模型**（Zero123++: a Single Image to Consistent Multi-view Diffusion Base Model） ![Paper][venue-arxiv]](https://arxiv.org/abs/2310.15110) [![Star](https://img.shields.io/github/stars/SUDO-AI-3D/zero123plus.svg?style=social&label=Star)](https://github.com/SUDO-AI-3D/zero123plus) <!-- 10-23 -->
- [**Objaverse-XL：包含 10M+ 3D 物体的宇宙**（Objaverse-XL: A Universe of 10M+ 3D Objects） ![Paper][venue-neurips]](https://arxiv.org/abs/2307.05663) [![Star](https://img.shields.io/github/stars/allenai/objaverse-xl.svg?style=social&label=Star)](https://github.com/allenai/objaverse-xl) <!-- 07-23 -->
- [**ProlificDreamer：基于变分分数蒸馏的高保真多样化文本到 3D 生成**（ProlificDreamer: High-Fidelity and Diverse Text-to-3D Generation with Variational Score Distillation） ![Paper][venue-neurips]](https://arxiv.org/abs/2305.16213) [![Star](https://img.shields.io/github/stars/threestudio-project/threestudio.svg?style=social&label=Star)](https://github.com/threestudio-project/threestudio) <!-- 05-23 -->
- [**Zero-1-to-3：从单张图像零样本生成 3D 物体**（Zero-1-to-3: Zero-shot One Image to 3D Object） ![Paper][venue-iccv]](https://arxiv.org/abs/2303.11328) [![Star](https://img.shields.io/github/stars/cvlab-columbia/zero123.svg?style=social&label=Star)](https://github.com/cvlab-columbia/zero123) <!-- 03-23 -->

**2022**

- [**Objaverse：带标注 3D 物体的宇宙**（Objaverse: A Universe of Annotated 3D Objects） ![Paper][venue-cvpr]](https://arxiv.org/abs/2212.08051) <!-- 12-22 -->
- [**DreamFusion：利用 2D 扩散模型从文本生成 3D 内容**（DreamFusion: Text-to-3D using 2D Diffusion） ![Paper][venue-iclr]](https://arxiv.org/abs/2209.14988) <!-- 09-22 -->
- [**Google Scanned Objects：3D 扫描家居用品的高质量数据集**（Google Scanned Objects: A High-Quality Dataset of 3D Scanned Household Items） ![Paper][venue-icra]](https://arxiv.org/abs/2204.11918) <!-- 04-22 -->

<a name="sec-8-2-2"></a>

#### 8.2.2. 3D 场景合成

<p align="center">
  <img src="assets/figures/fig-8-7.jpg" width="60%" alt="图 8.7 — 3D 场景合成的四类范式：（a）以布局或场景图为条件放置物体，（b）将视图重建为 3D 表示，如辐射场或 3D 高斯，（c）无需显式 3D 表示即可从一个视图合成另一个视图，以及（d）使用视频模型沿相机路径进行合成。">
</p>
<p align="center"><sub><b>图 8.7.</b> 3D 场景合成的四类范式：（a）以布局或场景图为条件放置物体，（b）将视图重建为 3D 表示，如辐射场或 3D 高斯，（c）无需显式 3D 表示即可从一个视图合成另一个视图，以及（d）使用视频模型沿相机路径进行合成。</sub></p>

**2025**

- [**CausNVS：面向灵活 3D 新视角合成的自回归多视角扩散**（CausNVS: Autoregressive Multi-view Diffusion for Flexible 3D Novel View Synthesis） ![Paper][venue-arxiv]](https://arxiv.org/abs/2509.06579) <!-- 09-25 -->
- [**GEN3C：具备精确相机控制的 3D 引导世界一致性视频生成**（GEN3C: 3D-Informed World-Consistent Video Generation with Precise Camera Control） ![Paper][venue-cvpr]](https://arxiv.org/abs/2503.03751) [![Star](https://img.shields.io/github/stars/nv-tlabs/GEN3C.svg?style=social&label=Star)](https://github.com/nv-tlabs/GEN3C) <!-- 03-25 -->
- [**生成式高斯溅射：利用视频扩散先验生成 3D 场景**（Generative Gaussian Splatting: Generating 3D Scenes with Video Diffusion Priors） ![Paper][venue-iccv]](https://arxiv.org/abs/2503.13272) <!-- 03-25 -->
- [**Stable Virtual Camera：基于扩散模型的生成式视角合成**（Stable Virtual Camera: Generative View Synthesis with Diffusion Models） ![Paper][venue-iccv]](https://arxiv.org/abs/2503.14489) <!-- 03-25 -->

**2024**

- [**CAT4D：利用多视角视频扩散模型在 4D 中创建一切**（CAT4D: Create Anything in 4D with Multi-View Video Diffusion Models） ![Paper][venue-cvpr]](https://arxiv.org/abs/2411.18613) <!-- 11-24 -->
- [**MVSplat360：基于稀疏视角的前馈 360 度场景合成**（MVSplat360: Feed-Forward 360 Scene Synthesis from Sparse Views） ![Paper][venue-neurips]](https://arxiv.org/abs/2411.04924) [![Star](https://img.shields.io/github/stars/donydchen/mvsplat360.svg?style=social&label=Star)](https://github.com/donydchen/mvsplat360) <!-- 11-24 -->
- [**ViewCrafter：驯服视频扩散模型以实现高保真新视角合成**（ViewCrafter: Taming Video Diffusion Models for High-fidelity Novel View Synthesis） ![Paper][venue-arxiv]](https://arxiv.org/abs/2409.02048) <!-- 09-24 -->
- [**CityCraft：面向 3D 城市生成的真实工匠**（CityCraft: A Real Crafter for 3D City Generation） ![Paper][venue-arxiv]](https://arxiv.org/abs/2406.04983) <!-- 06-24 -->
- [**面向世界建模的扩散：在 Atari 中视觉细节至关重要**（Diffusion for World Modeling: Visual Details Matter in Atari） ![Paper][venue-neurips]](https://arxiv.org/abs/2405.12399) [![Star](https://img.shields.io/github/stars/eloialonso/diamond.svg?style=social&label=Star)](https://github.com/eloialonso/diamond) <!-- 05-24 -->
- [**MVSplat：基于稀疏多视角图像的高效 3D 高斯溅射**（MVSplat: Efficient 3D Gaussian Splatting from Sparse Multi-view Images） ![Paper][venue-eccv]](https://arxiv.org/abs/2403.14627) [![Star](https://img.shields.io/github/stars/donydchen/mvsplat.svg?style=social&label=Star)](https://github.com/donydchen/mvsplat) <!-- 03-24 -->
- [**GALA3D：借助布局引导的生成式高斯溅射探索从文本生成复杂 3D 场景**（GALA3D: Towards Text-to-3D Complex Scene Generation via Layout-guided Generative Gaussian Splatting） ![Paper][venue-icml]](https://arxiv.org/abs/2402.07207) <!-- 02-24 -->

**2023**

- [**MotionCtrl：面向视频生成的统一灵活运动控制器**（MotionCtrl: A Unified and Flexible Motion Controller for Video Generation） ![Paper][venue-siggraph]](https://arxiv.org/abs/2312.03641) [![Star](https://img.shields.io/github/stars/TencentARC/MotionCtrl.svg?style=social&label=Star)](https://github.com/TencentARC/MotionCtrl) <!-- 12-23 -->
- [**PixelSplat：从图像对获取 3D 高斯基元，实现可扩展且可泛化的 3D 重建**（PixelSplat: 3D Gaussian Splats from Image Pairs for Scalable Generalizable 3D Reconstruction） ![Paper][venue-cvpr]](https://arxiv.org/abs/2312.12337) [![Star](https://img.shields.io/github/stars/dcharatan/pixelsplat.svg?style=social&label=Star)](https://github.com/dcharatan/pixelsplat) <!-- 12-23 -->

**2020 年以前**

- [**立体放大：利用多平面图像学习视角合成**（Stereo magnification: learning view synthesis using multiplane images） ![Paper][venue-tog]](https://arxiv.org/abs/1805.09817) [![Star](https://img.shields.io/github/stars/google/stereo-magnification.svg?style=social&label=Star)](https://github.com/google/stereo-magnification) <!-- 05-18 -->

<a name="sec-8-2-3"></a>

#### 8.2.3. 3D 场景重建

<p align="center">
  <img src="assets/figures/fig-8-9.jpg" width="60%" alt="图 8.9 — 3D 场景重建的三类范式：（P1）逐场景迭代优化，（P2）在不同场景间共享权重的前馈重建，以及（P3）利用学习得到的先验，对未观测区域（斜线标示）进行生成式补全。">
</p>
<p align="center"><sub><b>图 8.9.</b> 3D 场景重建的三类范式：（P1）逐场景迭代优化，（P2）在不同场景间共享权重的前馈重建，以及（P3）利用学习得到的先验，对未观测区域（斜线标示）进行生成式补全。</sub></p>

**2025**

- [**Rayzer：自监督大型视角合成模型**（Rayzer: a Self-Supervised Large View Synthesis Model） ![Paper][venue-iccv]](https://arxiv.org/abs/2505.00702) <!-- 05-25 -->
- [**LaRI：面向单视角 3D 几何推理的分层光线相交**（LaRI: Layered Ray Intersections for Single-view 3D Geometric Reasoning） ![Paper][venue-arxiv]](https://arxiv.org/abs/2504.18424) <!-- 04-25 -->
- [**Bolt3D：数秒内生成 3D 场景**（Bolt3D: Generating 3D Scenes in Seconds） ![Paper][venue-iccv]](https://arxiv.org/abs/2503.14445) <!-- 03-25 -->
- [**VGGT：基于视觉几何的 Transformer**（VGGT: Visual Geometry Grounded Transformer） ![Paper][venue-cvpr]](https://arxiv.org/abs/2503.11651) [![Star](https://img.shields.io/github/stars/facebookresearch/vggt.svg?style=social&label=Star)](https://github.com/facebookresearch/vggt) <!-- 03-25 -->
- [**TripoSG：基于大规模整流流模型的高保真 3D 形状合成**（TripoSG: High-Fidelity 3D Shape Synthesis using Large-Scale Rectified Flow Models） ![Paper][venue-arxiv]](https://arxiv.org/abs/2502.06608) [![Star](https://img.shields.io/github/stars/VAST-AI-Research/TripoSG.svg?style=social&label=Star)](https://github.com/VAST-AI-Research/TripoSG) <!-- 02-25 -->
- [**FLARE：从无标定稀疏视角前馈估计几何、外观与相机**（FLARE: Feed-forward Geometry, Appearance and Camera Estimation from Uncalibrated Sparse Views） ![Paper][venue-cvpr]](https://arxiv.org/abs/2502.12138) <!-- 02-25 -->
- [**具有持久状态的连续 3D 感知模型**（Continuous 3D Perception Model with Persistent State） ![Paper][venue-cvpr]](https://arxiv.org/abs/2501.12387) [![Star](https://img.shields.io/github/stars/CUT3R/CUT3R.svg?style=social&label=Star)](https://github.com/CUT3R/CUT3R) <!-- 01-25 -->
- [**Fast3R：单次前向传播实现 1000+ 图像的 3D 重建**（Fast3R: Towards 3D Reconstruction of 1000+ Images in One Forward Pass） ![Paper][venue-cvpr]](https://arxiv.org/abs/2501.13928) [![Star](https://img.shields.io/github/stars/facebookresearch/fast3r.svg?style=social&label=Star)](https://github.com/facebookresearch/fast3r) <!-- 01-25 -->

**2024**

- [**没有位姿也无妨：一种从稀疏无位姿图像获取 3D 高斯基元的极简方法**（No Pose, No Problem: Surprisingly Simple 3D Gaussian Splats from Sparse Unposed Images） ![Paper][venue-iclr]](https://arxiv.org/abs/2410.24207) [![Star](https://img.shields.io/github/stars/cvg/NoPoSplat.svg?style=social&label=Star)](https://github.com/cvg/NoPoSplat) <!-- 10-24 -->
- [**Flash3D：基于单张图像的前馈可泛化 3D 场景重建**（Flash3D: Feed-Forward Generalisable 3D Scene Reconstruction from a Single Image） ![Paper][venue-3dv]](https://arxiv.org/abs/2406.04343) [![Star](https://img.shields.io/github/stars/eldar/flash3d.svg?style=social&label=Star)](https://github.com/eldar/flash3d) <!-- 06-24 -->
- [**LRM-Zero：利用合成数据训练大型重建模型**（LRM-Zero: Training Large Reconstruction Models with Synthesized Data） ![Paper][venue-neurips]](https://arxiv.org/abs/2406.09371) [![Star](https://img.shields.io/github/stars/desaixie/zeroverse.svg?style=social&label=Star)](https://github.com/desaixie/zeroverse) <!-- 06-24 -->
- [**CAT3D：利用多视角扩散模型在 3D 中创建一切**（CAT3D: Create Anything in 3D with Multi-View Diffusion Models） ![Paper][venue-neurips]](https://arxiv.org/abs/2405.10314) <!-- 05-24 -->

**2023**

- [**GeoMVSNet：具有几何感知的多视角立体学习**（GeoMVSNet: Learning Multi-View Stereo with Geometry Perception） ![Paper][venue-cvpr]](https://doi.org/10.1109/CVPR52729.2023.02060) [![Star](https://img.shields.io/github/stars/doubleZ0108/GeoMVSNet.svg?style=social&label=Star)](https://github.com/doubleZ0108/GeoMVSNet) <!-- 23 -->
- [**MuRF：多基线辐射场**（MuRF: Multi-Baseline Radiance Fields） ![Paper][venue-cvpr]](https://arxiv.org/abs/2312.04565) [![Star](https://img.shields.io/github/stars/autonomousvision/murf.svg?style=social&label=Star)](https://github.com/autonomousvision/murf) <!-- 12-23 -->
- [**Splatter Image：超快速单视角 3D 重建**（Splatter Image: Ultra-Fast Single-View 3D Reconstruction） ![Paper][venue-cvpr]](https://arxiv.org/abs/2312.13150) [![Star](https://img.shields.io/github/stars/szymanowiczs/splatter-image.svg?style=social&label=Star)](https://github.com/szymanowiczs/splatter-image) <!-- 12-23 -->
- [**XCube：利用稀疏体素层级进行大规模 3D 生成建模**（XCube: Large-Scale 3D Generative Modeling using Sparse Voxel Hierarchies） ![Paper][venue-cvpr]](https://arxiv.org/abs/2312.03806) [![Star](https://img.shields.io/github/stars/nv-tlabs/XCube.svg?style=social&label=Star)](https://github.com/nv-tlabs/XCube) <!-- 12-23 -->
- [**少量图像条件下 3D 高斯溅射的深度正则化优化**（Depth-Regularized Optimization for 3D Gaussian Splatting in Few-Shot Images） ![Paper][venue-cvprw]](https://arxiv.org/abs/2311.13398) [![Star](https://img.shields.io/github/stars/robot0321/DepthRegularizedGS.svg?style=social&label=Star)](https://github.com/robot0321/DepthRegularizedGS) <!-- 11-23 -->
- [**Stable Video Diffusion：将潜空间视频扩散模型扩展至大规模数据集**（Stable Video Diffusion: Scaling Latent Video Diffusion Models to Large Datasets） ![Paper][venue-arxiv]](https://arxiv.org/abs/2311.15127) [![Star](https://img.shields.io/github/stars/Stability-AI/generative-models.svg?style=social&label=Star)](https://github.com/Stability-AI/generative-models) <!-- 11-23 -->
- [**ZeroNVS：基于单张图像的零样本 360 度视角合成**（ZeroNVS: Zero-Shot 360-Degree View Synthesis from a Single Image） ![Paper][venue-cvpr]](https://arxiv.org/abs/2310.17994) [![Star](https://img.shields.io/github/stars/kylesargent/ZeroNVS.svg?style=social&label=Star)](https://github.com/kylesargent/ZeroNVS) <!-- 10-23 -->
- [**ScanNet++：高保真 3D 室内场景数据集**（ScanNet++: A High-Fidelity Dataset of 3D Indoor Scenes） ![Paper][venue-iccv]](https://arxiv.org/abs/2308.11417) <!-- 08-23 -->
- [**FlashAttention-2：具有更优并行性与工作划分的更快注意力**（FlashAttention-2: Faster Attention with Better Parallelism and Work Partitioning） ![Paper][venue-iclr]](https://arxiv.org/abs/2307.08691) [![Star](https://img.shields.io/github/stars/Dao-AILab/flash-attention.svg?style=social&label=Star)](https://github.com/Dao-AILab/flash-attention) <!-- 07-23 -->
- [**LightGlue：光速局部特征匹配**（LightGlue: Local Feature Matching at Light Speed） ![Paper][venue-iccv]](https://arxiv.org/abs/2306.13643) [![Star](https://img.shields.io/github/stars/cvg/LightGlue.svg?style=social&label=Star)](https://github.com/cvg/LightGlue) <!-- 06-23 -->
- [**Michelangelo：基于形状-图像-文本对齐潜在表示的条件 3D 形状生成**（Michelangelo: Conditional 3D Shape Generation based on Shape-Image-Text Aligned Latent Representation） ![Paper][venue-neurips]](https://arxiv.org/abs/2306.17115) [![Star](https://img.shields.io/github/stars/NeuralCarver/Michelangelo.svg?style=social&label=Star)](https://github.com/NeuralCarver/Michelangelo) <!-- 06-23 -->
- [**面向可泛化神经辐射场的显式对应匹配**（Explicit Correspondence Matching for Generalizable Neural Radiance Fields） ![Paper][venue-tpami]](https://arxiv.org/abs/2304.12294) [![Star](https://img.shields.io/github/stars/donydchen/matchnerf.svg?style=social&label=Star)](https://github.com/donydchen/matchnerf) <!-- 04-23 -->
- [**Make-It-3D：利用扩散先验从单张图像进行高保真 3D 创建**（Make-It-3D: High-Fidelity 3D Creation from A Single Image with Diffusion Prior） ![Paper][venue-iccv]](https://arxiv.org/abs/2303.14184) [![Star](https://img.shields.io/github/stars/junshutang/Make-It-3D.svg?style=social&label=Star)](https://github.com/junshutang/Make-It-3D) <!-- 03-23 -->

**2021**

- [**Plenoxels：无需神经网络的辐射场**（Plenoxels: Radiance Fields without Neural Networks） ![Paper][venue-cvpr]](https://arxiv.org/abs/2112.05131) [![Star](https://img.shields.io/github/stars/sxyu/svox2.svg?style=social&label=Star)](https://github.com/sxyu/svox2) <!-- 12-21 -->
- [**Mip-NeRF 360：无界抗混叠神经辐射场**（Mip-NeRF 360: Unbounded Anti-Aliased Neural Radiance Fields） ![Paper][venue-cvpr]](https://arxiv.org/abs/2111.12077) <!-- 11-21 -->

**2020 年以前**

- [**场景表征网络：能感知 3D 结构的连续神经场景表征**（Scene Representation Networks: Continuous 3D-Structure-Aware Neural Scene Representations） ![Paper][venue-neurips]](https://proceedings.neurips.cc/paper/2019/hash/b5dc4e5d9b495d0196f61d45b26ef33e-Abstract.html) [![Star](https://img.shields.io/github/stars/vsitzmann/scene-representation-networks.svg?style=social&label=Star)](https://github.com/vsitzmann/scene-representation-networks) <!-- 19 -->
- [**局部光场融合：采用明确采样准则的实用视角合成**（Local light field fusion: practical view synthesis with prescriptive sampling guidelines） ![Paper][venue-tog]](https://doi.org/10.1145/3306346.3322980) [![Star](https://img.shields.io/github/stars/Fyusion/LLFF.svg?style=social&label=Star)](https://github.com/Fyusion/LLFF) <!-- 19 -->
- [**GeoNet：稠密深度、光流与相机位姿的无监督学习**（GeoNet: Unsupervised Learning of Dense Depth, Optical Flow and Camera Pose） ![Paper][venue-cvpr]](https://arxiv.org/abs/1803.02276) [![Star](https://img.shields.io/github/stars/yzcjtr/GeoNet.svg?style=social&label=Star)](https://github.com/yzcjtr/GeoNet) <!-- 03-18 -->
- [**Tanks and Temples：大规模场景重建基准测试**（Tanks and Temples: Benchmarking large-scale scene reconstruction） ![Paper][venue-tog]](https://doi.org/10.1145/3072959.3073599) [![Star](https://img.shields.io/github/stars/isl-org/TanksAndTemples.svg?style=social&label=Star)](https://github.com/isl-org/TanksAndTemples) <!-- 17 -->
- [**一天建成罗马**（Building Rome in a day） ![Paper][venue-iccv]](https://doi.org/10.1109/ICCV.2009.5459148) <!-- 09 -->

<a name="sec-8-2-4"></a>

#### 8.2.4. 3D 全景合成

<p align="center">
  <img src="assets/figures/fig-8-10.jpg" width="60%" alt="图 8.10 — 3D 全景合成的四类方法由全景中间表示（上）联系起来：（a）全景图像合成，（b）全景视频生成，（c）全景 3D 重建，以及（d）基于全景的 3D 场景生成。">
</p>
<p align="center"><sub><b>图 8.10.</b> 3D 全景合成的四类方法由全景中间表示（上）联系起来：（a）全景图像合成，（b）全景视频生成，（c）全景 3D 重建，以及（d）基于全景的 3D 场景生成。</sub></p>

**2026**

- [**OmniDrag：为全向图像到视频生成实现运动控制**（OmniDrag: Enabling Motion Control for Omnidirectional Image-to-Video Generation） ![Paper][venue-ijcv]](https://doi.org/10.1007/s11263-025-02629-7) <!-- 26 -->

**2025**

- [**Marble：多模态世界模型**（Marble: A Multimodal World Model） ![Paper][venue-world-labs]](https://worldlabs.ai/blog/marble-world-model) <!-- 25 -->
- [**DreamCube：通过多平面同步生成 RGB-D 全景图**（DreamCube: RGB-D Panorama Generation via Multi-Plane Synchronization） ![Paper][venue-iccv]](https://doi.org/10.1109/ICCV51701.2025.02311) <!-- 25 -->
- [**PanoDiT：基于扩散 Transformer 的全景视频生成**（PanoDiT: Panoramic Videos Generation with Diffusion Transformer） ![Paper][venue-aaai]](https://doi.org/10.1609/aaai.v39i10.33089) <!-- 25 -->
- [**球面流形引导的扩散模型用于全景图像生成**（Spherical Manifold Guided Diffusion Model for Panoramic Image Generation） ![Paper][venue-cvpr]](https://openaccess.thecvf.com/content/CVPR2025/html/Sun_Spherical_Manifold_Guided_Diffusion_Model_for_Panoramic_Image_Generation_CVPR_2025_paper.html) [![Star](https://img.shields.io/github/stars/chronos123/SMGD.svg?style=social&label=Star)](https://github.com/chronos123/SMGD) <!-- 25 -->
- [**JoPano：通过联合建模实现统一全景生成**（JoPano: Unified Panorama Generation via Joint Modeling） ![Paper][venue-arxiv]](https://arxiv.org/abs/2512.06885) [![Star](https://img.shields.io/github/stars/VIPL-GENUN/JoPano.svg?style=social&label=Star)](https://github.com/VIPL-GENUN/JoPano) <!-- 12-25 -->
- [**PanFlow：面向全景视频生成的解耦运动控制**（PanFlow: Decoupled Motion Control for Panoramic Video Generation） ![Paper][venue-aaai]](https://arxiv.org/abs/2512.00832) [![Star](https://img.shields.io/github/stars/chengzhag/PanFlow.svg?style=social&label=Star)](https://github.com/chengzhag/PanFlow) <!-- 11-25 -->
- [**PanoLora：利用 LoRA 适配桥接透视与全景视频生成**（PanoLora: Bridging Perspective and Panoramic Video Generation with LoRA Adaptation） ![Paper][venue-arxiv]](https://arxiv.org/abs/2509.11092) <!-- 09-25 -->
- [**PanoWorld-X：通过球面感知视频扩散生成可探索的全景世界**（PanoWorld-X: Generating Explorable Panoramic Worlds via Sphere-Aware Video Diffusion） ![Paper][venue-arxiv]](https://arxiv.org/abs/2509.24997) <!-- 09-25 -->
- [**Matrix-3D：全向可探索 3D 世界生成**（Matrix-3D: Omnidirectional Explorable 3D World Generation） ![Paper][venue-arxiv]](https://arxiv.org/abs/2508.08086) [![Star](https://img.shields.io/github/stars/SkyworkAI/Matrix-3D.svg?style=social&label=Star)](https://github.com/SkyworkAI/Matrix-3D) <!-- 08-25 -->
- [**Seam360GS：基于真实世界全向图像的无缝 360° 高斯溅射**（Seam360GS: Seamless 360° Gaussian Splatting from Real-World Omnidirectional Images） ![Paper][venue-iccv]](https://arxiv.org/abs/2508.20080) <!-- 08-25 -->
- [**TiP4GEN：文本到沉浸式全景 4D 场景生成**（TiP4GEN: Text to Immersive Panorama 4D Scene Generation） ![Paper][venue-acmmm]](https://arxiv.org/abs/2508.12415) <!-- 08-25 -->
- [**HunyuanWorld 1.0：从文字或像素生成沉浸式、可探索且可交互的 3D 世界**（HunyuanWorld 1.0: Generating Immersive, Explorable, and Interactive 3D Worlds from Words or Pixels） ![Paper][venue-arxiv]](https://arxiv.org/abs/2507.21809) [![Star](https://img.shields.io/github/stars/Tencent-Hunyuan/HunyuanWorld-1.0.svg?style=social&label=Star)](https://github.com/Tencent-Hunyuan/HunyuanWorld-1.0) <!-- 07-25 -->
- [**TanDiT：面向高质量 360° 全景生成的切平面扩散 Transformer**（TanDiT: Tangent-Plane Diffusion Transformer for High-Quality 360° Panorama Generation） ![Paper][venue-arxiv]](https://arxiv.org/abs/2506.21681) <!-- 06-25 -->
- [**ViewPoint：基于预训练扩散模型的全景视频生成**（ViewPoint: Panoramic Video Generation with Pretrained Diffusion Models） ![Paper][venue-neurips]](https://arxiv.org/abs/2506.23513) <!-- 06-25 -->
- [**通过掩码自回归建模的条件全景图像生成**（Conditional Panoramic Image Generation via Masked Autoregressive Modeling） ![Paper][venue-neurips]](https://arxiv.org/abs/2505.16862) <!-- 05-25 -->
- [**PanoWan：利用经纬度感知机制将扩散视频生成模型提升至 360°**（PanoWan: Lifting Diffusion Video Generation Models to 360° with Latitude/Longitude-aware Mechanisms） ![Paper][venue-neurips]](https://arxiv.org/abs/2505.22016) <!-- 05-25 -->
- [**SphereDiff：通过球面潜在表示实现免调优的 360° 静态与动态全景生成**（SphereDiff: Tuning-free 360° Static and Dynamic Panorama Generation via Spherical Latent Representation） ![Paper][venue-aaai]](https://arxiv.org/abs/2504.14396) [![Star](https://img.shields.io/github/stars/pmh9960/SphereDiff.svg?style=social&label=Star)](https://github.com/pmh9960/SphereDiff) <!-- 04-25 -->
- [**超越画框：从透视视频生成 360° 全景视频**（Beyond the Frame: Generating 360° Panoramic Videos from Perspective Videos） ![Paper][venue-iccv]](https://arxiv.org/abs/2504.07940) <!-- 04-25 -->
- [**HoloTime：驯服视频扩散模型以实现全景 4D 场景生成**（HoloTime: Taming Video Diffusion Models for Panoramic 4D Scene Generation） ![Paper][venue-acmmm]](https://arxiv.org/abs/2504.21650) [![Star](https://img.shields.io/github/stars/PKU-YuanGroup/HoloTime.svg?style=social&label=Star)](https://github.com/PKU-YuanGroup/HoloTime) <!-- 04-25 -->
- [**从 NFoV 图像正确生成全景图**（Panorama Generation From NFoV Image Done Right） ![Paper][venue-cvpr]](https://arxiv.org/abs/2503.18420) [![Star](https://img.shields.io/github/stars/iSEE-Laboratory/PanoDecouple.svg?style=social&label=Star)](https://github.com/iSEE-Laboratory/PanoDecouple) <!-- 03-25 -->
- [**CubeDiff：复用基于扩散的图像模型进行全景生成**（CubeDiff: Repurposing Diffusion-Based Image Models for Panorama Generation） ![Paper][venue-iclr]](https://arxiv.org/abs/2501.17162) <!-- 01-25 -->

**2024**

- [**DynamicScaler：面向全景场景的无缝可扩展视频生成**（DynamicScaler: Seamless and Scalable Video Generation for Panoramic Scenes） ![Paper][venue-cvpr]](https://arxiv.org/abs/2412.11100) [![Star](https://img.shields.io/github/stars/sh-Lin/DynamicScaler.svg?style=social&label=Star)](https://github.com/sh-Lin/DynamicScaler) <!-- 12-24 -->
- [**GenEx：生成可探索的世界**（GenEx: Generating an Explorable World） ![Paper][venue-iclr]](https://arxiv.org/abs/2412.09624) <!-- 12-24 -->
- [**Imagine360：基于透视锚点的沉浸式 360 视频生成**（Imagine360: Immersive 360 Video Generation from Perspective Anchor） ![Paper][venue-neurips]](https://arxiv.org/abs/2412.03552) [![Star](https://img.shields.io/github/stars/3DTopia/Imagine360.svg?style=social&label=Star)](https://github.com/3DTopia/Imagine360) <!-- 12-24 -->
- [**PanSplat：基于前馈高斯溅射的 4K 全景合成**（PanSplat: 4K Panorama Synthesis with Feed-Forward Gaussian Splatting） ![Paper][venue-cvpr]](https://arxiv.org/abs/2412.12096) [![Star](https://img.shields.io/github/stars/chengzhag/PanSplat.svg?style=social&label=Star)](https://github.com/chengzhag/PanSplat) <!-- 12-24 -->
- [**从图像到场景：从百万段 360° 视频中学习想象世界**（From an Image to a Scene: Learning to Imagine the World from a Million 360° Videos） ![Paper][venue-neurips]](https://arxiv.org/abs/2412.07770) <!-- 12-24 -->
- [**DiffPano：利用球面极线感知扩散实现可扩展且一致的文本到全景生成**（DiffPano: Scalable and Consistent Text to Panorama Generation with Spherical Epipolar-Aware Diffusion） ![Paper][venue-neurips]](https://arxiv.org/abs/2410.24203) [![Star](https://img.shields.io/github/stars/zju3dv/DiffPano.svg?style=social&label=Star)](https://github.com/zju3dv/DiffPano) <!-- 10-24 -->
- [**LayerPano3D：用于超沉浸式场景生成的分层 3D 全景**（LayerPano3D: Layered 3D Panorama for Hyper-Immersive Scene Generation） ![Paper][venue-siggraph]](https://arxiv.org/abs/2408.13252) <!-- 08-24 -->
- [**驯服 Stable Diffusion 实现文本到 360° 全景图像生成**（Taming Stable Diffusion for Text to 360° Panorama Image Generation） ![Paper][venue-cvpr]](https://arxiv.org/abs/2404.07949) [![Star](https://img.shields.io/github/stars/chengzhag/PanFusion.svg?style=social&label=Star)](https://github.com/chengzhag/PanFusion) <!-- 04-24 -->
- [**360DVD：利用 360 度视频扩散模型进行可控全景视频生成**（360DVD: Controllable Panorama Video Generation with 360-Degree Video Diffusion Model） ![Paper][venue-cvpr]](https://arxiv.org/abs/2401.06578) <!-- 01-24 -->

**2023**

- [**MVDiffusion：利用对应感知扩散实现整体多视角图像生成**（MVDiffusion: Enabling Holistic Multi-view Image Generation with Correspondence-Aware Diffusion） ![Paper][venue-neurips]](https://arxiv.org/abs/2307.01097) [![Star](https://img.shields.io/github/stars/Tangshitao/MVDiffusion.svg?style=social&label=Star)](https://github.com/Tangshitao/MVDiffusion) <!-- 07-23 -->

**2022**

- [**Text2Light：零样本文本驱动的 HDR 全景生成**（Text2Light: Zero-Shot Text-Driven HDR Panorama Generation） ![Paper][venue-tog]](https://doi.org/10.1145/3550454.3555447) <!-- 22 -->

**2020**

- [**去噪扩散概率模型**（Denoising Diffusion Probabilistic Models） ![Paper][venue-neurips]](https://proceedings.neurips.cc/paper/2020/hash/4c5bcfec8584af0d967f1ab10179ca4b-Abstract.html) [![Star](https://img.shields.io/github/stars/hojonathanho/diffusion.svg?style=social&label=Star)](https://github.com/hojonathanho/diffusion) <!-- 20 -->

<a name="sec-8-2-5"></a>

#### 8.2.5. 3D 场景编辑

<p align="center">
  <img src="assets/figures/fig-8-12.jpg" width="60%" alt="图 8.12 — 3D 场景编辑的五类方法：（a）将 2D 编辑结果提升至三维的迭代编辑，（b）多视角一致性引导，（c）原生 3D 图元编辑，（d）集成大语言模型（LLM）的编辑，以及（e）高效且无需训练的编辑。">
</p>
<p align="center"><sub><b>图 8.12.</b> 3D 场景编辑的五类方法：（a）将 2D 编辑结果提升至三维的迭代编辑，（b）多视角一致性引导，（c）原生 3D 图元编辑，（d）集成大语言模型（LLM）的编辑，以及（e）高效且无需训练的编辑。</sub></p>

**2025**

- [**通过文本可操控的图像到 3D 实现前馈 3D 编辑**（Feedforward 3D Editing via Text-Steerable Image-to-3D） ![Paper][venue-arxiv]](https://arxiv.org/abs/2512.13678) [![Star](https://img.shields.io/github/stars/ziqi-ma/Steer3D.svg?style=social&label=Star)](https://github.com/ziqi-ma/Steer3D) <!-- 12-25 -->
- [**迈向可扩展且一致的 3D 编辑**（Towards Scalable and Consistent 3D Editing） ![Paper][venue-arxiv]](https://arxiv.org/abs/2510.02994) [![Star](https://img.shields.io/github/stars/LVLab-SMU/3DEditFormer.svg?style=social&label=Star)](https://github.com/LVLab-SMU/3DEditFormer) <!-- 10-25 -->
- [**GaussEdit：基于文本与图像提示的自适应 3D 场景编辑**（GaussEdit: Adaptive 3D Scene Editing With Text and Image Prompts） ![Paper][venue-tvcg]](https://arxiv.org/abs/2509.26055) <!-- 09-25 -->
- [**LL3M：大型语言 3D 建模器**（LL3M: Large Language 3D Modelers） ![Paper][venue-arxiv]](https://arxiv.org/abs/2508.08228) [![Star](https://img.shields.io/github/stars/threedle/ll3m.svg?style=social&label=Star)](https://github.com/threedle/ll3m) <!-- 08-25 -->
- [**VoxHammer：在原生 3D 空间中免训练的精确且连贯 3D 编辑**（VoxHammer: Training-Free Precise and Coherent 3D Editing in Native 3D Space） ![Paper][venue-3dv]](https://arxiv.org/abs/2508.19247) [![Star](https://img.shields.io/github/stars/Nelipot-Lee/VoxHammer.svg?style=social&label=Star)](https://github.com/Nelipot-Lee/VoxHammer) <!-- 08-25 -->
- [**InterGSEdit：基于 3D 几何一致注意力先验的交互式 3D 高斯溅射编辑**（InterGSEdit: Interactive 3D Gaussian Splatting Editing with 3D Geometry-Consistent Attention Prior） ![Paper][venue-iccv]](https://arxiv.org/abs/2507.04961) <!-- 07-25 -->
- [**ShapeLLM-Omni：面向 3D 生成与理解的原生多模态 LLM**（ShapeLLM-Omni: A Native Multimodal LLM for 3D Generation and Understanding） ![Paper][venue-neurips]](https://arxiv.org/abs/2506.01853) [![Star](https://img.shields.io/github/stars/JAMESYJL/ShapeLLM-Omni.svg?style=social&label=Star)](https://github.com/JAMESYJL/ShapeLLM-Omni) <!-- 06-25 -->
- [**CMD：面向 3D 编辑与渐进生成的可控多视角扩散**（CMD: Controllable Multiview Diffusion for 3D Editing and Progressive Generation） ![Paper][venue-siggraph]](https://arxiv.org/abs/2505.07003) <!-- 05-25 -->
- [**ARAP-GS：利用扩散先验进行拖动式 3D 高斯溅射编辑，尽可能保持刚性**（ARAP-GS: Drag-driven As-Rigid-As-Possible 3D Gaussian Splatting Editing with Diffusion Prior） ![Paper][venue-arxiv]](https://arxiv.org/abs/2504.12788) <!-- 04-25 -->
- [**Morpheus：文本驱动的 3D 高斯溅射形状与颜色风格化**（Morpheus: Text-Driven 3D Gaussian Splat Shape and Color Stylization） ![Paper][venue-cvpr]](https://arxiv.org/abs/2503.02009) <!-- 03-25 -->

**2024**

- [**CTRL-D：基于个性化 2D 扩散的可控动态 3D 场景编辑**（CTRL-D: Controllable Dynamic 3D Scene Editing with Personalized 2D Diffusion） ![Paper][venue-cvpr]](https://arxiv.org/abs/2412.01792) <!-- 12-24 -->
- [**基于高斯溅射的视角一致 3D 编辑**（View-Consistent 3D Editing with Gaussian Splatting） ![Paper][venue-eccv]](https://arxiv.org/abs/2403.11868) <!-- 03-24 -->
- [**SAGD：通过高斯分解实现 3D 高斯中的边界增强 Segment Anything**（SAGD: Boundary-Enhanced Segment Anything in 3D Gaussian via Gaussian Decomposition） ![Paper][venue-paper]](https://arxiv.org/abs/2401.17857) [![Star](https://img.shields.io/github/stars/XuHu0529/SAGS.svg?style=social&label=Star)](https://github.com/XuHu0529/SAGS) <!-- 01-24 -->
- [**GPT-4V(ision) 是一种与人类判断一致的文本到 3D 生成评估器**（GPT-4V(ision) is a Human-Aligned Evaluator for Text-to-3D Generation） ![Paper][venue-cvpr]](https://arxiv.org/abs/2401.04092) [![Star](https://img.shields.io/github/stars/3DTopia/GPTEval3D.svg?style=social&label=Star)](https://github.com/3DTopia/GPTEval3D) <!-- 01-24 -->

**2023**

- [**Free-Editor：零样本文本驱动的 3D 场景编辑**（Free-Editor: Zero-Shot Text-Driven 3D Scene Editing） ![Paper][venue-eccv]](https://arxiv.org/abs/2312.13663) [![Star](https://img.shields.io/github/stars/nazmul-karim170/Free-Editor.svg?style=social&label=Star)](https://github.com/nazmul-karim170/Free-Editor) <!-- 12-23 -->
- [**GaussianEditor：基于高斯溅射的快速可控 3D 编辑**（GaussianEditor: Swift and Controllable 3D Editing with Gaussian Splatting） ![Paper][venue-cvpr]](https://arxiv.org/abs/2311.14521) [![Star](https://img.shields.io/github/stars/buaacyw/GaussianEditor.svg?style=social&label=Star)](https://github.com/buaacyw/GaussianEditor) <!-- 11-23 -->

<a name="sec-8-3"></a>

### 8.3. 视频空间生成

<a name="sec-8-3-1"></a>

#### 8.3.1. 文本到视频生成

<p align="center">
  <img src="assets/figures/fig-8-13.jpg" width="60%" alt="图 8.13 — 文本到视频生成的三种机制：（a）配有空间判别器和时间判别器的 GAN，这是一种有代表性但并非通用的设计，（b）对离散时空词元进行自回归预测，其中浅色单元格表示已生成的上下文，蓝色单元格表示下一个词元，以及（c）采用分解式空间与时间注意力的扩散机制，其中 s 表示采样步，t 表示视频时间。">
</p>
<p align="center"><sub><b>图 8.13.</b> 文本到视频生成的三种机制：（a）配有空间判别器和时间判别器的 GAN，这是一种有代表性但并非通用的设计，（b）对离散时空词元进行自回归预测，其中浅色单元格表示已生成的上下文，蓝色单元格表示下一个词元，以及（c）采用分解式空间与时间注意力的扩散机制，其中 <i>s</i> 表示采样步，<i>t</i> 表示视频时间。</sub></p>

**2025**

- [**从慢速双向到快速自回归视频扩散模型**（From Slow Bidirectional to Fast Autoregressive Video Diffusion Models） ![Paper][venue-cvpr]](https://openaccess.thecvf.com/content/CVPR2025/html/Yin_From_Slow_Bidirectional_to_Fast_Autoregressive_Video_Diffusion_Models_CVPR_2025_paper.html) <!-- 25 -->
- [**MAGI-1：大规模自回归视频生成**（MAGI-1: Autoregressive Video Generation at Scale） ![Paper][venue-arxiv]](https://arxiv.org/abs/2505.13211) <!-- 05-25 -->
- [**Wan：开放且先进的大规模视频生成模型**（Wan: Open and Advanced Large-Scale Video Generative Models） ![Paper][venue-arxiv]](https://arxiv.org/abs/2503.20314) [![Star](https://img.shields.io/github/stars/Wan-Video/Wan2.1.svg?style=social&label=Star)](https://github.com/Wan-Video/Wan2.1) <!-- 03-25 -->
- [**Step-Video-T2V 技术报告：视频基础模型的实践、挑战与未来**（Step-Video-T2V Technical Report: The Practice, Challenges, and Future of Video Foundation Model） ![Paper][venue-arxiv]](https://arxiv.org/abs/2502.10248) [![Star](https://img.shields.io/github/stars/stepfun-ai/Step-Video-T2V.svg?style=social&label=Star)](https://github.com/stepfun-ai/Step-Video-T2V) <!-- 02-25 -->
- [**面向物理 AI 的 Cosmos 世界基础模型平台**（Cosmos World Foundation Model Platform for Physical AI） ![Paper][venue-arxiv]](https://arxiv.org/abs/2501.03575) [![Star](https://img.shields.io/github/stars/nvidia-cosmos/cosmos-predict1.svg?style=social&label=Star)](https://github.com/nvidia-cosmos/cosmos-predict1) <!-- 01-25 -->

**2024**

- [**作为世界模拟器的视频生成模型**（Video generation models as world simulators） ![Paper][venue-openai]](https://openai.com/index/video-generation-models-as-world-simulators/) <!-- 24 -->
- [**HunyuanVideo：面向大型视频生成模型的系统性框架**（HunyuanVideo: A Systematic Framework For Large Video Generative Models） ![Paper][venue-arxiv]](https://arxiv.org/abs/2412.03603) [![Star](https://img.shields.io/github/stars/Tencent-Hunyuan/HunyuanVideo.svg?style=social&label=Star)](https://github.com/Tencent-Hunyuan/HunyuanVideo) <!-- 12-24 -->
- [**Open-Sora：普及高效视频制作**（Open-Sora: Democratizing Efficient Video Production for All） ![Paper][venue-arxiv]](https://arxiv.org/abs/2412.20404) [![Star](https://img.shields.io/github/stars/hpcaitech/Open-Sora.svg?style=social&label=Star)](https://github.com/hpcaitech/Open-Sora) <!-- 12-24 -->
- [**Movie Gen：一组媒体基础模型**（Movie Gen: A Cast of Media Foundation Models） ![Paper][venue-arxiv]](https://arxiv.org/abs/2410.13720) [![Star](https://img.shields.io/github/stars/facebookresearch/MovieGenBench.svg?style=social&label=Star)](https://github.com/facebookresearch/MovieGenBench) <!-- 10-24 -->
- [**CogVideoX：带专家 Transformer 的文本到视频扩散模型**（CogVideoX: Text-to-Video Diffusion Models with An Expert Transformer） ![Paper][venue-iclr]](https://arxiv.org/abs/2408.06072) [![Star](https://img.shields.io/github/stars/zai-org/CogVideo.svg?style=social&label=Star)](https://github.com/zai-org/CogVideo) <!-- 08-24 -->
- [**MiraData：具有长时长与结构化描述的大规模视频数据集**（MiraData: A Large-Scale Video Dataset with Long Durations and Structured Captions） ![Paper][venue-neurips]](https://arxiv.org/abs/2407.06358) <!-- 07-24 -->
- [**Panda-70M：使用多个跨模态教师模型为 7,000 万段视频生成描述**（Panda-70M: Captioning 70M Videos with Multiple Cross-Modality Teachers） ![Paper][venue-cvpr]](https://arxiv.org/abs/2402.19479) <!-- 02-24 -->
- [**VideoCrafter2：突破数据限制打造高质量视频扩散模型**（VideoCrafter2: Overcoming Data Limitations for High-Quality Video Diffusion Models） ![Paper][venue-cvpr]](https://arxiv.org/abs/2401.09047) [![Star](https://img.shields.io/github/stars/AILab-CVC/VideoCrafter.svg?style=social&label=Star)](https://github.com/AILab-CVC/VideoCrafter) <!-- 01-24 -->

**2023**

- [**VBench：视频生成模型的综合基准测试套件**（VBench: Comprehensive Benchmark Suite for Video Generative Models） ![Paper][venue-cvpr]](https://arxiv.org/abs/2311.17982) [![Star](https://img.shields.io/github/stars/Vchitect/VBench.svg?style=social&label=Star)](https://github.com/Vchitect/VBench) <!-- 11-23 -->
- [**VideoCrafter1：用于高质量视频生成的开放扩散模型**（VideoCrafter1: Open Diffusion Models for High-Quality Video Generation） ![Paper][venue-arxiv]](https://arxiv.org/abs/2310.19512) [![Star](https://img.shields.io/github/stars/AILab-CVC/VideoCrafter.svg?style=social&label=Star)](https://github.com/AILab-CVC/VideoCrafter) <!-- 10-23 -->
- [**对齐你的潜变量：利用潜空间扩散模型合成高分辨率视频**（Align Your Latents: High-Resolution Video Synthesis with Latent Diffusion Models） ![Paper][venue-cvpr]](https://arxiv.org/abs/2304.08818) <!-- 04-23 -->

**2022**

- [**CogVideo：通过 Transformer 进行文本到视频生成的大规模预训练**（CogVideo: Large-scale Pretraining for Text-to-Video Generation via Transformers） ![Paper][venue-iclr]](https://arxiv.org/abs/2205.15868) [![Star](https://img.shields.io/github/stars/zai-org/CogVideo.svg?style=social&label=Star)](https://github.com/zai-org/CogVideo) <!-- 05-22 -->

<a name="sec-8-3-2"></a>

#### 8.3.2. 空间可控视频生成

<p align="center">
  <img src="assets/figures/fig-8-14.jpg" width="60%" alt="图 8.14 — 视频生成中的六种空间控制通道（a）至（f）可单独或组合使用，右图展示了一种注入路径，其中可训练的适配器将残差特征加入冻结的视频骨干网络。">
</p>
<p align="center"><sub><b>图 8.14.</b> 视频生成中的六种空间控制通道（a）至（f）可单独或组合使用，右图展示了一种注入路径，其中可训练的适配器将残差特征加入冻结的视频骨干网络。</sub></p>

**2025**

- [**ControlVideo：面向单样本文本驱动视频编辑及更多任务的条件控制**（ControlVideo: conditional control for one-shot text-driven video editing and beyond） ![Paper][venue-scis]](https://doi.org/10.1007/s11432-023-4184-4) <!-- 25 -->
- [**HunyuanPortrait：用于增强人像动画的隐式条件控制**（HunyuanPortrait: Implicit Condition Control for Enhanced Portrait Animation） ![Paper][venue-cvpr]](https://arxiv.org/abs/2503.18860) [![Star](https://img.shields.io/github/stars/kkakkkka/HunyuanPortrait.svg?style=social&label=Star)](https://github.com/kkakkkka/HunyuanPortrait) <!-- 03-25 -->
- [**TASTE-Rob：推进面向任务的手-物交互视频生成以实现可泛化的机器人操作**（TASTE-Rob: Advancing Video Generation of Task-Oriented Hand-Object Interaction for Generalizable Robotic Manipulation） ![Paper][venue-cvpr]](https://arxiv.org/abs/2503.11423) <!-- 03-25 -->
- [**Vidsketch：基于扩散控制的手绘草图驱动视频生成**（Vidsketch: Hand-drawn sketch-driven video generation with diffusion control） ![Paper][venue-neural-networks]](https://arxiv.org/abs/2502.01101) [![Star](https://img.shields.io/github/stars/CSfufu/VidSketch.svg?style=social&label=Star)](https://github.com/CSfufu/VidSketch) <!-- 02-25 -->
- [**LayerAnimate：面向动画的图层级控制**（LayerAnimate: Layer-level Control for Animation） ![Paper][venue-arxiv]](https://arxiv.org/abs/2501.08295) <!-- 01-25 -->

**2024**

- [**DisPose：解耦姿态引导以实现可控人体图像动画**（DisPose: Disentangling Pose Guidance for Controllable Human Image Animation） ![Paper][venue-iclr]](https://arxiv.org/abs/2412.09349) [![Star](https://img.shields.io/github/stars/lihxxx/DisPose.svg?style=social&label=Star)](https://github.com/lihxxx/DisPose) <!-- 12-24 -->
- [**DreamForge：面向多视角驾驶场景的运动感知自回归视频生成**（DreamForge: Motion-Aware Autoregressive Video Generation for Multi-View Driving Scenes） ![Paper][venue-arxiv]](https://arxiv.org/abs/2409.04003) [![Star](https://img.shields.io/github/stars/PJLab-ADG/DriveArena.svg?style=social&label=Star)](https://github.com/PJLab-ADG/DriveArena) <!-- 09-24 -->
- [**ControlNeXt：强大而高效的图像与视频生成控制**（ControlNeXt: Powerful and Efficient Control for Image and Video Generation） ![Paper][venue-arxiv]](https://arxiv.org/abs/2408.06070) [![Star](https://img.shields.io/github/stars/JIA-Lab-research/ControlNeXt.svg?style=social&label=Star)](https://github.com/JIA-Lab-research/ControlNeXt) <!-- 08-24 -->
- [**EchoMimic：通过可编辑地标条件实现逼真的音频驱动人像动画**（EchoMimic: Lifelike Audio-Driven Portrait Animations through Editable Landmark Conditions） ![Paper][venue-arxiv]](https://arxiv.org/abs/2407.08136) [![Star](https://img.shields.io/github/stars/antgroup/echomimic.svg?style=social&label=Star)](https://github.com/antgroup/echomimic) <!-- 07-24 -->
- [**LivePortrait：具备拼接与重定向控制的高效人像动画**（LivePortrait: Efficient Portrait Animation with Stitching and Retargeting Control） ![Paper][venue-arxiv]](https://arxiv.org/abs/2407.03168) [![Star](https://img.shields.io/github/stars/KlingAIResearch/LivePortrait.svg?style=social&label=Star)](https://github.com/KlingAIResearch/LivePortrait) <!-- 07-24 -->
- [**Ctrl-V：通过边界框控制物体运动的高保真视频生成**（Ctrl-V: Higher Fidelity Video Generation with Bounding-Box Controlled Object Motion） ![Paper][venue-tmlr]](https://arxiv.org/abs/2406.05630) [![Star](https://img.shields.io/github/stars/oooolga/Ctrl-V.svg?style=social&label=Star)](https://github.com/oooolga/Ctrl-V) <!-- 06-24 -->
- [**Champ：基于 3D 参数化引导的可控且一致的人体图像动画**（Champ: Controllable and Consistent Human Image Animation with 3D Parametric Guidance） ![Paper][venue-eccv]](https://arxiv.org/abs/2403.14781) [![Star](https://img.shields.io/github/stars/fudan-generative-vision/champ.svg?style=social&label=Star)](https://github.com/fudan-generative-vision/champ) <!-- 03-24 -->

**2023**

- [**MagicPose：基于身份感知扩散的逼真人体姿态与面部表情重定向**（MagicPose: Realistic Human Poses and Facial Expressions Retargeting with Identity-aware Diffusion） ![Paper][venue-icml]](https://arxiv.org/abs/2311.12052) [![Star](https://img.shields.io/github/stars/Boese0601/MagicDance.svg?style=social&label=Star)](https://github.com/Boese0601/MagicDance) <!-- 11-23 -->
- [**DynamiCrafter：利用视频扩散先验让开放域图像动起来**（DynamiCrafter: Animating Open-Domain Images with Video Diffusion Priors） ![Paper][venue-eccv]](https://arxiv.org/abs/2310.12190) [![Star](https://img.shields.io/github/stars/Doubiiu/DynamiCrafter.svg?style=social&label=Star)](https://github.com/Doubiiu/DynamiCrafter) <!-- 10-23 -->
- [**HumanSD：面向人体图像生成的原生骨骼引导扩散模型**（HumanSD: A Native Skeleton-Guided Diffusion Model for Human Image Generation） ![Paper][venue-iccv]](https://arxiv.org/abs/2304.04269) [![Star](https://img.shields.io/github/stars/IDEA-Research/HumanSD.svg?style=social&label=Star)](https://github.com/IDEA-Research/HumanSD) <!-- 04-23 -->
- [**Human-Art：连接自然场景与人造场景的通用以人为中心数据集**（Human-Art: A Versatile Human-Centric Dataset Bridging Natural and Artificial Scenes） ![Paper][venue-cvpr]](https://arxiv.org/abs/2303.02760) [![Star](https://img.shields.io/github/stars/IDEA-Research/HumanArt.svg?style=social&label=Star)](https://github.com/IDEA-Research/HumanArt) <!-- 03-23 -->
- [**为文本到图像扩散模型添加条件控制**（Adding Conditional Control to Text-to-Image Diffusion Models） ![Paper][venue-iccv]](https://arxiv.org/abs/2302.05543) [![Star](https://img.shields.io/github/stars/lllyasviel/ControlNet.svg?style=social&label=Star)](https://github.com/lllyasviel/ControlNet) <!-- 02-23 -->

**2020**

- [**用于图像动画的一阶运动模型**（First Order Motion Model for Image Animation） ![Paper][venue-neurips]](https://arxiv.org/abs/2003.00196) [![Star](https://img.shields.io/github/stars/AliaksandrSiarohin/first-order-model.svg?style=social&label=Star)](https://github.com/AliaksandrSiarohin/first-order-model) <!-- 02-20 -->

<a name="sec-8-3-3"></a>

#### 8.3.3. 时序可控视频生成

<p align="center">
  <img src="assets/figures/fig-8-15.jpg" width="60%" alt="图 8.15 — 视频生成中的四种时间控制通道（a）至（d）及其两种可选用法（右）：对噪声或潜变量进行形变，或将信号编码为条件特征。">
</p>
<p align="center"><sub><b>图 8.15.</b> 视频生成中的四种时间控制通道（a）至（d）及其两种可选用法（右）：对噪声或潜变量进行形变，或将信号编码为条件特征。</sub></p>

**2025**

- [**CameraCtrl II：通过相机控制的视频扩散模型进行动态场景探索**（CameraCtrl II: Dynamic Scene Exploration via Camera-Controlled Video Diffusion Models） ![Paper][venue-iccv]](https://arxiv.org/abs/2503.10592) <!-- 03-25 -->
- [**MagicMotion：基于从稠密到稀疏轨迹引导的可控视频生成**（MagicMotion: Controllable Video Generation with Dense-to-Sparse Trajectory Guidance） ![Paper][venue-iccv]](https://arxiv.org/abs/2503.16421) [![Star](https://img.shields.io/github/stars/quanhaol/MagicMotion.svg?style=social&label=Star)](https://github.com/quanhaol/MagicMotion) <!-- 03-25 -->
- [**Recammaster：基于单段视频的相机控制生成式渲染**（Recammaster: Camera-Controlled Generative Rendering From a Single Video） ![Paper][venue-iccv]](https://arxiv.org/abs/2503.11647) [![Star](https://img.shields.io/github/stars/KlingAIResearch/ReCamMaster.svg?style=social&label=Star)](https://github.com/KlingAIResearch/ReCamMaster) <!-- 03-25 -->
- [**TrajectoryCrafter：通过扩散模型重定向单目视频的相机轨迹**（TrajectoryCrafter: Redirecting Camera Trajectory for Monocular Videos via Diffusion Models） ![Paper][venue-iccv]](https://arxiv.org/abs/2503.05638) <!-- 03-25 -->
- [**MotionMatcher：通过运动特征匹配实现文本到视频扩散模型的运动定制**（MotionMatcher: Motion Customization of Text-to-Video Diffusion Models via Motion Feature Matching） ![Paper][venue-arxiv]](https://arxiv.org/abs/2502.13234) <!-- 02-25 -->
- [**CineMaster：面向电影级文本到视频生成的 3D 感知可控框架**（CineMaster: A 3D-Aware and Controllable Framework for Cinematic Text-to-Video Generation） ![Paper][venue-siggraph]](https://arxiv.org/abs/2502.08639) <!-- 02-25 -->
- [**Motionagent：基于运动场智能体的细粒度可控视频生成**（Motionagent: Fine-Grained Controllable Video Generation via Motion Field Agent） ![Paper][venue-iccv]](https://arxiv.org/abs/2502.03207) <!-- 02-25 -->
- [**MotionCanvas：借助可控图像到视频生成进行电影镜头设计**（MotionCanvas: Cinematic Shot Design with Controllable Image-to-Video Generation） ![Paper][venue-siggraph]](https://arxiv.org/abs/2502.04299) <!-- 02-25 -->
- [**以扩散模型为着色器：通过具备 3D 感知能力的视频扩散实现灵活多样的视频生成控制**（Diffusion as Shader: 3D-aware Video Diffusion for Versatile Video Generation Control） ![Paper][venue-siggraph]](https://arxiv.org/abs/2501.03847) [![Star](https://img.shields.io/github/stars/IGL-HKUST/DiffusionAsShader.svg?style=social&label=Star)](https://github.com/IGL-HKUST/DiffusionAsShader) <!-- 01-25 -->
- [**Go-with-the-Flow：使用实时扭曲噪声的运动可控视频扩散模型**（Go-with-the-Flow: Motion-Controllable Video Diffusion Models Using Real-Time Warped Noise） ![Paper][venue-cvpr]](https://arxiv.org/abs/2501.08331) [![Star](https://img.shields.io/github/stars/Eyeline-Labs/Go-with-the-Flow.svg?style=social&label=Star)](https://github.com/Eyeline-Labs/Go-with-the-Flow) <!-- 01-25 -->
- [**GS-DiT：通过高效的稠密 3D 点跟踪，利用伪 4D 高斯场提升视频生成效果**（GS-DiT: Advancing Video Generation with Pseudo 4D Gaussian Fields through Efficient Dense 3D Point Tracking） ![Paper][venue-cvpr]](https://arxiv.org/abs/2501.02690) <!-- 01-25 -->

**2024**

- [**Tora：面向轨迹的视频生成扩散 Transformer**（Tora: Trajectory-oriented Diffusion Transformer for Video Generation） ![Paper][venue-cvpr]](https://arxiv.org/abs/2407.21705) [![Star](https://img.shields.io/github/stars/alibaba/Tora.svg?style=social&label=Star)](https://github.com/alibaba/Tora) <!-- 07-24 -->
- [**MOFA-Video：在冻结的图像到视频扩散模型中通过生成式运动场适配实现可控图像动画**（MOFA-Video: Controllable Image Animation via Generative Motion Field Adaptions in Frozen Image-to-Video Diffusion Model） ![Paper][venue-eccv]](https://arxiv.org/abs/2405.20222) [![Star](https://img.shields.io/github/stars/MyNiuuu/MOFA-Video.svg?style=social&label=Star)](https://github.com/MyNiuuu/MOFA-Video) <!-- 05-24 -->
- [**CameraCtrl：为文本到视频生成实现相机控制**（CameraCtrl: Enabling Camera Control for Text-to-Video Generation） ![Paper][venue-arxiv]](https://arxiv.org/abs/2404.02101) [![Star](https://img.shields.io/github/stars/hehao13/CameraCtrl.svg?style=social&label=Star)](https://github.com/hehao13/CameraCtrl) <!-- 04-24 -->

**2023**

- [**VMC：利用时间注意力适配实现文本到视频扩散模型的视频运动定制**（VMC: Video Motion Customization Using Temporal Attention Adaption for Text-to-Video Diffusion Models） ![Paper][venue-cvpr]](https://arxiv.org/abs/2312.00845) [![Star](https://img.shields.io/github/stars/HyeonHo99/Video-Motion-Customization.svg?style=social&label=Star)](https://github.com/HyeonHo99/Video-Motion-Customization) <!-- 12-23 -->
- [**MotionDirector：文本到视频扩散模型的运动定制**（MotionDirector: Motion Customization of Text-to-Video Diffusion Models） ![Paper][venue-eccv]](https://arxiv.org/abs/2310.08465) [![Star](https://img.shields.io/github/stars/showlab/MotionDirector.svg?style=social&label=Star)](https://github.com/showlab/MotionDirector) <!-- 10-23 -->

**2020**

- [**RAFT：用于光流的循环全对场变换**（RAFT: Recurrent All-Pairs Field Transforms for Optical Flow） ![Paper][venue-eccv]](https://arxiv.org/abs/2003.12039) [![Star](https://img.shields.io/github/stars/princeton-vl/RAFT.svg?style=social&label=Star)](https://github.com/princeton-vl/RAFT) <!-- 03-20 -->

<a name="sec-8-3-4"></a>

#### 8.3.4. 其他可控视频生成

<p align="center">
  <img src="assets/figures/fig-8-16.jpg" width="60%" alt="图 8.16 — 视频生成的其他控制模态（a）至（e）各有一个专属的编码器 E (k) 来实现 κ (k)，图（f）展示了融合 K ≥ 1 个已编码条件的不同方式。">
</p>
<p align="center"><sub><b>图 8.16.</b> 视频生成的其他控制模态（a）至（e）各有一个专属的编码器 <i>E</i><sub><i>k</i></sub> 来实现 κ<sub><i>k</i></sub>，图（f）展示了融合 <i>K</i> ≥ 1 个已编码条件的不同方式。</sub></p>

**2025**

- [**Frame Guidance：视频扩散模型中帧级控制的无训练引导**（Frame Guidance: Training-Free Guidance for Frame-Level Control in Video Diffusion Models） ![Paper][venue-iclr]](https://arxiv.org/abs/2506.07177) [![Star](https://img.shields.io/github/stars/agwmon/frame-guidance.svg?style=social&label=Star)](https://github.com/agwmon/frame-guidance) <!-- 06-25 -->
- [**OmniVDiff：面向生成与理解的全可控视频扩散**（OmniVDiff: Omni Controllable Video Diffusion for Generation and Understanding） ![Paper][venue-aaai]](https://arxiv.org/abs/2504.10825) <!-- 04-25 -->
- [**FullDiT：具备全注意力的多任务视频生成基础模型**（FullDiT: Multi-Task Video Generative Foundation Model with Full Attention） ![Paper][venue-arxiv]](https://arxiv.org/abs/2503.19907) <!-- 03-25 -->
- [**MagicInfinite：用你的文字与声音生成无限时长的说话视频**（MagicInfinite: Generating Infinite Talking Videos with Your Words and Voice） ![Paper][venue-arxiv]](https://arxiv.org/abs/2503.05978) <!-- 03-25 -->
- [**Cafe-Talk：基于多模态粗粒度与细粒度控制生成 3D 说话人脸动画**（Cafe-Talk: Generating 3D Talking Face Animation with Multimodal Coarse- and Fine-grained Control） ![Paper][venue-iclr]](https://arxiv.org/abs/2503.14517) <!-- 03-25 -->
- [**SayAnything：基于条件视频扩散的音频驱动唇形同步**（SayAnything: Audio-Driven Lip Synchronization with Conditional Video Diffusion） ![Paper][venue-arxiv]](https://arxiv.org/abs/2502.11515) <!-- 02-25 -->
- [**OmniHuman-1：重新思考单阶段条件化人体动画模型的规模化**（OmniHuman-1: Rethinking the Scaling-Up of One-Stage Conditioned Human Animation Models） ![Paper][venue-iccv]](https://arxiv.org/abs/2502.01061) <!-- 02-25 -->

**2024**

- [**MuseTalk：通过时空采样实现实时高保真视频配音**（MuseTalk: Real-Time High-Fidelity Video Dubbing via Spatio-Temporal Sampling） ![Paper][venue-arxiv]](https://arxiv.org/abs/2410.10122) [![Star](https://img.shields.io/github/stars/TMElyralab/MuseTalk.svg?style=social&label=Star)](https://github.com/TMElyralab/MuseTalk) <!-- 10-24 -->
- [**UniVST：面向无训练局部视频风格迁移的统一框架**（UniVST: A Unified Framework for Training-Free Localized Video Style Transfer） ![Paper][venue-tpami]](https://arxiv.org/abs/2410.20084) [![Star](https://img.shields.io/github/stars/QuanjianSong/UniVST.svg?style=social&label=Star)](https://github.com/QuanjianSong/UniVST) <!-- 10-24 -->
- [**MegActor：释放原始视频的力量实现生动人像动画**（MegActor: Harness the Power of Raw Video for Vivid Portrait Animation） ![Paper][venue-arxiv]](https://arxiv.org/abs/2405.20851) [![Star](https://img.shields.io/github/stars/megvii-research/megactor.svg?style=social&label=Star)](https://github.com/megvii-research/megactor) <!-- 05-24 -->
- [**MotionCraft：基于物理的零样本视频生成**（MotionCraft: Physics-Based Zero-Shot Video Generation） ![Paper][venue-neurips]](https://arxiv.org/abs/2405.13557) [![Star](https://img.shields.io/github/stars/mezzelfo/MotionCraft.svg?style=social&label=Star)](https://github.com/mezzelfo/MotionCraft) <!-- 05-24 -->
- [**AniPortrait：音频驱动的照片级逼真人像动画合成**（AniPortrait: Audio-Driven Synthesis of Photorealistic Portrait Animation） ![Paper][venue-arxiv]](https://arxiv.org/abs/2403.17694) [![Star](https://img.shields.io/github/stars/Zejun-Yang/AniPortrait.svg?style=social&label=Star)](https://github.com/Zejun-Yang/AniPortrait) <!-- 03-24 -->
- [**音频同步的视觉动画**（Audio-Synchronized Visual Animation） ![Paper][venue-eccv]](https://arxiv.org/abs/2403.05659) [![Star](https://img.shields.io/github/stars/lzhangbj/ASVA.svg?style=social&label=Star)](https://github.com/lzhangbj/ASVA) <!-- 03-24 -->
- [**Fresco：面向零样本视频转换的时空对应关系**（Fresco: Spatial-Temporal Correspondence for Zero-Shot Video Translation） ![Paper][venue-cvpr]](https://arxiv.org/abs/2403.12962) [![Star](https://img.shields.io/github/stars/williamyang1991/FRESCO.svg?style=social&label=Star)](https://github.com/williamyang1991/FRESCO) <!-- 03-24 -->

**2023**

- [**DreamTalk：当情感说话头生成遇上扩散概率模型**（DreamTalk: When Emotional Talking Head Generation Meets Diffusion Probabilistic Models） ![Paper][venue-arxiv]](https://arxiv.org/abs/2312.09767) [![Star](https://img.shields.io/github/stars/ali-vilab/dreamtalk.svg?style=social&label=Star)](https://github.com/ali-vilab/dreamtalk) <!-- 12-23 -->
- [**StyleCrafter：借助风格适配器增强风格化文本到视频生成**（StyleCrafter: Enhancing Stylized Text-to-Video Generation with Style Adapter） ![Paper][venue-siggraph-asia]](https://arxiv.org/abs/2312.00330) [![Star](https://img.shields.io/github/stars/GongyeLiu/StyleCrafter.svg?style=social&label=Star)](https://github.com/GongyeLiu/StyleCrafter) <!-- 12-23 -->

<a name="sec-8-3-5"></a>

#### 8.3.5. 视频编辑

<p align="center">
  <img src="assets/figures/fig-8-17.jpg" width="60%" alt="图 8.17 — 视频编辑的五种相互交叉的范式（a）至（e）应用于同一个任务（上），即在保留布局和运动的同时改变驾驶视频片段的风格。">
</p>
<p align="center"><sub><b>图 8.17.</b> 视频编辑的五种相互交叉的范式（a）至（e）应用于同一个任务（上），即在保留布局和运动的同时改变驾驶视频片段的风格。</sub></p>

**2025**

- [**IVEBench：面向指令引导视频编辑评估的现代基准测试套件**（IVEBench: Modern Benchmark Suite for Instruction-Guided Video Editing Assessment） ![Paper][venue-iclr]](https://arxiv.org/abs/2510.11647) [![Star](https://img.shields.io/github/stars/RyanChenYN/IVEBench.svg?style=social&label=Star)](https://github.com/RyanChenYN/IVEBench) <!-- 10-25 -->
- [**EditVerse：借助上下文学习统一图像与视频的编辑与生成**（EditVerse: Unifying Image and Video Editing and Generation with In-Context Learning） ![Paper][venue-iclr]](https://arxiv.org/abs/2509.20360) <!-- 09-25 -->
- [**UNIC：统一的上下文内视频编辑**（UNIC: Unified In-Context Video Editing） ![Paper][venue-iclr]](https://arxiv.org/abs/2506.04216) <!-- 06-25 -->
- [**FiVE-Bench：用于评估新兴扩散与整流流模型的细粒度视频编辑基准**（FiVE-Bench: A Fine-Grained Video Editing Benchmark for Evaluating Emerging Diffusion and Rectified Flow Models） ![Paper][venue-iccv]](https://arxiv.org/abs/2503.13684) <!-- 03-25 -->
- [**VideoPainter：具备即插即用上下文控制的任意长度视频修复与编辑**（VideoPainter: Any-length Video Inpainting and Editing with Plug-and-Play Context Control） ![Paper][venue-siggraph]](https://arxiv.org/abs/2503.05639) [![Star](https://img.shields.io/github/stars/TencentARC/VideoPainter.svg?style=social&label=Star)](https://github.com/TencentARC/VideoPainter) <!-- 03-25 -->

**2024**

- [**AnyV2V：面向任意视频到视频编辑任务的无微调框架**（AnyV2V: A Tuning-Free Framework For Any Video-to-Video Editing Tasks） ![Paper][venue-tmlr]](https://arxiv.org/abs/2403.14468) [![Star](https://img.shields.io/github/stars/TIGER-AI-Lab/AnyV2V.svg?style=social&label=Star)](https://github.com/TIGER-AI-Lab/AnyV2V) <!-- 03-24 -->

**2023**

- [**Direct Inversion：用 3 行代码提升基于扩散的编辑**（Direct Inversion: Boosting Diffusion-based Editing with 3 Lines of Code） ![Paper][venue-iclr]](https://arxiv.org/abs/2310.01506) [![Star](https://img.shields.io/github/stars/cure-lab/PnPInversion.svg?style=social&label=Star)](https://github.com/cure-lab/PnPInversion) <!-- 10-23 -->
- [**FateZero：融合注意力实现零样本文本驱动视频编辑**（FateZero: Fusing Attentions for Zero-shot Text-based Video Editing） ![Paper][venue-iccv]](https://arxiv.org/abs/2303.09535) [![Star](https://img.shields.io/github/stars/ChenyangQiQi/FateZero.svg?style=social&label=Star)](https://github.com/ChenyangQiQi/FateZero) <!-- 03-23 -->
- [**Text2Video-Zero：文本到图像扩散模型即是零样本视频生成器**（Text2Video-Zero: Text-to-Image Diffusion Models are Zero-Shot Video Generators） ![Paper][venue-iccv]](https://arxiv.org/abs/2303.13439) [![Star](https://img.shields.io/github/stars/Picsart-AI-Research/Text2Video-Zero.svg?style=social&label=Star)](https://github.com/Picsart-AI-Research/Text2Video-Zero) <!-- 03-23 -->

<a name="sec-8-4"></a>

### 8.4. 运动生成

<a name="sec-8-4-1"></a>

#### 8.4.1. 人体运动生成

<p align="center">
  <img src="assets/figures/fig-8-19.jpg" width="60%" alt="图 8.19 — 人体运动生成按两个维度组织：一是条件模态（左），由 κ 编码，二是学习范式（右），可采用返回单一估计值的回归器，也可采用给出多个候选样本的生成模型，图中以扩散模型为例。">
</p>
<p align="center"><sub><b>图 8.19.</b> 人体运动生成按两个维度组织：一是条件模态（左），由 κ 编码，二是学习范式（右），可采用返回单一估计值的回归器，也可采用给出多个候选样本的生成模型，图中以扩散模型为例。</sub></p>

**2023**

- [**MoMask：3D 人体运动的生成式掩码建模**（MoMask: Generative Masked Modeling of 3D Human Motions） ![Paper][venue-cvpr]](https://arxiv.org/abs/2312.00063) [![Star](https://img.shields.io/github/stars/EricGuo5513/momask-codes.svg?style=social&label=Star)](https://github.com/EricGuo5513/momask-codes) <!-- 11-23 -->
- [**QPGesture：基于量化与相位引导的运动匹配实现自然语音驱动手势生成**（QPGesture: Quantization-Based and Phase-Guided Motion Matching for Natural Speech-Driven Gesture Generation） ![Paper][venue-cvpr]](https://arxiv.org/abs/2305.11094) [![Star](https://img.shields.io/github/stars/YoungSeng/QPGesture.svg?style=social&label=Star)](https://github.com/YoungSeng/QPGesture) <!-- 05-23 -->
- [**CIRCLE：在丰富情境环境中采集**（CIRCLE: Capture In Rich Contextual Environments） ![Paper][venue-cvpr]](https://arxiv.org/abs/2303.17912) [![Star](https://img.shields.io/github/stars/Stanford-TML/circle_dataset.svg?style=social&label=Star)](https://github.com/Stanford-TML/circle_dataset) <!-- 03-23 -->
- [**GestureDiffuCLIP：具备 CLIP 潜在表征的手势扩散模型**（GestureDiffuCLIP: Gesture Diffusion Model with CLIP Latents） ![Paper][venue-tog]](https://arxiv.org/abs/2303.14613) <!-- 03-23 -->
- [**音乐驱动的群体编舞**（Music-Driven Group Choreography） ![Paper][venue-cvpr]](https://arxiv.org/abs/2303.12337) [![Star](https://img.shields.io/github/stars/aioz-ai/AIOZ-GDANCE.svg?style=social&label=Star)](https://github.com/aioz-ai/AIOZ-GDANCE) <!-- 03-23 -->
- [**驯服扩散模型用于音频驱动的协同语音手势生成**（Taming Diffusion Models for Audio-Driven Co-Speech Gesture Generation） ![Paper][venue-cvpr]](https://arxiv.org/abs/2303.09119) [![Star](https://img.shields.io/github/stars/Advocate99/DiffGesture.svg?style=social&label=Star)](https://github.com/Advocate99/DiffGesture) <!-- 03-23 -->
- [**T2M-GPT：利用离散表征从文本描述生成人体运动**（T2M-GPT: Generating Human Motion from Textual Descriptions with Discrete Representations） ![Paper][venue-cvpr]](https://arxiv.org/abs/2301.06052) [![Star](https://img.shields.io/github/stars/Mael-zys/T2M-GPT.svg?style=social&label=Star)](https://github.com/Mael-zys/T2M-GPT) <!-- 01-23 -->

**2022**

- [**从文本生成多样且自然的 3D 人体运动**（Generating Diverse and Natural 3D Human Motions from Text） ![Paper][venue-cvpr]](https://doi.org/10.1109/CVPR52688.2022.00509) [![Star](https://img.shields.io/github/stars/EricGuo5513/text-to-motion.svg?style=social&label=Star)](https://github.com/EricGuo5513/text-to-motion) <!-- 22 -->
- [**舞动不息：通过受记忆库约束的流形投影生成无停顿的舞蹈**（You Never Stop Dancing: Non-freezing Dance Generation via Bank-constrained Manifold Projection） ![Paper][venue-neurips]](https://papers.nips.cc/paper_files/paper/2022/hash/40bfe6177e8aed33c982264cf9e6e62c-Abstract-Conference.html) <!-- 22 -->
- [**在潜在空间中通过运动扩散执行你的指令**（Executing your Commands via Motion Diffusion in Latent Space） ![Paper][venue-cvpr]](https://arxiv.org/abs/2212.04048) [![Star](https://img.shields.io/github/stars/ChenFengYe/motion-latent-diffusion.svg?style=social&label=Star)](https://github.com/ChenFengYe/motion-latent-diffusion) <!-- 12-22 -->
- [**从语音生成整体 3D 人体运动**（Generating Holistic 3D Human Motion from Speech） ![Paper][venue-cvpr]](https://arxiv.org/abs/2212.04420) [![Star](https://img.shields.io/github/stars/yhw-yhw/TalkSHOW.svg?style=social&label=Star)](https://github.com/yhw-yhw/TalkSHOW) <!-- 12-22 -->
- [**EDGE：基于音乐的可编辑舞蹈生成**（EDGE: Editable Dance Generation From Music） ![Paper][venue-cvpr]](https://arxiv.org/abs/2211.10658) [![Star](https://img.shields.io/github/stars/Stanford-TML/EDGE.svg?style=social&label=Star)](https://github.com/Stanford-TML/EDGE) <!-- 11-22 -->
- [**HUMANISE：3D 场景中语言条件下的人体运动生成**（HUMANISE: Language-conditioned Human Motion Generation in 3D Scenes） ![Paper][venue-neurips]](https://arxiv.org/abs/2210.09729) [![Star](https://img.shields.io/github/stars/Silverster98/HUMANISE.svg?style=social&label=Star)](https://github.com/Silverster98/HUMANISE) <!-- 10-22 -->
- [**FLAME：基于自由形式语言的运动合成与编辑**（FLAME: Free-Form Language-Based Motion Synthesis & Editing） ![Paper][venue-aaai]](https://arxiv.org/abs/2209.00349) [![Star](https://img.shields.io/github/stars/kakaobrain/flame.svg?style=social&label=Star)](https://github.com/kakaobrain/flame) <!-- 09-22 -->
- [**人体运动扩散模型**（Human Motion Diffusion Model） ![Paper][venue-iclr]](https://arxiv.org/abs/2209.14916) [![Star](https://img.shields.io/github/stars/GuyTevet/motion-diffusion-model.svg?style=social&label=Star)](https://github.com/GuyTevet/motion-diffusion-model) <!-- 09-22 -->
- [**迈向多样且自然的场景感知 3D 人体运动合成**（Towards Diverse and Natural Scene-aware 3D Human Motion Synthesis） ![Paper][venue-cvpr]](https://arxiv.org/abs/2205.13001) <!-- 05-22 -->
- [**BEAT：面向对话手势合成的大规模语义与情感多模态数据集**（BEAT: A Large-Scale Semantic and Emotional Multi-modal Dataset for Conversational Gestures Synthesis） ![Paper][venue-eccv]](https://arxiv.org/abs/2203.05297) <!-- 03-22 -->
- [**MotionCLIP：让人类运动生成进入 CLIP 空间**（MotionCLIP: Exposing Human Motion Generation to CLIP Space） ![Paper][venue-eccv]](https://arxiv.org/abs/2203.08063) [![Star](https://img.shields.io/github/stars/GuyTevet/MotionCLIP.svg?style=social&label=Star)](https://github.com/GuyTevet/MotionCLIP) <!-- 03-22 -->

**2021**

- [**AI 编舞师：借助 AIST++ 生成以音乐为条件的 3D 舞蹈**（AI Choreographer: Music Conditioned 3D Dance Generation with AIST++） ![Paper][venue-iccv]](https://doi.org/10.1109/ICCV48922.2021.01315) <!-- 21 -->
- [**GOAL：为手-物抓取生成 4D 全身运动**（GOAL: Generating 4D Whole-Body Motion for Hand-Object Grasping） ![Paper][venue-cvpr]](https://arxiv.org/abs/2112.11454) [![Star](https://img.shields.io/github/stars/otaheri/GOAL.svg?style=social&label=Star)](https://github.com/otaheri/GOAL) <!-- 12-21 -->
- [**SAGA：考虑接触的随机全身抓取**（SAGA: Stochastic Whole-Body Grasping with Contact） ![Paper][venue-eccv]](https://arxiv.org/abs/2112.10103) <!-- 12-21 -->
- [**随机场景感知运动预测**（Stochastic Scene-Aware Motion Prediction） ![Paper][venue-iccv]](https://arxiv.org/abs/2108.08284) <!-- 08-21 -->
- [**BABEL：带英文标签的身体、动作与行为**（BABEL: Bodies, Action and Behavior With English Labels） ![Paper][venue-cvpr]](https://arxiv.org/abs/2106.09696) [![Star](https://img.shields.io/github/stars/abhinanda-punnakkal/BABEL.svg?style=social&label=Star)](https://github.com/abhinanda-punnakkal/BABEL) <!-- 06-21 -->

**2020**

- [**Action2Motion：条件化的 3D 人体运动生成**（Action2Motion: Conditioned Generation of 3D Human Motions） ![Paper][venue-acmmm]](https://arxiv.org/abs/2007.15240) [![Star](https://img.shields.io/github/stars/EricGuo5513/action-to-motion.svg?style=social&label=Star)](https://github.com/EricGuo5513/action-to-motion) <!-- 07-20 -->
- [**结合场景上下文的长时人体运动预测**（Long-Term Human Motion Prediction with Scene Context） ![Paper][venue-eccv]](https://arxiv.org/abs/2007.03672) [![Star](https://img.shields.io/github/stars/ZheC/GTA-IM-Dataset.svg?style=social&label=Star)](https://github.com/ZheC/GTA-IM-Dataset) <!-- 07-20 -->
- [**结构感知的人体动作生成**（Structure-Aware Human-Action Generation） ![Paper][venue-eccv]](https://arxiv.org/abs/2007.01971) [![Star](https://img.shields.io/github/stars/PingYu-iris/SA-GCN.svg?style=social&label=Star)](https://github.com/PingYu-iris/SA-GCN) <!-- 07-20 -->
- [**协同语音手势动画的风格迁移：多说话人条件混合方法**（Style Transfer for Co-speech Gesture Animation: A Multi-speaker Conditional-Mixture Approach） ![Paper][venue-eccv]](https://arxiv.org/abs/2007.12553) [![Star](https://img.shields.io/github/stars/chahuja/mix-stage.svg?style=social&label=Star)](https://github.com/chahuja/mix-stage) <!-- 07-20 -->

**2020 年以前**

- [**学习对话手势的个体风格**（Learning Individual Styles of Conversational Gesture） ![Paper][venue-cvpr]](https://arxiv.org/abs/1906.04160) [![Star](https://img.shields.io/github/stars/amirbar/speech2gesture.svg?style=social&label=Star)](https://github.com/amirbar/speech2gesture) <!-- 06-19 -->

<a name="sec-8-4-2"></a>

#### 8.4.2. 动物运动生成

<p align="center">
  <img src="assets/figures/fig-8-20.jpg" width="60%" alt="图 8.20 — 跨物种运动生成的抽象过程：人类与动物运动语料库为共享表征提供支持，依物种而异的调制机制对特征进行调整，以动作为条件的采样器为选定的骨架生成运动。">
</p>
<p align="center"><sub><b>图 8.20.</b> 跨物种运动生成的抽象过程：人类与动物运动语料库为共享表征提供支持，依物种而异的调制机制对特征进行调整，以动作为条件的采样器为选定的骨架生成运动。</sub></p>

**2025**

- [**AniMo：面向文本驱动动物运动生成的物种感知模型**（AniMo: Species-Aware Model for Text-Driven Animal Motion Generation） ![Paper][venue-cvpr]](https://openaccess.thecvf.com/content/CVPR2025/html/Wang_AniMo_Species-Aware_Model_for_Text-Driven_Animal_Motion_Generation_CVPR_2025_paper.html) <!-- 25 -->
- [**X-MoGen：跨人类与动物的统一运动生成**（X-MoGen: Unified Motion Generation Across Humans and Animals） ![Paper][venue-aaai]](https://arxiv.org/abs/2508.05162) <!-- 08-25 -->

**2024**

- [**利用自然环境中采集的动作捕捉数据评测单目 3D 犬类姿态估计方法**（Benchmarking Monocular 3D Dog Pose Estimation Using In-The-Wild Motion Capture Data） ![Paper][venue-arxiv]](https://arxiv.org/abs/2406.14412) <!-- 06-24 -->
- [**Motion Avatar：生成可做任意动作的人类与动物化身**（Motion Avatar: Generate Human and Animal Avatars with Arbitrary Motion） ![Paper][venue-bmvc]](https://arxiv.org/abs/2405.11286) [![Star](https://img.shields.io/github/stars/steve-zeyu-zhang/MotionAvatar.svg?style=social&label=Star)](https://github.com/steve-zeyu-zhang/MotionAvatar) <!-- 05-24 -->

**2023**

- [**OmniMotionGPT：有限数据下的动物运动生成**（OmniMotionGPT: Animal Motion Generation with Limited Data） ![Paper][venue-cvpr]](https://arxiv.org/abs/2311.18303) <!-- 11-23 -->
- [**单动作扩散模型**（Single Motion Diffusion） ![Paper][venue-iclr]](https://arxiv.org/abs/2302.05905) [![Star](https://img.shields.io/github/stars/SinMDM/SinMDM.svg?style=social&label=Star)](https://github.com/SinMDM/SinMDM) <!-- 02-23 -->

**2021**

- [**4DComplete：超越可观测表面的非刚性运动估计**（4DComplete: Non-Rigid Motion Estimation Beyond the Observable Surface） ![Paper][venue-iccv]](https://arxiv.org/abs/2105.01905) [![Star](https://img.shields.io/github/stars/rabbityl/DeformingThings4D.svg?style=social&label=Star)](https://github.com/rabbityl/DeformingThings4D) <!-- 05-21 -->

**2020**

- [**RGBD-Dog：从 RGBD 传感器预测犬类姿态**（RGBD-Dog: Predicting Canine Pose from RGBD Sensors） ![Paper][venue-cvpr]](https://arxiv.org/abs/2004.07788) [![Star](https://img.shields.io/github/stars/CAMERA-Bath/RGBD-Dog.svg?style=social&label=Star)](https://github.com/CAMERA-Bath/RGBD-Dog) <!-- 04-20 -->

<a name="sec-8-4-3"></a>

#### 8.4.3. 车辆运动规划

<p align="center">
  <img src="assets/figures/fig-8-21.jpg" width="72%" alt="图 8.21 — 将车辆运动规划表述为条件轨迹生成：向量化编码器对地图折线和智能体间的交互进行表征，多模态解码器生成候选的未来轨迹。">
</p>
<p align="center"><sub><b>图 8.21.</b> 将车辆运动规划表述为条件轨迹生成：向量化编码器对地图折线和智能体间的交互进行表征，多模态解码器生成候选的未来轨迹。</sub></p>

**2023**

- [**MotionDiffuser：利用扩散的可控多智能体运动预测**（MotionDiffuser: Controllable Multi-Agent Motion Prediction Using Diffusion） ![Paper][venue-cvpr]](https://arxiv.org/abs/2306.03083) <!-- 06-23 -->

**2022**

- [**利用时空图注意力 Transformer 进行自动驾驶轨迹预测**（Trajectory Prediction for Autonomous Driving Using Spatial-Temporal Graph Attention Transformer） ![Paper][venue-t--its]](https://doi.org/10.1109/TITS.2022.3164450) <!-- 22 -->
- [**Wayformer：通过简单高效的注意力网络进行运动预测**（Wayformer: Motion Forecasting via Simple & Efficient Attention Networks） ![Paper][venue-icra]](https://arxiv.org/abs/2207.05844) <!-- 07-22 -->

**2021**

- [**DenseTNT：基于稠密目标集的端到端轨迹预测**（DenseTNT: End-to-end Trajectory Prediction from Dense Goal Sets） ![Paper][venue-iccv]](https://arxiv.org/abs/2108.09640) <!-- 08-21 -->

**2020**

- [**Trajectron++：利用异构数据预测符合动力学约束的轨迹**（Trajectron++: Dynamically-Feasible Trajectory Forecasting with Heterogeneous Data） ![Paper][venue-eccv]](https://doi.org/10.1007/978-3-030-58523-5_40) [![Star](https://img.shields.io/github/stars/StanfordASL/Trajectron-plus-plus.svg?style=social&label=Star)](https://github.com/StanfordASL/Trajectron-plus-plus) <!-- 20 -->
- [**学习用于运动预测的车道图表征**（Learning Lane Graph Representations for Motion Forecasting） ![Paper][venue-eccv]](https://arxiv.org/abs/2007.13732) [![Star](https://img.shields.io/github/stars/uber-research/LaneGCN.svg?style=social&label=Star)](https://github.com/uber-research/LaneGCN) <!-- 07-20 -->

**2020 年以前**

- [**Argoverse：借助丰富地图的 3D 跟踪与预测**（Argoverse: 3D Tracking and Forecasting With Rich Maps） ![Paper][venue-cvpr]](https://arxiv.org/abs/1911.02620) [![Star](https://img.shields.io/github/stars/argoverse/argoverse-api.svg?style=social&label=Star)](https://github.com/argoverse/argoverse-api) <!-- 11-19 -->
- [**Social GAN：利用生成对抗网络生成符合社会规范的轨迹**（Social GAN: Socially Acceptable Trajectories With Generative Adversarial Networks） ![Paper][venue-cvpr]](https://arxiv.org/abs/1803.10892) [![Star](https://img.shields.io/github/stars/agrimgupta92/sgan.svg?style=social&label=Star)](https://github.com/agrimgupta92/sgan) <!-- 03-18 -->

<a name="sec-8-4-4"></a>

#### 8.4.4. 运动编辑

<p align="center">
  <img src="assets/figures/fig-8-22.jpg" width="60%" alt="图 8.22 — 四种运动编辑机制：（a）在补全缺失帧的同时重新插入已知状态，（b）以根节点路径或关节目标引导去噪，（c）利用编辑损失，通过固定的解码器优化初始噪声，以及（d）根据文本编辑原始运动，采用训练得到的编辑器，或迭代执行基本编辑操作。">
</p>
<p align="center"><sub><b>图 8.22.</b> 四种运动编辑机制：（a）在补全缺失帧的同时重新插入已知状态，（b）以根节点路径或关节目标引导去噪，（c）利用编辑损失，通过固定的解码器优化初始噪声，以及（d）根据文本编辑原始运动，采用训练得到的编辑器，或迭代执行基本编辑操作。</sub></p>

**2024**

- [**MotionFix：文本驱动的 3D 人体运动编辑**（MotionFix: Text-Driven 3D Human Motion Editing） ![Paper][venue-siggraph-asia]](https://arxiv.org/abs/2408.00712) <!-- 08-24 -->
- [**基于扩散模型的灵活运动中间帧生成**（Flexible Motion In-betweening with Diffusion Models） ![Paper][venue-siggraph]](https://arxiv.org/abs/2405.11126) <!-- 05-24 -->

**2023**

- [**引导运动扩散用于可控人体运动合成**（Guided Motion Diffusion for Controllable Human Motion Synthesis） ![Paper][venue-iccv]](https://doi.org/10.1109/ICCV51070.2023.00205) <!-- 23 -->
- [**基于自然语言的迭代式运动编辑**（Iterative Motion Editing with Natural Language） ![Paper][venue-siggraph]](https://arxiv.org/abs/2312.11538) <!-- 12-23 -->
- [**对扩散噪声进行优化可为运动提供通用先验**（Optimizing Diffusion Noise Can Serve As Universal Motion Priors） ![Paper][venue-cvpr]](https://arxiv.org/abs/2312.11994) <!-- 12-23 -->
- [**OmniControl：在任意时间控制任意关节的人体运动生成**（OmniControl: Control Any Joint at Any Time for Human Motion Generation） ![Paper][venue-iclr]](https://arxiv.org/abs/2310.08580) [![Star](https://img.shields.io/github/stars/neu-3dvi/OmniControl.svg?style=social&label=Star)](https://github.com/neu-3dvi/OmniControl) <!-- 10-23 -->
- [**作为生成先验的人体运动扩散**（Human Motion Diffusion as a Generative Prior） ![Paper][venue-iclr]](https://arxiv.org/abs/2303.01418) [![Star](https://img.shields.io/github/stars/priorMDM/priorMDM.svg?style=social&label=Star)](https://github.com/priorMDM/priorMDM) <!-- 03-23 -->

**2021**

- [**鲁棒运动中间帧生成**（Robust motion in-betweening） ![Paper][venue-tog]](https://arxiv.org/abs/2102.04942) [![Star](https://img.shields.io/github/stars/ubisoft/ubisoft-laforge-animation-dataset.svg?style=social&label=Star)](https://github.com/ubisoft/ubisoft-laforge-animation-dataset) <!-- 02-21 -->

<a name="sec-8-5"></a>

### 8.5. 4D 空间生成

<p align="center">
  <img src="assets/figures/fig-8-23.jpg" width="60%" alt="图 8.23 — 按条件输入划分的 4D 空间生成，(a)–(e)，含两种代表性策略：(i) 从冻结的扩散先验中进行得分蒸馏（虚线：SDS 反馈），(ii) 生成视频或多视角目标，再重建动态 3D 资产。">
</p>
<p align="center"><sub><b>图 8.23.</b> 按条件输入划分的 4D 空间生成，(a)–(e)，含两种代表性策略：(i) 从冻结的扩散先验中进行得分蒸馏（虚线：SDS 反馈），(ii) 生成视频或多视角目标，再重建动态 3D 资产。</sub></p>

**2025**

- [**利用感知光照衰减的 3D 高斯溅射，实现适应移动光源的结肠镜场景重建**（Moving Light Adaptive Colonoscopy Reconstruction via Illumination-Attenuation-Aware 3D Gaussian Splatting） ![Paper][venue-arxiv]](https://arxiv.org/abs/2510.18739) [![Star](https://img.shields.io/github/stars/haowang020110/ColIAGS.svg?style=social&label=Star)](https://github.com/haowang020110/ColIAGS) <!-- 10-25 -->

**2024**

- [**通过高斯溅射与对比学习实现稀疏输入下的 3D 一致人体化身**（3D-Consistent Human Avatars with Sparse Inputs via Gaussian Splatting and Contrastive Learning） ![Paper][venue-arxiv]](https://arxiv.org/abs/2408.09663) <!-- 08-24 -->
- [**基于语义引导高斯溅射的拓扑感知人体化身**（Topology-aware Human Avatars with Semantically-guided Gaussian Splatting） ![Paper][venue-arxiv]](https://arxiv.org/abs/2408.09665) <!-- 08-24 -->

**2023**

- [**Vid2Avatar：通过自监督场景分解，从自然环境下拍摄的视频重建 3D 化身**（Vid2Avatar: 3D Avatar Reconstruction from Videos in the Wild via Self-supervised Scene Decomposition） ![Paper][venue-cvpr]](https://arxiv.org/abs/2302.11566) [![Star](https://img.shields.io/github/stars/MoyGcc/vid2avatar.svg?style=social&label=Star)](https://github.com/MoyGcc/vid2avatar) <!-- 02-23 -->

<a name="sec-8-5-1"></a>

#### 8.5.1. 文本到 4D 生成

**2025**

- [**TextMesh4D：零样本文本到 4D 网格生成**（TextMesh4D: Zero-shot Text-to-4D Mesh Generation） ![Paper][venue-arxiv]](https://arxiv.org/abs/2506.24121) <!-- 06-25 -->

**2024**

- [**通过 MLLM 引导的高斯溅射实现 3D 场景的高效物理仿真**（Efficient Physics Simulation for 3D Scenes via MLLM-Guided Gaussian Splatting） ![Paper][venue-iccv]](https://arxiv.org/abs/2411.12789) <!-- 11-24 -->
- [**AvatarGO：零样本 4D 人-物交互生成与动画**（AvatarGO: Zero-shot 4D Human-Object Interaction Generation and Animation） ![Paper][venue-iclr]](https://arxiv.org/abs/2410.07164) <!-- 10-24 -->
- [**CT4D：利用可动网格实现一致的文本到 4D 生成**（CT4D: Consistent Text-to-4D Generation with Animatable Meshes） ![Paper][venue-arxiv]](https://arxiv.org/abs/2408.08342) <!-- 08-24 -->
- [**Comp4D：LLM 引导的组合式 4D 场景生成**（Comp4D: LLM-Guided Compositional 4D Scene Generation） ![Paper][venue-arxiv]](https://arxiv.org/abs/2403.16993) <!-- 03-24 -->

**2023**

- [**对齐你的高斯基元：利用动态 3D 高斯基元与组合扩散模型从文本生成 4D 内容**（Align Your Gaussians: Text-to-4D with Dynamic 3D Gaussians and Composed Diffusion Models） ![Paper][venue-cvpr]](https://arxiv.org/abs/2312.13763) <!-- 12-23 -->
- [**4D-fy：利用混合分数蒸馏采样进行文本到 4D 生成**（4D-fy: Text-to-4D Generation Using Hybrid Score Distillation Sampling） ![Paper][venue-cvpr]](https://arxiv.org/abs/2311.17984) [![Star](https://img.shields.io/github/stars/sherwinbahmani/4dfy.svg?style=social&label=Star)](https://github.com/sherwinbahmani/4dfy) <!-- 11-23 -->
- [**文本与图像引导 4D 场景生成的统一方法**（A Unified Approach for Text-and Image-Guided 4D Scene Generation） ![Paper][venue-cvpr]](https://arxiv.org/abs/2311.16854) <!-- 11-23 -->
- [**用于高保真单目动态场景重建的可变形 3D 高斯**（Deformable 3D Gaussians for High-Fidelity Monocular Dynamic Scene Reconstruction） ![Paper][venue-cvpr]](https://arxiv.org/abs/2309.13101) [![Star](https://img.shields.io/github/stars/ingra14m/Deformable-3D-Gaussians.svg?style=social&label=Star)](https://github.com/ingra14m/Deformable-3D-Gaussians) <!-- 09-23 -->
- [**文本到 4D 动态场景生成**（Text-To-4D Dynamic Scene Generation） ![Paper][venue-icml]](https://arxiv.org/abs/2301.11280) <!-- 01-23 -->

**2022**

- [**AvatarCLIP：零样本文本驱动的 3D 化身生成与动画**（AvatarCLIP: zero-shot text-driven generation and animation of 3D avatars） ![Paper][venue-tog]](https://arxiv.org/abs/2205.08535) [![Star](https://img.shields.io/github/stars/hongfz16/AvatarCLIP.svg?style=social&label=Star)](https://github.com/hongfz16/AvatarCLIP) <!-- 05-22 -->

<a name="sec-8-5-2"></a>

#### 8.5.2. 图像到 4D 生成

**2025**

- [**Free4D：具备时空一致性的无微调 4D 场景生成**（Free4D: Tuning-Free 4D Scene Generation with Spatial-Temporal Consistency） ![Paper][venue-iccv]](https://arxiv.org/abs/2503.20785) [![Star](https://img.shields.io/github/stars/TQTQliu/Free4D.svg?style=social&label=Star)](https://github.com/TQTQliu/Free4D) <!-- 03-25 -->

**2024**

- [**利用 4D 扩散 Transformer 生成 360 度人体视频**（360-degree Human Video Generation with 4D Diffusion Transformer） ![Paper][venue-tog]](https://doi.org/10.1145/3687980) <!-- 24 -->
- [**GenXD：生成任意 3D 与 4D 场景**（GenXD: Generating Any 3D and 4D Scenes） ![Paper][venue-iclr]](https://arxiv.org/abs/2411.02319) <!-- 11-24 -->
- [**Disco4D：从单张图像解耦式生成与动画化 4D 人体**（Disco4D: Disentangled 4D Human Generation and Animation from a Single Image） ![Paper][venue-cvpr]](https://arxiv.org/abs/2409.17280) <!-- 09-24 -->
- [**EG4D：无需分数蒸馏的显式 4D 物体生成**（EG4D: Explicit Generation of 4D Object without Score Distillation） ![Paper][venue-iclr]](https://arxiv.org/abs/2405.18132) [![Star](https://img.shields.io/github/stars/jasongzy/EG4D.svg?style=social&label=Star)](https://github.com/jasongzy/EG4D) <!-- 05-24 -->
- [**Diffusion2：通过组合视频扩散模型与多视角扩散模型的得分函数生成动态 3D 内容**（Diffusion2: Dynamic 3D Content Generation via Score Composition of Video and Multi-view Diffusion Models） ![Paper][venue-iclr]](https://arxiv.org/abs/2404.02148) [![Star](https://img.shields.io/github/stars/LogosIntelligenceLab/diffusion-square.svg?style=social&label=Star)](https://github.com/LogosIntelligenceLab/diffusion-square) <!-- 04-24 -->

**2023**

- [**DreamGaussian4D：生成式 4D 高斯溅射**（DreamGaussian4D: Generative 4D Gaussian Splatting） ![Paper][venue-arxiv]](https://arxiv.org/abs/2312.17142) [![Star](https://img.shields.io/github/stars/jiawei-ren/dreamgaussian4d.svg?style=social&label=Star)](https://github.com/jiawei-ren/dreamgaussian4d) <!-- 12-23 -->
- [**Animate124：将单张图像动画化为 4D 动态场景**（Animate124: Animating One Image to 4D Dynamic Scene） ![Paper][venue-arxiv]](https://arxiv.org/abs/2311.14603) <!-- 11-23 -->

<a name="sec-8-5-3"></a>

#### 8.5.3. 视频到 4D 生成

**2025**

- [**V2M4：从单段单目视频重建 4D 网格动画**（V2M4: 4D Mesh Animation Reconstruction from a Single Monocular Video） ![Paper][venue-iccv]](https://arxiv.org/abs/2503.09631) [![Star](https://img.shields.io/github/stars/WindVChen/V2M4.svg?style=social&label=Star)](https://github.com/WindVChen/V2M4) <!-- 03-25 -->

**2024**

- [**DreamMesh4D：基于稀疏控制的高斯-网格混合表示的视频到 4D 生成**（DreamMesh4D: Video-to-4D Generation with Sparse-Controlled Gaussian-Mesh Hybrid Representation） ![Paper][venue-neurips]](https://arxiv.org/abs/2410.06756) <!-- 10-24 -->
- [**L4GM：大型 4D 高斯重建模型**（L4GM: Large 4D Gaussian Reconstruction Model） ![Paper][venue-neurips]](https://arxiv.org/abs/2406.10324) <!-- 06-24 -->
- [**4Diffusion：面向 4D 生成的多视角视频扩散模型**（4Diffusion: Multi-view Video Diffusion Model for 4D Generation） ![Paper][venue-neurips]](https://arxiv.org/abs/2405.20674) <!-- 05-24 -->
- [**SC4D：稀疏控制的视频到 4D 生成与运动迁移**（SC4D: Sparse-Controlled Video-to-4D Generation and Motion Transfer） ![Paper][venue-eccv]](https://arxiv.org/abs/2404.03736) [![Star](https://img.shields.io/github/stars/JarrentWu1031/SC4D.svg?style=social&label=Star)](https://github.com/JarrentWu1031/SC4D) <!-- 04-24 -->
- [**Efficient4D：从单视角视频快速生成动态 3D 物体**（Efficient4D: Fast Dynamic 3D Object Generation from a Single-view Video） ![Paper][venue-ijcv]](https://arxiv.org/abs/2401.08742) [![Star](https://img.shields.io/github/stars/LogosIntelligenceLab/Efficient4D.svg?style=social&label=Star)](https://github.com/LogosIntelligenceLab/Efficient4D) <!-- 01-24 -->

**2023**

- [**4DGen：基于条件引导生成具备时空一致性的 4D 内容**（4DGen: Grounded 4D Content Generation with Spatial-temporal Consistency） ![Paper][venue-arxiv]](https://arxiv.org/abs/2312.17225) <!-- 12-23 -->
- [**Consistent4D：从单目视频生成一致的 360° 动态物体**（Consistent4D: Consistent 360° Dynamic Object Generation from Monocular Video） ![Paper][venue-iclr]](https://arxiv.org/abs/2311.02848) <!-- 11-23 -->

<a name="sec-8-5-4"></a>

#### 8.5.4. 3D 到 4D 生成

**2025**

- [**Puppeteer：为你的 3D 模型绑定骨骼并制作动画**（Puppeteer: Rig and Animate Your 3D Models） ![Paper][venue-neurips]](https://arxiv.org/abs/2508.10898) [![Star](https://img.shields.io/github/stars/Seed3D/Puppeteer.svg?style=social&label=Star)](https://github.com/Seed3D/Puppeteer) <!-- 08-25 -->
- [**AnimateAnyMesh：面向文本驱动通用网格动画的前馈 4D 基础模型**（AnimateAnyMesh: A Feed-Forward 4D Foundation Model for Text-Driven Universal Mesh Animation） ![Paper][venue-iccv]](https://arxiv.org/abs/2506.09982) <!-- 06-25 -->
- [**MagicArticulate：让你的 3D 模型具备关节化就绪状态**（MagicArticulate: Make Your 3D Models Articulation-Ready） ![Paper][venue-cvpr]](https://arxiv.org/abs/2502.12135) [![Star](https://img.shields.io/github/stars/Seed3D/MagicArticulate.svg?style=social&label=Star)](https://github.com/Seed3D/MagicArticulate) <!-- 02-25 -->
- [**RigAnything：面向多样化 3D 资产的无模板自回归绑定**（RigAnything: Template-Free Autoregressive Rigging for Diverse 3D Assets） ![Paper][venue-tog]](https://arxiv.org/abs/2502.09615) [![Star](https://img.shields.io/github/stars/Isabella98Liu/RigAnything.svg?style=social&label=Star)](https://github.com/Isabella98Liu/RigAnything) <!-- 02-25 -->

**2024**

- [**ElastoGen：4D 生成式弹性动力学**（ElastoGen: 4D Generative Elastodynamics） ![Paper][venue-aaai]](https://arxiv.org/abs/2405.15056) <!-- 05-24 -->

**2023**

- [**HyperDiffusion：利用权重空间扩散生成隐式神经场**（HyperDiffusion: Generating Implicit Neural Fields with Weight-Space Diffusion） ![Paper][venue-iccv]](https://arxiv.org/abs/2303.17015) [![Star](https://img.shields.io/github/stars/Rgtemze/HyperDiffusion.svg?style=social&label=Star)](https://github.com/Rgtemze/HyperDiffusion) <!-- 03-23 -->

**2022**

- [**从稀疏到稠密的动态 3D 面部表情生成**（Sparse to Dense Dynamic 3D Facial Expression Generation） ![Paper][venue-cvpr]](https://doi.org/10.1109/CVPR52688.2022.01974) <!-- 22 -->

<a name="sec-8-5-5"></a>

#### 8.5.5. 多条件 4D 生成

**2024**

- [**Sketch-2-4D：草图驱动的动态 3D 场景生成**（Sketch-2-4D: Sketch driven dynamic 3D scene generation） ![Paper][venue-graph-model]](https://doi.org/10.1016/j.gmod.2024.101231) <!-- 24 -->
- [**Phy124：从单张图像快速进行物理驱动的 4D 内容生成**（Phy124: Fast Physics-Driven 4D Content Generation from a Single Image） ![Paper][venue-arxiv]](https://arxiv.org/abs/2409.07179) <!-- 09-24 -->
- [**MagicDrive3D：面向街景任意视角渲染的可控 3D 生成**（MagicDrive3D: Controllable 3D Generation for Any-View Rendering in Street Scenes） ![Paper][venue-wacv]](https://arxiv.org/abs/2405.14475) <!-- 05-24 -->

<a name="sec-8-6"></a>

### 8.6. 世界建模

<p align="center">
  <img src="assets/figures/fig-8-24.jpg" width="72%" alt="图 8.24 — 世界建模的三种范式，均为转移 Ŝ(t+1) = W (θ)(S(t), A(t), O(t)) 的实例，区别在于预测内容：(a) 潜状态，(b) 未来观测，(c) 另一智能体的心理状态与下一动作。">
</p>
<p align="center"><sub><b>图 8.24.</b> 世界建模的三种范式，均为转移 <i>Ŝ</i>(<i>t</i>+1) = <i>W</i><sub>θ</sub>(<i>S</i>(<i>t</i>), <i>A</i>(<i>t</i>), <i>O</i>(<i>t</i>)) 的实例，区别在于预测内容：(a) 潜状态，(b) 未来观测，(c) 另一智能体的心理状态与下一动作。</sub></p>

**2025**

- [**具身 AI 智能体：对世界进行建模**（Embodied AI Agents: Modeling the World） ![Paper][venue-arxiv]](https://arxiv.org/abs/2506.22355) <!-- 06-25 -->

<a name="sec-8-6-1"></a>

#### 8.6.1. 表征式世界模型

**2026**

- [**从词语到世界：大语言模型能否成为基于文本的隐式世界模型？**（From Word to World: Can Large Language Models be Implicit Text-based World Models?） ![Paper][venue-acl]](https://aclanthology.org/2026.acl-long.366/) [![Star](https://img.shields.io/github/stars/X1AOX1A/Word2World.svg?style=social&label=Star)](https://github.com/X1AOX1A/Word2World) <!-- 26 -->
- [**LeWorldModel：基于像素的稳定端到端联合嵌入预测架构**（LeWorldModel: Stable End-to-End Joint-Embedding Predictive Architecture from Pixels） ![Paper][venue-arxiv]](https://arxiv.org/abs/2603.19312) [![Star](https://img.shields.io/github/stars/lucas-maes/le-wm.svg?style=social&label=Star)](https://github.com/lucas-maes/le-wm) <!-- 03-26 -->

**2025**

- [**LeJEPA：无需启发式的可证明且可扩展自监督学习**（LeJEPA: Provable and Scalable Self-Supervised Learning Without the Heuristics） ![Paper][venue-arxiv]](https://arxiv.org/abs/2511.08544) [![Star](https://img.shields.io/github/stars/galilai-group/lejepa.svg?style=social&label=Star)](https://github.com/galilai-group/lejepa) <!-- 11-25 -->
- [**LLM-JEPA：大语言模型遇上联合嵌入预测架构**（LLM-JEPA: Large Language Models Meet Joint Embedding Predictive Architectures） ![Paper][venue-iclr]](https://arxiv.org/abs/2509.14252) [![Star](https://img.shields.io/github/stars/galilai-group/llm-jepa.svg?style=social&label=Star)](https://github.com/galilai-group/llm-jepa) <!-- 09-25 -->
- [**回到特征：DINO 作为视频世界模型的基础**（Back to the Features: DINO as a Foundation for Video World Models） ![Paper][venue-arxiv]](https://arxiv.org/abs/2507.19468) <!-- 07-25 -->
- [**AETHER：几何感知的统一世界建模**（AETHER: Geometric-Aware Unified World Modeling） ![Paper][venue-iccv]](https://arxiv.org/abs/2503.18945) <!-- 03-25 -->

**2024**

- [**重新审视用于从视频学习视觉表征的特征预测**（Revisiting Feature Prediction for Learning Visual Representations from Video） ![Paper][venue-tmlr]](https://arxiv.org/abs/2404.08471) [![Star](https://img.shields.io/github/stars/facebookresearch/jepa.svg?style=social&label=Star)](https://github.com/facebookresearch/jepa) <!-- 02-24 -->

**2023**

- [**UniWorld：通过世界模型进行自动驾驶预训练**（UniWorld: Autonomous Driving Pre-training via World Models） ![Paper][venue-arxiv]](https://arxiv.org/abs/2308.07234) <!-- 08-23 -->
- [**学习用语言为世界建模**（Learning to Model the World With Language） ![Paper][venue-icml]](https://arxiv.org/abs/2308.01399) <!-- 07-23 -->

<a name="sec-8-6-2"></a>

#### 8.6.2. 生成式世界模型

**2026**

- [**Ψ-0.6：统一视觉-语言世界模型中的自适应思维流**（Ψ-0.6: Adaptive Streams of Thought in a Unified Vision-Language World Model） ![Paper][venue-arxiv]](https://arxiv.org/abs/2610.32177) <!-- 10-26 -->
- [**Atlas：面向空间智能的世界模型**（Atlas: A World Model for Spatial Intelligence） ![Paper][venue-project]](https://www.worldlabs.ai/blog/atlas) <!-- 26 -->
- [**Code2Worlds-2：面向具身世界仿真、符合物理规律的智能体运行框架**（Code2Worlds-2: Physically Plausible Agent Harness for Embodied World Simulation） ![Paper][venue-arxiv]](https://arxiv.org/abs/2610.17651) [![Star](https://img.shields.io/github/stars/AIGeeksGroup/Code2Worlds-2.svg?style=social&label=Star)](https://github.com/AIGeeksGroup/Code2Worlds-2) <!-- 10-26 -->
- [**ChronoAgentic：基于代码的多智能体世界模拟器，用于构建以物理规律为基础的仿真环境**（ChronoAgentic: A Code-based Multi-Agent World Simulator for Physically Grounded Simulation Construction） ![Paper][venue-arxiv]](https://arxiv.org/abs/2605.14398) <!-- 05-26 -->
- [**Code2Worlds：使编程大语言模型具备生成 4D 世界的能力**（Code2Worlds: Empowering Coding LLMs for 4D World Generation） ![Paper][venue-arxiv]](https://arxiv.org/abs/2602.11757) [![Star](https://img.shields.io/github/stars/AIGeeksGroup/Code2Worlds.svg?style=social&label=Star)](https://github.com/AIGeeksGroup/Code2Worlds) <!-- 02-26 -->

**2025**

- [**Emu3.5：原生多模态模型是世界学习者**（Emu3.5: Native Multimodal Models are World Learners） ![Paper][venue-arxiv]](https://arxiv.org/abs/2510.26583) [![Star](https://img.shields.io/github/stars/baaivision/Emu3.5.svg?style=social&label=Star)](https://github.com/baaivision/Emu3.5) <!-- 10-25 -->

**2024**

- [**DriveArena：自动驾驶闭环生成式仿真平台**（DriveArena: A Closed-Loop Generative Simulation Platform for Autonomous Driving） ![Paper][venue-iccv]](https://arxiv.org/abs/2408.00415) [![Star](https://img.shields.io/github/stars/PJLab-ADG/DriveArena.svg?style=social&label=Star)](https://github.com/PJLab-ADG/DriveArena) <!-- 08-24 -->
- [**OccSora：作为自动驾驶世界模拟器的 4D 占用生成模型**（OccSora: 4D Occupancy Generation Models as World Simulators for Autonomous Driving） ![Paper][venue-tip]](https://arxiv.org/abs/2405.20337) [![Star](https://img.shields.io/github/stars/wzzheng/OccSora.svg?style=social&label=Star)](https://github.com/wzzheng/OccSora) <!-- 05-24 -->
- [**在蒙特卡洛树搜索引导下利用大语言模型生成代码世界模型**（Generating Code World Models with Large Language Models Guided by Monte Carlo Tree Search） ![Paper][venue-neurips]](https://arxiv.org/abs/2405.15383) [![Star](https://img.shields.io/github/stars/nicoladainese96/code-world-models.svg?style=social&label=Star)](https://github.com/nicoladainese96/code-world-models) <!-- 05-24 -->

**2023**

- [**OccWorld：学习面向自动驾驶的 3D 占用世界模型**（OccWorld: Learning a 3D Occupancy World Model for Autonomous Driving） ![Paper][venue-eccv]](https://arxiv.org/abs/2311.16038) [![Star](https://img.shields.io/github/stars/wzzheng/OccWorld.svg?style=social&label=Star)](https://github.com/wzzheng/OccWorld) <!-- 11-23 -->
- [**GenSim：通过大语言模型生成机器人仿真任务**（GenSim: Generating Robotic Simulation Tasks via Large Language Models） ![Paper][venue-iclr]](https://arxiv.org/abs/2310.01361) [![Star](https://img.shields.io/github/stars/liruiw/GenSim.svg?style=social&label=Star)](https://github.com/liruiw/GenSim) <!-- 10-23 -->

<a name="sec-8-6-3"></a>

#### 8.6.3. 心智世界建模

**2026**

- [**心智世界建模**（Mental World Modeling） ![Paper][venue-arxiv]](https://arxiv.org/abs/2607.27201) [![Star](https://img.shields.io/github/stars/mental-world/Mentis.svg?style=social&label=Star)](https://github.com/mental-world/Mentis) <!-- 07-26 -->

**2024**

- [**MMToM-QA：多模态心智理论问答**（MMToM-QA: Multimodal Theory of Mind Question Answering） ![Paper][venue-acl]](https://arxiv.org/abs/2401.08743) [![Star](https://img.shields.io/github/stars/chuanyangjin/MMToM-QA.svg?style=social&label=Star)](https://github.com/chuanyangjin/MMToM-QA) <!-- 01-24 -->

**2023**

- [**用语言模型理解语言模型中的社会推理**（Understanding Social Reasoning in Language Models with Language Models） ![Paper][venue-neurips]](https://arxiv.org/abs/2306.15448) <!-- 06-23 -->

**2020 年以前**

- [**重新审视通过问答对心智理论的评估**（Revisiting the Evaluation of Theory of Mind through Question Answering） ![Paper][venue-emnlp]](https://doi.org/10.18653/v1/D19-1598) <!-- 19 -->
- [**能动性的信念-愿望-意图模型**（The Belief-Desire-Intention Model of Agency） ![Paper][venue-aamas]](https://doi.org/10.1007/3-540-49057-4_1) <!-- 98 -->
- [**心智理论发展与社会理解**（Theory of mind development and social understanding） ![Paper][venue-cognition-%26-emotion]](https://doi.org/10.1080/02699939508409006) <!-- 95 -->
- [**心智模型：人机交互研究的概念**（Mental Models: Concepts for Human-Computer Interaction Research） ![Paper][venue-int-j-man-mach-stud]](https://doi.org/10.1006/imms.1993.1028) <!-- 93 -->
- [**在理论家的实验室中：作为心智建模的思想实验**（In the Theoretician's Laboratory: Thought Experimenting as Mental Modeling） ![Paper][venue-paper]](https://doi.org/10.1086/psaprocbienmeetp.1992.2.192843) <!-- 93 -->

<a name="sec-8-7"></a>

### 8.7. 程序化与符号空间生成

<p align="center">
  <img src="assets/figures/fig-8-25.jpg" width="82%" alt="图 8.25 — 程序化空间生成的三类范式都会生成由确定性渲染器 R 执行的程序 ρ：（P1）基于规则与文法的过程式生成，（P2）符号图形程序与领域特定语言，以及（P3）由大语言模型（LLM）规划器根据自然语言合成程序。">
</p>
<p align="center"><sub><b>图 8.25.</b> 程序化空间生成的三类范式都会生成由确定性渲染器 <i>R</i> 执行的程序 ρ：（P1）基于规则与文法的过程式生成，（P2）符号图形程序与领域特定语言，以及（P3）由大语言模型（LLM）规划器根据自然语言合成程序。</sub></p>

**2025**

- [**从程序到位姿：通过学习到的程序库生成因子化真实世界场景**（From Programs to Poses: Factored Real-World Scene Generation via Learned Program Libraries） ![Paper][venue-neurips]](https://arxiv.org/abs/2510.10292) <!-- 10-25 -->
- [**DesignCoder：基于大语言模型的层级感知与自纠正 UI 代码生成**（DesignCoder: Hierarchy-aware and self-correcting UI code generation with large language models） ![Paper][venue-inf-softw-technol]](https://arxiv.org/abs/2506.13663) <!-- 06-25 -->
- [**用神经符号概念构建智能体**（Building Intelligent Agents with Neuro-Symbolic Concepts） ![Paper][venue-arxiv]](https://arxiv.org/abs/2505.06191) <!-- 05-25 -->

**2024**

- [**场景语言：用程序、词语和嵌入表示场景**（The Scene Language: Representing Scenes with Programs, Words, and Embeddings） ![Paper][venue-cvpr]](https://arxiv.org/abs/2410.16770) <!-- 10-24 -->
- [**学习为几何艺术作品合成图形程序**（Learning to Synthesize Graphics Programs for Geometric Artworks） ![Paper][venue-icpr]](https://arxiv.org/abs/2410.15768) <!-- 10-24 -->

**2023**

- [**Holodeck：语言引导的 3D 具身智能环境生成**（Holodeck: Language Guided Generation of 3D Embodied AI Environments） ![Paper][venue-cvpr]](https://arxiv.org/abs/2312.09067) [![Star](https://img.shields.io/github/stars/allenai/Holodeck.svg?style=social&label=Star)](https://github.com/allenai/Holodeck) <!-- 12-23 -->
- [**基于可微符号表达式的高效符号策略学习**（Efficient Symbolic Policy Learning with Differentiable Symbolic Expression） ![Paper][venue-neurips]](https://arxiv.org/abs/2311.02104) [![Star](https://img.shields.io/github/stars/jmguo96/ESPL.svg?style=social&label=Star)](https://github.com/jmguo96/ESPL) <!-- 11-23 -->

**2020**

- [**ShapeAssembly：学习生成用于 3D 形状结构合成的程序**（ShapeAssembly: learning to generate programs for 3D shape structure synthesis） ![Paper][venue-tog]](https://arxiv.org/abs/2009.08026) [![Star](https://img.shields.io/github/stars/rkjones4/ShapeAssembly.svg?style=social&label=Star)](https://github.com/rkjones4/ShapeAssembly) <!-- 09-20 -->

---

<a name="sec-P4"></a>

# 🤖 第四部分 · 应用

<p align="center">
  <img src="assets/part4.jpg" width="90%" alt="在机器人学、扩展现实、地理空间系统、生物医学与辅助技术中的应用。">
</p>
<p align="center"><sub><b>图 IV.</b> 在机器人学、扩展现实、地理空间系统、生物医学与辅助技术中的应用。</sub></p>

<a name="sec-9"></a>

## 9. 面向具身系统的空间智能

[阅读第 9 章](https://spatial-agi.github.io/read/chapter-9/) · [本章参考文献](bib/chapters/09.zh-CN.md) · [本章英文清单](README.md#sec-9)

<a name="sec-9-1"></a>

### 9.1. 机器人操作

<p align="center">
  <img src="assets/figures/fig-9-1.jpg" width="60%" alt="图 9.1 — 以将马克杯放入打开的抽屉为例，说明机器人操作中的空间智能：四种互补的空间能力将多模态输入与六自由度（6-DoF）动作联系起来，执行动作后得到的新观测结果用于重新规划。">
</p>
<p align="center"><sub><b>图 9.1.</b> 以将马克杯放入打开的抽屉为例，说明机器人操作中的空间智能：四种互补的空间能力将多模态输入与六自由度（6-DoF）动作联系起来，执行动作后得到的新观测结果用于重新规划。</sub></p>

**2026**

- [**RynnWorld-Latent：以通用潜在动作为条件的跨具身世界模型**（RynnWorld-Latent: A Cross-Embodiment World Model Conditioned on Universal Latent Actions） ![Paper][venue-arxiv]](https://arxiv.org/abs/2610.36791) [![Star](https://img.shields.io/github/stars/alibaba-damo-academy/RynnWorld-Latent.svg?style=social&label=Star)](https://github.com/alibaba-damo-academy/RynnWorld-Latent) <!-- 10-26 -->
- [**RynnVLA-Latent：利用与三维空间对齐的潜在动作扩展机器人操作基础模型的规模**（RynnVLA-Latent: Scaling Robotic Manipulation Foundation Models with 3D-Grounded Latent Actions） ![Paper][venue-arxiv]](https://arxiv.org/abs/2610.34356) [![Star](https://img.shields.io/github/stars/alibaba-damo-academy/RynnVLA-Latent.svg?style=social&label=Star)](https://github.com/alibaba-damo-academy/RynnVLA-Latent) <!-- 10-26 -->
- [**RynnWorld-4D：面向机器人操作的 4D 具身世界模型**（RynnWorld-4D: 4D Embodied World Models for Robotic Manipulation） ![Paper][venue-arxiv]](https://arxiv.org/abs/2607.06559) [![Star](https://img.shields.io/github/stars/alibaba-damo-academy/RynnWorld-4D.svg?style=social&label=Star)](https://github.com/alibaba-damo-academy/RynnWorld-4D) <!-- 07-26 -->
- [**RynnWorld-Teleop：面向数字遥操作的动作条件世界模型**（RynnWorld-Teleop: An Action-Conditioned World Model for Digital Teleoperation） ![Paper][venue-arxiv]](https://arxiv.org/abs/2607.06558) [![Star](https://img.shields.io/github/stars/alibaba-damo-academy/RynnWorld-Teleop.svg?style=social&label=Star)](https://github.com/alibaba-damo-academy/RynnWorld-Teleop) <!-- 07-26 -->
- [**MolmoAct2：面向真实世界部署的动作推理模型**（MolmoAct2: Action Reasoning Models for Real-world Deployment） ![Paper][venue-arxiv]](https://arxiv.org/abs/2605.02881) [![Star](https://img.shields.io/github/stars/allenai/molmoact2.svg?style=social&label=Star)](https://github.com/allenai/molmoact2) <!-- 05-26 -->

**2025**

- [**面向快速序贯操作的可微粒子优化**（Differentiable Particle Optimization for Fast Sequential Manipulation） ![Paper][venue-icra]](https://arxiv.org/abs/2510.07674) <!-- 10-25 -->
- [**利用高斯溅射为真实环境中的零样本机器人操作学习生成高保真仿真数据**（High-Fidelity Simulated Data Generation for Real-World Zero-Shot Robotic Manipulation Learning With Gaussian Splatting） ![Paper][venue-ra--l]](https://arxiv.org/abs/2510.10637) <!-- 10-25 -->
- [**利用 VLM 推理约束任务与运动规划**（Using VLM Reasoning to Constrain Task and Motion Planning） ![Paper][venue-arxiv]](https://arxiv.org/abs/2510.25548) <!-- 10-25 -->
- [**面向约束规划，结合基于模型和无模型方法的扩散技术**（Joint Model-based Model-free Diffusion for Planning with Constraints） ![Paper][venue-corl]](https://arxiv.org/abs/2509.08775) <!-- 09-25 -->
- [**MolmoAct：能够在空间中推理的动作推理模型**（MolmoAct: Action Reasoning Models that can Reason in Space） ![Paper][venue-icra]](https://arxiv.org/abs/2508.07917) [![Star](https://img.shields.io/github/stars/allenai/molmoact.svg?style=social&label=Star)](https://github.com/allenai/molmoact) <!-- 08-25 -->
- [**OG-VLA：面向具备 3D 感知能力的视觉-语言-动作模型的正投影图像生成**（OG-VLA: Orthographic Image Generation for 3D-Aware Vision-Language Action Model） ![Paper][venue-arxiv]](https://arxiv.org/abs/2506.01196) <!-- 06-25 -->
- [**GraspMolmo：通过大规模合成数据生成实现可泛化的任务导向抓取**（GraspMolmo: Generalizable Task-Oriented Grasping via Large-Scale Synthetic Data Generation） ![Paper][venue-arxiv]](https://arxiv.org/abs/2505.13441) [![Star](https://img.shields.io/github/stars/abhaybd/GraspMolmo.svg?style=social&label=Star)](https://github.com/abhaybd/GraspMolmo) <!-- 05-25 -->
- [**AnyPlace：面向机器人操作学习可泛化的物体放置方法**（AnyPlace: Learning Generalized Object Placement for Robot Manipulation） ![Paper][venue-corl]](https://arxiv.org/abs/2502.04531) <!-- 02-25 -->
- [**Point Policy：用关键点统一机器人操作的观测与动作**（Point Policy: Unifying Observations and Actions with Key Points for Robot Manipulation） ![Paper][venue-arxiv]](https://arxiv.org/abs/2502.20391) [![Star](https://img.shields.io/github/stars/siddhanthaldar/Point-Policy.svg?style=social&label=Star)](https://github.com/siddhanthaldar/Point-Policy) <!-- 02-25 -->
- [**SpatialVLA：为视觉-语言-动作模型探索空间表征**（SpatialVLA: Exploring Spatial Representations for Visual-Language-Action Model） ![Paper][venue-arxiv]](https://arxiv.org/abs/2501.15830) [![Star](https://img.shields.io/github/stars/SpatialVLA/SpatialVLA.svg?style=social&label=Star)](https://github.com/SpatialVLA/SpatialVLA) <!-- 01-25 -->

**2024**

- [**Track2Act：通过预测互联网视频中的点轨迹实现可泛化的机器人操作**（Track2Act: Predicting Point Tracks from Internet Videos Enables Generalizable Robot Manipulation） ![Paper][venue-eccv]](https://doi.org/10.1007/978-3-031-73116-7_18) <!-- 24 -->
- [**AffordDP：具有可迁移可供性的可泛化扩散策略**（AffordDP: Generalizable Diffusion Policy with Transferable Affordance） ![Paper][venue-cvpr]](https://arxiv.org/abs/2412.03142) <!-- 12-24 -->
- [**P3-PO：用于机器人策略视觉空间泛化的规范性点先验**（P3-PO: Prescriptive Point Priors for Visuo-Spatial Generalization of Robot Policies） ![Paper][venue-icra]](https://arxiv.org/abs/2412.06784) <!-- 12-24 -->
- [**RoboTwin：基于生成式数字孪生的双臂机器人基准（早期版本）**（RoboTwin: Dual-Arm Robot Benchmark with Generative Digital Twins (Early Version)） ![Paper][venue-eccvw]](https://arxiv.org/abs/2409.02920) [![Star](https://img.shields.io/github/stars/RoboTwin-Platform/RoboTwin.svg?style=social&label=Star)](https://github.com/RoboTwin-Platform/RoboTwin/tree/early_version) <!-- 09-24 -->
- [**OpenVLA：开源视觉-语言-动作模型**（OpenVLA: An Open-Source Vision-Language-Action Model） ![Paper][venue-corl]](https://arxiv.org/abs/2406.09246) [![Star](https://img.shields.io/github/stars/openvla/openvla.svg?style=social&label=Star)](https://github.com/openvla/openvla) <!-- 06-24 -->
- [**Octo：开源通用机器人策略**（Octo: An Open-Source Generalist Robot Policy） ![Paper][venue-rss]](https://arxiv.org/abs/2405.12213) [![Star](https://img.shields.io/github/stars/octo-models/octo.svg?style=social&label=Star)](https://github.com/octo-models/octo) <!-- 05-24 -->
- [**Robo-ABC：面向机器人操作，通过语义对应实现可供性的跨类别泛化**（Robo-ABC: Affordance Generalization Beyond Categories via Semantic Correspondence for Robot Manipulation） ![Paper][venue-eccv]](https://arxiv.org/abs/2401.07487) <!-- 01-24 -->

**2023**

- [**M2T2：面向以物体为中心的拾取与放置的多任务掩码 Transformer**（M2T2: Multi-Task Masked Transformer for Object-centric Pick and Place） ![Paper][venue-corl]](https://arxiv.org/abs/2311.00926) <!-- 11-23 -->

**2021**

- [**ManiSkill：带大规模演示的可泛化操作技能基准**（ManiSkill: Generalizable Manipulation Skill Benchmark with Large-Scale Demonstrations） ![Paper][venue-neurips]](https://datasets-benchmarks-proceedings.neurips.cc/paper/2021/hash/eda80a3d5b344bc40f3bc04f65b7a357-Abstract-round2.html) [![Star](https://img.shields.io/github/stars/haosulab/ManiSkill-Learn.svg?style=social&label=Star)](https://github.com/haosulab/ManiSkill-Learn) <!-- 21 -->
- [**Isaac Gym：面向机器人学习的高性能 GPU 物理仿真**（Isaac Gym: High Performance GPU Based Physics Simulation For Robot Learning） ![Paper][venue-neurips]](https://arxiv.org/abs/2108.10470) [![Star](https://img.shields.io/github/stars/Denys88/rl_games.svg?style=social&label=Star)](https://github.com/Denys88/rl_games) <!-- 08-21 -->
- [**Where2Act：铰接式 3D 物体操作中从像素到动作的映射**（Where2Act: From Pixels to Actions for Articulated 3D Objects） ![Paper][venue-iccv]](https://arxiv.org/abs/2101.02692) [![Star](https://img.shields.io/github/stars/daerduoCarey/where2act.svg?style=social&label=Star)](https://github.com/daerduoCarey/where2act) <!-- 01-21 -->

**2020**

- [**SAPIEN：基于部件的仿真交互环境**（SAPIEN: A SimulAted Part-Based Interactive ENvironment） ![Paper][venue-cvpr]](https://arxiv.org/abs/2003.08515) [![Star](https://img.shields.io/github/stars/haosulab/SAPIEN.svg?style=social&label=Star)](https://github.com/haosulab/SAPIEN) <!-- 03-20 -->

**2020 年以前**

- [**kPAM：面向类别级机器人操作的关键点可供性**（kPAM: KeyPoint Affordances for Category-Level Robotic Manipulation） ![Paper][venue-paper]](https://arxiv.org/abs/1903.06684) [![Star](https://img.shields.io/github/stars/manuelli/kpam.svg?style=social&label=Star)](https://github.com/manuelli/kpam) <!-- 03-19 -->

<a name="sec-9-2"></a>

### 9.2. 自动驾驶

<p align="center">
  <img src="assets/figures/fig-9-7.jpg" width="60%" alt="图 9.7 — 自动驾驶中的闭环空间智能：互补的传感器数据流输入感知模块和定位与建图模块，得到的场景状态、自车状态与地图状态驱动决策、规划和轨迹跟踪，车辆与环境的交互又带来新的观测结果。">
</p>
<p align="center"><sub><b>图 9.7.</b> 自动驾驶中的闭环空间智能：互补的传感器数据流输入感知模块和定位与建图模块，得到的场景状态、自车状态与地图状态驱动决策、规划和轨迹跟踪，车辆与环境的交互又带来新的观测结果。</sub></p>

**2023**

- [**面向规划的自动驾驶**（Planning-oriented Autonomous Driving） ![Paper][venue-cvpr]](https://doi.org/10.1109/CVPR52729.2023.01712) [![Star](https://img.shields.io/github/stars/OpenDriveLab/UniAD.svg?style=social&label=Star)](https://github.com/OpenDriveLab/UniAD) <!-- 23 -->
- [**SparseBEV：基于多相机视频的高性能稀疏 3D 目标检测**（SparseBEV: High-Performance Sparse 3D Object Detection from Multi-Camera Videos） ![Paper][venue-iccv]](https://arxiv.org/abs/2308.09244) [![Star](https://img.shields.io/github/stars/MCG-NJU/SparseBEV.svg?style=social&label=Star)](https://github.com/MCG-NJU/SparseBEV) <!-- 08-23 -->
- [**SurroundOcc：面向自动驾驶的多相机 3D 占用预测**（SurroundOcc: Multi-Camera 3D Occupancy Prediction for Autonomous Driving） ![Paper][venue-iccv]](https://arxiv.org/abs/2303.09551) [![Star](https://img.shields.io/github/stars/weiyithu/SurroundOcc.svg?style=social&label=Star)](https://github.com/weiyithu/SurroundOcc) <!-- 03-23 -->
- [**面向视觉 3D 语义占用预测的三视角表示**（Tri-Perspective View for Vision-Based 3D Semantic Occupancy Prediction） ![Paper][venue-cvpr]](https://arxiv.org/abs/2302.07817) [![Star](https://img.shields.io/github/stars/wzzheng/TPVFormer.svg?style=social&label=Star)](https://github.com/wzzheng/TPVFormer) <!-- 02-23 -->
- [**Fast-BEV：快速且强大的鸟瞰图感知基线**（Fast-BEV: A Fast and Strong Bird's-Eye View Perception Baseline） ![Paper][venue-tpami]](https://arxiv.org/abs/2301.12511) [![Star](https://img.shields.io/github/stars/Sense-GVT/Fast-BEV.svg?style=social&label=Star)](https://github.com/Sense-GVT/Fast-BEV) <!-- 01-23 -->

**2022**

- [**具有全局意图定位与局部运动细化的运动 Transformer**（Motion Transformer with Global Intention Localization and Local Movement Refinement） ![Paper][venue-neurips]](https://arxiv.org/abs/2209.13508) [![Star](https://img.shields.io/github/stars/sshaoshuai/MTR.svg?style=social&label=Star)](https://github.com/sshaoshuai/MTR) <!-- 09-22 -->
- [**TransFuser：基于 Transformer 传感器融合的自动驾驶模仿学习**（TransFuser: Imitation With Transformer-Based Sensor Fusion for Autonomous Driving） ![Paper][venue-tpami]](https://arxiv.org/abs/2205.15997) [![Star](https://img.shields.io/github/stars/autonomousvision/transfuser.svg?style=social&label=Star)](https://github.com/autonomousvision/transfuser) <!-- 05-22 -->
- [**SePiCo：面向域自适应语义分割的语义引导像素对比**（SePiCo: Semantic-Guided Pixel Contrast for Domain Adaptive Semantic Segmentation） ![Paper][venue-tpami]](https://arxiv.org/abs/2204.08808) [![Star](https://img.shields.io/github/stars/BIT-DA/SePiCo.svg?style=social&label=Star)](https://github.com/BIT-DA/SePiCo) <!-- 04-22 -->

**2020**

- [**ApolloScape 自动驾驶开放数据集及其应用**（The ApolloScape Open Dataset for Autonomous Driving and Its Application） ![Paper][venue-tpami]](https://doi.org/10.1109/TPAMI.2019.2926463) [![Star](https://img.shields.io/github/stars/pengwangucla/DeLS-3D.svg?style=social&label=Star)](https://github.com/pengwangucla/DeLS-3D) <!-- 20 -->

**2020 年以前**

- [**我们为自动驾驶做好准备了吗？KITTI 视觉基准套件**（Are we ready for autonomous driving? The KITTI vision benchmark suite） ![Paper][venue-cvpr]](https://doi.org/10.1109/CVPR.2012.6248074) <!-- 12 -->

<a name="sec-9-3"></a>

### 9.3. 可穿戴 AI 系统

<p align="center">
  <img src="assets/figures/fig-9-11.jpg" width="60%" alt="图 9.11 — 可穿戴 AI 系统形成以身体为中心的闭环：根据佩戴在身上的设备所采集的信号对运动学和生物力学状态进行建模（T1），从中解读活动和意图（T2），并通过触觉、外骨骼和安全通道（T3）采取行动，这些通道可单独或组合使用。">
</p>
<p align="center"><sub><b>图 9.11.</b> 可穿戴 AI 系统形成以身体为中心的闭环：根据佩戴在身上的设备所采集的信号对运动学和生物力学状态进行建模（T1），从中解读活动和意图（T2），并通过触觉、外骨骼和安全通道（T3）采取行动，这些通道可单独或组合使用。</sub></p>

**2025**

- [**一种用于人机交互的通用非侵入式神经运动接口**（A generic non-invasive neuromotor interface for human-computer interaction） ![Paper][venue-nature]](https://doi.org/10.1038/s41586-025-09255-w) <!-- 25 -->

**2024**

- [**Ultra Inertial Poser：基于稀疏惯性传感器与超宽带测距的可扩展动作捕捉与跟踪**（Ultra Inertial Poser: Scalable Motion Capture and Tracking from Sparse Inertial Sensors and Ultra-Wideband Ranging） ![Paper][venue-siggraph]](https://arxiv.org/abs/2404.19541) [![Star](https://img.shields.io/github/stars/eth-siplab/UltraInertialPoser.svg?style=social&label=Star)](https://github.com/eth-siplab/UltraInertialPoser) <!-- 04-24 -->

**2023**

- [**Aria Digital Twin：面向第一视角 3D 机器感知的新基准数据集**（Aria Digital Twin: A New Benchmark Dataset for Egocentric 3D Machine Perception） ![Paper][venue-iccv]](https://arxiv.org/abs/2306.06362) <!-- 06-23 -->
- [**EgoLocate：利用稀疏布置的身体佩戴式传感器实时捕捉动作、定位与建图**（EgoLocate: Real-time Motion Capture, Localization, and Mapping with Sparse Body-mounted Sensors） ![Paper][venue-tog]](https://arxiv.org/abs/2305.01599) <!-- 05-23 -->

**2022**

- [**HOI4D：面向类别级人-物交互的 4D 第一视角数据集**（HOI4D: A 4D Egocentric Dataset for Category-Level Human-Object Interaction） ![Paper][venue-cvpr]](https://arxiv.org/abs/2203.01577) [![Star](https://img.shields.io/github/stars/leolyliu/HOI4D-Instructions.svg?style=social&label=Star)](https://github.com/leolyliu/HOI4D-Instructions) <!-- 03-22 -->
- [**Physical Inertial Poser（PIP）：基于稀疏惯性传感器的物理感知实时人体运动跟踪**（Physical Inertial Poser (PIP): Physics-aware Real-time Human Motion Tracking from Sparse Inertial Sensors） ![Paper][venue-cvpr]](https://arxiv.org/abs/2203.08528) <!-- 03-22 -->

**2021**

- [**利用共形触觉织物学习人与环境交互**（Learning human–environment interactions using conformal tactile textiles） ![Paper][venue-nature-electronics]](https://doi.org/10.1038/s41928-021-00558-0) <!-- 21 -->
- [**Ego4D：通过 3,000 小时的第一人称视频环游世界**（Ego4D: Around the World in 3, 000 Hours of Egocentric Video） ![Paper][venue-cvpr]](https://arxiv.org/abs/2110.07058) [![Star](https://img.shields.io/github/stars/facebookresearch/Ego4d.svg?style=social&label=Star)](https://github.com/facebookresearch/Ego4d) <!-- 10-21 -->
- [**TransPose：利用六个惯性传感器实时进行 3D 人体平移与姿态估计**（TransPose: real-time 3D human translation and pose estimation with six inertial sensors） ![Paper][venue-tog]](https://arxiv.org/abs/2105.04605) [![Star](https://img.shields.io/github/stars/Xinyu-Yi/TransPose.svg?style=social&label=Star)](https://github.com/Xinyu-Yi/TransPose) <!-- 05-21 -->

**2020 年以前**

- [**Deep inertial poser：学习从稀疏惯性测量中实时重建人体姿态**（Deep inertial poser: learning to reconstruct human pose from sparse inertial measurements in real time） ![Paper][venue-tog]](https://arxiv.org/abs/1810.04703) [![Star](https://img.shields.io/github/stars/eth-ait/dip18.svg?style=social&label=Star)](https://github.com/eth-ait/dip18) <!-- 10-18 -->
- [**用于评估视觉惯性里程计的 TUM VI 基准**（The TUM VI Benchmark for Evaluating Visual-Inertial Odometry） ![Paper][venue-iros]](https://arxiv.org/abs/1804.06120) <!-- 04-18 -->
- [**用于以非侵入方式自然控制机器人假手的肌电数据**（Electromyography data for non-invasive naturally-controlled robotic hand prostheses） ![Paper][venue-scientific-data]](https://doi.org/10.1038/sdata.2014.53) <!-- 14 -->

<a name="sec-9-4"></a>

### 9.4. 空中智能体

<p align="center">
  <img src="assets/figures/fig-9-15.jpg" width="72%" alt="图 9.15 — 空中智能体的空间智能构成一个闭环，从多层级空中感知（卫星、HAPS、UAV、GNSS、机载传感器）出发，经由三项互补的核心能力，生成包含六自由度（6-DoF）位姿目标的飞行计划并开展后续飞行控制。">
</p>
<p align="center"><sub><b>图 9.15.</b> 空中智能体的空间智能构成一个闭环，从多层级空中感知（卫星、HAPS、UAV、GNSS、机载传感器）出发，经由三项互补的核心能力，生成包含六自由度（6-DoF）位姿目标的飞行计划并开展后续飞行控制。</sub></p>

**2025**

- [**面向 UAV 的下一代 LLM：从自然语言到自主飞行**（Next-Generation LLM for UAV: From Natural Language to Autonomous Flight） ![Paper][venue-arxiv]](https://arxiv.org/abs/2510.21739) <!-- 10-25 -->
- [**AeroDuo：面向无人机视觉与语言导航的空中双机系统**（AeroDuo: Aerial Duo for UAV-based Vision and Language Navigation） ![Paper][venue-acmmm]](https://arxiv.org/abs/2508.15232) <!-- 08-25 -->
- [**AirV2X：统一的空地车联网（V2X）协作**（AirV2X: Unified Air-Ground Vehicle-to-Everything Collaboration） ![Paper][venue-arxiv]](https://arxiv.org/abs/2506.19283) [![Star](https://img.shields.io/github/stars/taco-group/AirV2X-Perception.svg?style=social&label=Star)](https://github.com/taco-group/AirV2X-Perception) <!-- 06-25 -->
- [**迈向城市空间中的自主 UAV 视觉目标搜索：基准与智能体方法**（Towards Autonomous UAV Visual Object Search in City Space: Benchmark and Agentic Methodology） ![Paper][venue-aaai]](https://arxiv.org/abs/2505.08765) <!-- 05-25 -->
- [**AirVista-II：面向动态场景语义理解的具身 UAV 智能体系统**（AirVista-II: An Agentic System for Embodied UAVs Toward Dynamic Scene Semantic Understanding） ![Paper][venue-smc]](https://arxiv.org/abs/2504.09583) <!-- 04-25 -->
- [**Openfly：空中视觉-语言导航的综合平台**（Openfly: A comprehensive platform for aerial vision-language navigation） ![Paper][venue-iclr]](https://arxiv.org/abs/2502.18041) <!-- 02-25 -->

**2024**

- [**迈向贴近现实的无人机视觉-语言导航：平台、基准与方法论**（Towards Realistic UAV Vision-Language Navigation: Platform, Benchmark, and Methodology） ![Paper][venue-iclr]](https://arxiv.org/abs/2410.07087) <!-- 10-24 -->
- [**NavRL：在动态环境中学习安全飞行**（NavRL: Learning Safe Flight in Dynamic Environments） ![Paper][venue-ra--l]](https://arxiv.org/abs/2409.15634) [![Star](https://img.shields.io/github/stars/Zhefan-Xu/NavRL.svg?style=social&label=Star)](https://github.com/Zhefan-Xu/NavRL) <!-- 09-24 -->
- [**CityNav：面向真实世界空中导航的大规模数据集**（CityNav: A Large-Scale Dataset for Real-World Aerial Navigation） ![Paper][venue-arxiv]](https://arxiv.org/abs/2406.14240) <!-- 06-24 -->
- [**YOLOv9：利用可编程梯度信息学习你想学的内容**（YOLOv9: Learning What You Want to Learn Using Programmable Gradient Information） ![Paper][venue-eccv]](https://arxiv.org/abs/2402.13616) [![Star](https://img.shields.io/github/stars/WongKinYiu/yolov9.svg?style=social&label=Star)](https://github.com/WongKinYiu/yolov9) <!-- 02-24 -->

**2023**

- [**面向高效盲图像分解的上下文感知预训练**（Context-Aware Pretraining for Efficient Blind Image Decomposition） ![Paper][venue-cvpr]](https://doi.org/10.1109/CVPR52729.2023.01744) <!-- 23 -->
- [**迈向自然语言引导的无人机：带空间关系匹配的 GeoText-1652 基准**（Towards Natural Language-Guided Drones: GeoText-1652 Benchmark with Spatial Relation Matching） ![Paper][venue-eccv]](https://arxiv.org/abs/2311.12751) [![Star](https://img.shields.io/github/stars/MultimodalGeo/GeoText-1652.svg?style=social&label=Star)](https://github.com/MultimodalGeo/GeoText-1652) <!-- 11-23 -->
- [**AerialVLN：面向 UAV 的视觉与语言导航**（AerialVLN: Vision-and-Language Navigation for UAVs） ![Paper][venue-iccv]](https://arxiv.org/abs/2308.06735) [![Star](https://img.shields.io/github/stars/AirVLN/AirVLN.svg?style=social&label=Star)](https://github.com/AirVLN/AirVLN) <!-- 08-23 -->
- [**利用几何引导的跨视角 Transformer 提高基于地面与卫星影像匹配的三自由度相机定位精度**（Boosting 3-DoF Ground-to-Satellite Camera Localization Accuracy via Geometry-Guided Cross-View Transformer） ![Paper][venue-iccv]](https://arxiv.org/abs/2307.08015) [![Star](https://img.shields.io/github/stars/YujiaoShi/Boosting3DoFAccuracy.svg?style=social&label=Star)](https://github.com/YujiaoShi/Boosting3DoFAccuracy) <!-- 07-23 -->
- [**面向旋转目标检测的自适应旋转卷积**（Adaptive Rotated Convolution for Rotated Object Detection） ![Paper][venue-iccv]](https://arxiv.org/abs/2303.07820) [![Star](https://img.shields.io/github/stars/LeapLabTHU/ARC.svg?style=social&label=Star)](https://github.com/LeapLabTHU/ARC) <!-- 03-23 -->
- [**面向遥感目标检测的大型选择性卷积核网络**（Large Selective Kernel Network for Remote Sensing Object Detection） ![Paper][venue-iccv]](https://arxiv.org/abs/2303.09030) [![Star](https://img.shields.io/github/stars/zcablii/LSKNet.svg?style=social&label=Star)](https://github.com/zcablii/LSKNet) <!-- 03-23 -->
- [**Sample4Geo：面向跨视角地理定位的难负样本采样**（Sample4Geo: Hard Negative Sampling For Cross-View Geo-Localisation） ![Paper][venue-iccv]](https://arxiv.org/abs/2303.11851) [![Star](https://img.shields.io/github/stars/Skyy93/Sample4Geo.svg?style=social&label=Star)](https://github.com/Skyy93/Sample4Geo) <!-- 03-23 -->

**2022**

- [**面向跨视角地理定位的表征学习与关键点检测联合方法**（Joint Representation Learning and Keypoint Detection for Cross-View Geo-Localization） ![Paper][venue-tip]](https://doi.org/10.1109/TIP.2022.3175601) <!-- 22 -->
- [**检测与跟踪遇上无人机挑战赛**（Detection and Tracking Meet Drones Challenge） ![Paper][venue-tpami]](https://doi.org/10.1109/TPAMI.2021.3119563) <!-- 22 -->
- [**SegNeXt：重新思考语义分割的卷积注意力设计**（SegNeXt: Rethinking Convolutional Attention Design for Semantic Segmentation） ![Paper][venue-neurips]](https://arxiv.org/abs/2209.08575) <!-- 09-22 -->
- [**2020 年代的更多 ConvNets：利用稀疏性将卷积核扩展到 51x51 以上**（More ConvNets in the 2020s: Scaling up Kernels Beyond 51x51 using Sparsity） ![Paper][venue-iclr]](https://arxiv.org/abs/2207.03620) [![Star](https://img.shields.io/github/stars/VITA-Group/SLaK.svg?style=social&label=Star)](https://github.com/VITA-Group/SLaK) <!-- 07-22 -->
- [**面向航拍视角地理定位的多环境自适应网络**（Multiple-environment Self-adaptive Network for aerial-view geo-localization） ![Paper][venue-pattern-recognition]](https://arxiv.org/abs/2204.08381) [![Star](https://img.shields.io/github/stars/wtyhub/MuseNet.svg?style=social&label=Star)](https://github.com/wtyhub/MuseNet) <!-- 04-22 -->
- [**SUES-200：涵盖多种高度与场景的无人机和卫星跨视角图像基准**（SUES-200: A Multi-Height Multi-Scene Cross-View Image Benchmark Across Drone and Satellite） ![Paper][venue-tcsvt]](https://arxiv.org/abs/2204.10704) [![Star](https://img.shields.io/github/stars/Reza-Zhu/SUES-200-Benchmark.svg?style=social&label=Star)](https://github.com/Reza-Zhu/SUES-200-Benchmark) <!-- 04-22 -->
- [**超越跨视角图像检索：利用卫星图像的高精度车辆定位**（Beyond Cross-view Image Retrieval: Highly Accurate Vehicle Localization Using Satellite Image） ![Paper][venue-cvpr]](https://arxiv.org/abs/2204.04752) [![Star](https://img.shields.io/github/stars/YujiaoShi/HighlyAccurate.svg?style=social&label=Star)](https://github.com/YujiaoShi/HighlyAccurate) <!-- 04-22 -->
- [**将卷积核扩展到 31×31：重新审视 CNN 大核设计**（Scaling Up Your Kernels to 31×31: Revisiting Large Kernel Design in CNNs） ![Paper][venue-cvpr]](https://arxiv.org/abs/2203.06717) [![Star](https://img.shields.io/github/stars/MegEngine/RepLKNet.svg?style=social&label=Star)](https://github.com/MegEngine/RepLKNet) <!-- 03-22 -->
- [**TransGeo：跨视角图像地理定位只需 Transformer**（TransGeo: Transformer Is All You Need for Cross-view Image Geo-localization） ![Paper][venue-cvpr]](https://arxiv.org/abs/2204.00097) [![Star](https://img.shields.io/github/stars/Jeff-Zilence/TransGeo2022.svg?style=social&label=Star)](https://github.com/Jeff-Zilence/TransGeo2022) <!-- 03-22 -->

**2021**

- [**通过 Kullback-Leibler 散度学习用于旋转目标检测的高精度边界框**（Learning High-Precision Bounding Box for Rotated Object Detection via Kullback-Leibler Divergence） ![Paper][venue-neurips]](https://arxiv.org/abs/2106.01883) [![Star](https://img.shields.io/github/stars/yangxue0827/RotationDetection.svg?style=social&label=Star)](https://github.com/yangxue0827/RotationDetection) <!-- 06-21 -->
- [**UAV-Human：面向无人机人体行为理解的大型基准**（UAV-Human: A Large Benchmark for Human Behavior Understanding With Unmanned Aerial Vehicles） ![Paper][venue-cvpr]](https://arxiv.org/abs/2104.00946) [![Star](https://img.shields.io/github/stars/sutdcv/UAV-Human.svg?style=social&label=Star)](https://github.com/sutdcv/UAV-Human) <!-- 04-21 -->
- [**ReDet：面向航拍目标检测的旋转等变检测器**（ReDet: A Rotation-Equivariant Detector for Aerial Object Detection） ![Paper][venue-cvpr]](https://arxiv.org/abs/2103.07733) [![Star](https://img.shields.io/github/stars/csuhan/ReDet.svg?style=social&label=Star)](https://github.com/csuhan/ReDet) <!-- 03-21 -->
- [**航拍图像目标检测：大规模基准与挑战**（Object Detection in Aerial Images: A Large-Scale Benchmark and Challenges） ![Paper][venue-tpami]](https://arxiv.org/abs/2102.12219) [![Star](https://img.shields.io/github/stars/dingjiansw101/AerialDetection.svg?style=social&label=Star)](https://github.com/dingjiansw101/AerialDetection) <!-- 02-21 -->
- [**基于高斯 Wasserstein 距离损失重新思考旋转目标检测**（Rethinking Rotated Object Detection with Gaussian Wasserstein Distance Loss） ![Paper][venue-icml]](https://arxiv.org/abs/2101.11952) [![Star](https://img.shields.io/github/stars/yangxue0827/RotationDetection.svg?style=social&label=Star)](https://github.com/yangxue0827/RotationDetection) <!-- 01-21 -->

**2020**

- [**每个部分都重要：局部模式促进跨视角地理定位**（Each Part Matters: Local Patterns Facilitate Cross-View Geo-Localization） ![Paper][venue-tcsvt]](https://arxiv.org/abs/2008.11646) [![Star](https://img.shields.io/github/stars/wtyhub/LPN.svg?style=social&label=Star)](https://github.com/wtyhub/LPN) <!-- 08-20 -->
- [**University-1652：面向无人机地理定位的多视角多源基准**（University-1652: A Multi-view Multi-source Benchmark for Drone-based Geo-localization） ![Paper][venue-acmmm]](https://arxiv.org/abs/2002.12186) [![Star](https://img.shields.io/github/stars/layumi/University1652-Baseline.svg?style=social&label=Star)](https://github.com/layumi/University1652-Baseline) <!-- 02-20 -->

**2020 年以前**

- [**面向跨视角图像地理定位的最优特征传输**（Optimal Feature Transport for Cross-View Image Geo-Localization） ![Paper][venue-aaai]](https://arxiv.org/abs/1907.05021) [![Star](https://img.shields.io/github/stars/YujiaoShi/cross_view_localization_CVFT.svg?style=social&label=Star)](https://github.com/YujiaoShi/cross_view_localization_CVFT) <!-- 07-19 -->
- [**为跨视角地理定位的神经网络引入方向信息**（Lending Orientation to Neural Networks for Cross-View Geo-Localization） ![Paper][venue-cvpr]](https://arxiv.org/abs/1903.12351) [![Star](https://img.shields.io/github/stars/Liumouliu/OriCNN.svg?style=social&label=Star)](https://github.com/Liumouliu/OriCNN) <!-- 03-19 -->
- [**DOTA：面向航拍图像目标检测的大规模数据集**（DOTA: A Large-Scale Dataset for Object Detection in Aerial Images） ![Paper][venue-cvpr]](https://arxiv.org/abs/1711.10398) <!-- 11-17 -->
- [**面向城市环境地理定位的跨视角图像匹配**（Cross-View Image Matching for Geo-Localization in Urban Environments） ![Paper][venue-cvpr]](https://arxiv.org/abs/1703.07815) <!-- 03-17 -->
- [**从航拍影像预测地面场景布局**（Predicting Ground-Level Scene Layout from Aerial Imagery） ![Paper][venue-cvpr]](https://arxiv.org/abs/1612.02709) <!-- 12-16 -->
- [**利用俯视影像对街景进行定位与定向**（Localizing and Orienting Street Views Using Overhead Imagery） ![Paper][venue-eccv]](https://arxiv.org/abs/1608.00161) <!-- 07-16 -->
- [**学习用于地-空地理定位的深度表征**（Learning deep representations for ground-to-aerial geolocalization） ![Paper][venue-cvpr]](https://doi.org/10.1109/CVPR.2015.7299135) <!-- 15 -->

<a name="sec-9-5"></a>

### 9.5. 仓储与工业物流

<p align="center">
  <img src="assets/figures/fig-9-19.jpg" width="60%" alt="图 9.19 — 面向仓储与工业物流的空间智能：RGB-D、LiDAR 与 RFID 观测支持拣选与托盘运输的五项互补能力，执行结果会更新地图与规划。">
</p>
<p align="center"><sub><b>图 9.19.</b> 面向仓储与工业物流的空间智能：RGB-D、LiDAR 与 RFID 观测支持拣选与托盘运输的五项互补能力，执行结果会更新地图与规划。</sub></p>

**2020**

- [**ORB-SLAM3：面向视觉、视觉惯性与多地图 SLAM 的高精度开源库**（ORB-SLAM3: An Accurate Open-Source Library for Visual, Visual-Inertial, and Multimap SLAM） ![Paper][venue-t--ro]](https://arxiv.org/abs/2007.11898) [![Star](https://img.shields.io/github/stars/UZ-SLAMLab/ORB_SLAM3.svg?style=social&label=Star)](https://github.com/UZ-SLAMLab/ORB_SLAM3) <!-- 07-20 -->
- [**LIO-SAM：通过平滑与建图实现的紧耦合激光雷达惯性里程计**（LIO-SAM: Tightly-coupled Lidar Inertial Odometry via Smoothing and Mapping） ![Paper][venue-iros]](https://arxiv.org/abs/2007.00258) [![Star](https://img.shields.io/github/stars/TixiaoShan/LIO-SAM.svg?style=social&label=Star)](https://github.com/TixiaoShan/LIO-SAM) <!-- 07-20 -->

**2020 年以前**

- [**首届 Amazon Picking Challenge 的分析与观察**（Analysis and Observations From the First Amazon Picking Challenge） ![Paper][venue-t--ase]](https://doi.org/10.1109/TASE.2016.2600527) <!-- 18 -->
- [**Dex-Net 2.0：利用合成点云与解析抓取指标，通过深度学习规划鲁棒的抓取动作**（Dex-Net 2.0: Deep Learning to Plan Robust Grasps with Synthetic Point Clouds and Analytic Grasp Metrics） ![Paper][venue-rss]](https://arxiv.org/abs/1703.09312) <!-- 03-17 -->
- [**利用深度学习与大规模数据采集学习机器人抓取的手眼协调**（Learning hand-eye coordination for robotic grasping with deep learning and large-scale data collection） ![Paper][venue-ijrr]](https://arxiv.org/abs/1603.02199) <!-- 03-16 -->
- [**机器人操作研究中的基准测试：使用 Yale-CMU-Berkeley 物体与模型集**（Benchmarking in Manipulation Research: Using the Yale-CMU-Berkeley Object and Model Set） ![Paper][venue-paper]](https://doi.org/10.1109/MRA.2015.2448951) <!-- 15 -->
- [**只需看一次：统一的实时目标检测**（You Only Look Once: Unified, Real-Time Object Detection） ![Paper][venue-cvpr]](https://arxiv.org/abs/1506.02640) <!-- 06-15 -->
- [**机器人运动的可读性与可预测性**（Legibility and predictability of robot motion） ![Paper][venue-paper]](https://doi.org/10.1109/HRI.2013.6483603) <!-- 13 -->

<a name="sec-10"></a>

## 10. 面向虚拟现实的空间智能

[阅读第 10 章](https://spatial-agi.github.io/read/chapter-10/) · [本章参考文献](bib/chapters/10.zh-CN.md) · [本章英文清单](README.md#sec-10)

<a name="sec-10-1"></a>

### 10.1. AR/VR/XR

<p align="center">
  <img src="assets/figures/fig-10-1.jpg" width="60%" alt="图 10.1 — 面向 XR 的空间智能形成实时闭环，涵盖面向外部环境的感知、跟踪与建图以及配准（T1），面向用户的输入（T2），以及渲染与显示（T3）。">
</p>
<p align="center"><sub><b>图 10.1.</b> 面向 XR 的空间智能形成实时闭环，涵盖面向外部环境的感知、跟踪与建图以及配准（T1），面向用户的输入（T2），以及渲染与显示（T3）。</sub></p>

**2023**

- [**虚拟化身长出了双腿：利用扩散模型从稀疏跟踪输入生成平滑的人体运动**（Avatars Grow Legs: Generating Smooth Human Motion from Sparse Tracking Inputs with Diffusion Model） ![Paper][venue-cvpr]](https://arxiv.org/abs/2304.08577) [![Star](https://img.shields.io/github/stars/facebookresearch/AGRoL.svg?style=social&label=Star)](https://github.com/facebookresearch/AGRoL) <!-- 04-23 -->

**2022**

- [**AvatarPoser：利用稀疏运动感知跟踪全身各关节的姿态**（AvatarPoser: Articulated Full-Body Pose Tracking from Sparse Motion Sensing） ![Paper][venue-eccv]](https://arxiv.org/abs/2207.13784) [![Star](https://img.shields.io/github/stars/eth-siplab/AvatarPoser.svg?style=social&label=Star)](https://github.com/eth-siplab/AvatarPoser) <!-- 07-22 -->

**2020**

- [**DepthLab：面向移动增强现实的基于深度图的实时 3D 交互**（DepthLab: Real-time 3D Interaction with Depth Maps for Mobile Augmented Reality） ![Paper][venue-uist]](https://doi.org/10.1145/3379337.3415881) <!-- 20 -->
- [**InterHand2.6M：从单张 RGB 图像估计双手交互时 3D 姿态的数据集与基线**（InterHand2.6M: A Dataset and Baseline for 3D Interacting Hand Pose Estimation from a Single RGB Image） ![Paper][venue-eccv]](https://arxiv.org/abs/2008.09309) <!-- 08-20 -->

**2020 年以前**

- [**OpenEDS：开放眼部数据集**（OpenEDS: Open Eye Dataset） ![Paper][venue-arxiv]](https://arxiv.org/abs/1905.03702) <!-- 04-19 -->
- [**Embodied Hands：对手与身体进行联合建模与捕捉**（Embodied Hands: Modeling and Capturing Hands and Bodies Together） ![Paper][venue-tog]](https://doi.org/10.1145/3130800.3130883) <!-- 17 -->
- [**VINS-Mono：鲁棒且多功能的单目视觉惯性状态估计器**（VINS-Mono: A Robust and Versatile Monocular Visual-Inertial State Estimator） ![Paper][venue-t--ro]](https://arxiv.org/abs/1708.03852) [![Star](https://img.shields.io/github/stars/HKUST-Aerial-Robotics/VINS-Mono.svg?style=social&label=Star)](https://github.com/HKUST-Aerial-Robotics/VINS-Mono) <!-- 08-17 -->
- [**ScanNet：标注丰富的室内场景 3D 重建**（ScanNet: Richly-Annotated 3D Reconstructions of Indoor Scenes） ![Paper][venue-cvpr]](https://arxiv.org/abs/1702.04405) [![Star](https://img.shields.io/github/stars/ScanNet/ScanNet.svg?style=social&label=Star)](https://github.com/ScanNet/ScanNet) <!-- 02-17 -->
- [**EuRoC 微型飞行器数据集**（The EuRoC micro aerial vehicle datasets） ![Paper][venue-ijrr]](https://doi.org/10.1177/0278364915620033) <!-- 16 -->

<a name="sec-10-2"></a>

### 10.2. 娱乐

<p align="center">
  <img src="assets/figures/fig-10-5.jpg" width="60%" alt="图 10.5 — 面向娱乐的空间智能形成实时闭环：传感器输入用于世界重建、表演捕捉和内容创作，合成后的渲染结果再呈现给用户。">
</p>
<p align="center"><sub><b>图 10.5.</b> 面向娱乐的空间智能形成实时闭环：传感器输入用于世界重建、表演捕捉和内容创作，合成后的渲染结果再呈现给用户。</sub></p>

**2024**

- [**Animatable Gaussians：学习姿态依赖的高斯图以实现高保真人体化身建模**（Animatable Gaussians: Learning Pose-dependent Gaussian Maps for High-fidelity Human Avatar Modeling） ![Paper][venue-cvpr]](https://openaccess.thecvf.com/content/CVPR2024/html/Li_Animatable_Gaussians_Learning_Pose-dependent_Gaussian_Maps_for_High-fidelity_Human_Avatar_CVPR_2024_paper.html) [![Star](https://img.shields.io/github/stars/lizhe00/AnimatableGaussians.svg?style=social&label=Star)](https://github.com/lizhe00/AnimatableGaussians) <!-- 24 -->

**2023**

- [**如何在 VR 节奏游戏设计中利用临场感**（Designing to Leverage Presence in VR Rhythm Games） ![Paper][venue-multimodal-technol-interact]](https://doi.org/10.3390/mti7020018) <!-- 23 -->
- [**GaussianAvatars：利用绑定了骨骼的 3D 高斯构建照片级逼真的头部虚拟化身**（GaussianAvatars: Photorealistic Head Avatars with Rigged 3D Gaussians） ![Paper][venue-cvpr]](https://arxiv.org/abs/2312.02069) [![Star](https://img.shields.io/github/stars/ShenhanQian/GaussianAvatars.svg?style=social&label=Star)](https://github.com/ShenhanQian/GaussianAvatars) <!-- 12-23 -->
- [**用于实时辐射场渲染的 3D 高斯溅射**（3D Gaussian Splatting for Real-Time Radiance Field Rendering） ![Paper][venue-tog]](https://arxiv.org/abs/2308.04079) [![Star](https://img.shields.io/github/stars/graphdeco-inria/gaussian-splatting.svg?style=social&label=Star)](https://github.com/graphdeco-inria/gaussian-splatting) <!-- 08-23 -->

**2022**

- [**基于多分辨率哈希编码的即时神经图形基元**（Instant neural graphics primitives with a multiresolution hash encoding） ![Paper][venue-tog]](https://arxiv.org/abs/2201.05989) [![Star](https://img.shields.io/github/stars/NVlabs/instant-ngp.svg?style=social&label=Star)](https://github.com/NVlabs/instant-ngp) <!-- 01-22 -->

**2020**

- [**NeRF：将场景表示为用于视角合成的神经辐射场**（NeRF: representing scenes as neural radiance fields for view synthesis） ![Paper][venue-cacm]](https://arxiv.org/abs/2003.08934) [![Star](https://img.shields.io/github/stars/bmild/nerf.svg?style=social&label=Star)](https://github.com/bmild/nerf) <!-- 03-20 -->

**2020 年以前**

- [**AMASS：以表面形状存储的动作捕捉档案**（AMASS: Archive of Motion Capture As Surface Shapes） ![Paper][venue-iccv]](https://arxiv.org/abs/1904.03278) [![Star](https://img.shields.io/github/stars/nghorbani/moshpp.svg?style=social&label=Star)](https://github.com/nghorbani/moshpp) <!-- 04-19 -->
- [**Human3.6M：面向自然环境中 3D 人体感知的大规模数据集与预测方法**（Human3.6M: Large Scale Datasets and Predictive Methods for 3D Human Sensing in Natural Environments） ![Paper][venue-tpami]](https://doi.org/10.1109/TPAMI.2013.248) <!-- 14 -->

<a name="sec-11"></a>

## 11. 面向地理空间系统的空间智能

[阅读第 11 章](https://spatial-agi.github.io/read/chapter-11/) · [本章参考文献](bib/chapters/11.zh-CN.md) · [本章英文清单](README.md#sec-11)

<a name="sec-11-1"></a>

### 11.1. 数字孪生

<p align="center">
  <img src="assets/figures/fig-11-1.jpg" width="72%" alt="图 11.1 — 数字孪生围绕其对应的物理资产形成闭环：构建（T1）与建模（T2）共同建立数字副本，同步（T3）依据实时观测校正副本状态，预测结果则通过独立于观测路径的控制路径驱动决策。">
</p>
<p align="center"><sub><b>图 11.1.</b> 数字孪生围绕其对应的物理资产形成闭环：构建（T1）与建模（T2）共同建立数字副本，同步（T3）依据实时观测校正副本状态，预测结果则通过独立于观测路径的控制路径驱动决策。</sub></p>

**2025**

- [**Digital Twin Catalog：大规模照片级逼真的 3D 物体数字孪生数据集**（Digital Twin Catalog: A Large-Scale Photorealistic 3D Object Digital Twin Dataset） ![Paper][venue-cvpr]](https://arxiv.org/abs/2504.08541) <!-- 04-25 -->

**2024**

- [**PhysGaussian：融合物理机制的 3D 高斯在生成式动力学中的应用**（PhysGaussian: Physics-Integrated 3D Gaussians for Generative Dynamics） ![Paper][venue-cvpr]](https://doi.org/10.1109/cvpr52733.2024.00420) [![Star](https://img.shields.io/github/stars/XPandora/PhysGaussian.svg?style=social&label=Star)](https://github.com/XPandora/PhysGaussian) <!-- 24 -->
- [**CityGaussianV2：大规模场景的高效、高几何精度重建**（CityGaussianV2: Efficient and Geometrically Accurate Reconstruction for Large-Scale Scenes） ![Paper][venue-iclr]](https://arxiv.org/abs/2411.00771) [![Star](https://img.shields.io/github/stars/Linketic/CityGaussian.svg?style=social&label=Star)](https://github.com/Linketic/CityGaussian) <!-- 11-24 -->
- [**自动创建数字表亲以实现鲁棒策略学习**（Automated Creation of Digital Cousins for Robust Policy Learning） ![Paper][venue-corl]](https://arxiv.org/abs/2410.07408) <!-- 10-24 -->
- [**URDFormer：从真实世界图像构建含铰接物体的仿真环境的流程**（URDFormer: A Pipeline for Constructing Articulated Simulation Environments from Real-World Images） ![Paper][venue-rss]](https://arxiv.org/abs/2405.11656) <!-- 05-24 -->
- [**以 2D 高斯溅射构建几何精确的辐射场**（2D Gaussian Splatting for Geometrically Accurate Radiance Fields） ![Paper][venue-siggraph]](https://arxiv.org/abs/2403.17888) [![Star](https://img.shields.io/github/stars/hbb1/2d-gaussian-splatting.svg?style=social&label=Star)](https://github.com/hbb1/2d-gaussian-splatting) <!-- 03-24 -->
- [**通过仿真调和现实：面向鲁棒操作的 Real-To-Sim-to-Real 方法**（Reconciling Reality through Simulation: A Real-To-Sim-to-Real Approach for Robust Manipulation） ![Paper][venue-rss]](https://arxiv.org/abs/2403.03949) <!-- 03-24 -->

**2023**

- [**SuGaR：用于高效 3D 网格重建与高质量网格渲染的表面对齐高斯溅射**（SuGaR: Surface-Aligned Gaussian Splatting for Efficient 3D Mesh Reconstruction and High-Quality Mesh Rendering） ![Paper][venue-cvpr]](https://arxiv.org/abs/2311.12775) [![Star](https://img.shields.io/github/stars/Anttwo/SuGaR.svg?style=social&label=Star)](https://github.com/Anttwo/SuGaR) <!-- 11-23 -->
- [**Neuralangelo：高保真神经表面重建**（Neuralangelo: High-Fidelity Neural Surface Reconstruction） ![Paper][venue-cvpr]](https://arxiv.org/abs/2306.03092) [![Star](https://img.shields.io/github/stars/NVlabs/neuralangelo.svg?style=social&label=Star)](https://github.com/NVlabs/neuralangelo) <!-- 06-23 -->
- [**PAC-NeRF：用于不依赖几何信息的系统辨识的物理增强连续介质神经辐射场**（PAC-NeRF: Physics Augmented Continuum Neural Radiance Fields for Geometry-Agnostic System Identification） ![Paper][venue-iclr]](https://arxiv.org/abs/2303.05512) <!-- 03-23 -->

**2021**

- [**从图像中提取 3D 三角网格模型、材质与光照**（Extracting Triangular 3D Models, Materials, and Lighting From Images） ![Paper][venue-cvpr]](https://arxiv.org/abs/2111.12503) [![Star](https://img.shields.io/github/stars/NVlabs/nvdiffrec.svg?style=social&label=Star)](https://github.com/NVlabs/nvdiffrec) <!-- 11-21 -->
- [**Common Objects in 3D：现实场景中类别级 3D 重建的大规模学习与评估**（Common Objects in 3D: Large-Scale Learning and Evaluation of Real-life 3D Category Reconstruction） ![Paper][venue-iccv]](https://arxiv.org/abs/2109.00512) [![Star](https://img.shields.io/github/stars/facebookresearch/co3d.svg?style=social&label=Star)](https://github.com/facebookresearch/co3d) <!-- 09-21 -->
- [**NeRFactor：未知光照下形状与反射率的神经因子分解**（NeRFactor: neural factorization of shape and reflectance under an unknown illumination） ![Paper][venue-tog]](https://arxiv.org/abs/2106.01970) [![Star](https://img.shields.io/github/stars/google/nerfactor.svg?style=social&label=Star)](https://github.com/google/nerfactor) <!-- 06-21 -->

**2020 年以前**

- [**物理信息神经网络：求解涉及非线性偏微分方程的正问题与反问题的深度学习框架**（Physics-informed neural networks: A deep learning framework for solving forward and inverse problems involving nonlinear partial differential equations） ![Paper][venue-j-comput-phys]](https://doi.org/10.1016/j.jcp.2018.10.045) [![Star](https://img.shields.io/github/stars/maziarraissi/PINNs.svg?style=social&label=Star)](https://github.com/maziarraissi/PINNs) <!-- 19 -->
- [**DiffTaichi：面向物理仿真的可微编程**（DiffTaichi: Differentiable Programming for Physical Simulation） ![Paper][venue-iclr]](https://arxiv.org/abs/1910.00935) [![Star](https://img.shields.io/github/stars/taichi-dev/difftaichi.svg?style=social&label=Star)](https://github.com/taichi-dev/difftaichi) <!-- 10-19 -->
- [**用于将深度神经网络从仿真迁移到真实世界的域随机化**（Domain randomization for transferring deep neural networks from simulation to the real world） ![Paper][venue-iros]](https://doi.org/10.1109/iros.2017.8202133) <!-- 17 -->

<a name="sec-11-2"></a>

### 11.2. GeoAI

<p align="center">
  <img src="assets/figures/fig-11-5.jpg" width="60%" alt="图 11.5 — GeoAI 形成从数据到决策的闭环：卫星、UAV、LiDAR、GNSS 与 IoT 的观测数据输入 CNN、Transformer 和集成模型，这些模型可单独使用或组合使用，其输出服务于六个应用领域，并通过规划和政策反作用于所感知的世界。">
</p>
<p align="center"><sub><b>图 11.5.</b> GeoAI 形成从数据到决策的闭环：卫星、UAV、LiDAR、GNSS 与 IoT 的观测数据输入 CNN、Transformer 和集成模型，这些模型可单独使用或组合使用，其输出服务于六个应用领域，并通过规划和政策反作用于所感知的世界。</sub></p>

**2025**

- [**SegEarth-R1：通过大语言模型进行地理空间像素推理**（SegEarth-R1: Geospatial Pixel Reasoning via Large Language Model） ![Paper][venue-arxiv]](https://arxiv.org/abs/2504.09644) [![Star](https://img.shields.io/github/stars/earth-insights/SegEarth-R1.svg?style=social&label=Star)](https://github.com/earth-insights/SegEarth-R1) <!-- 04-25 -->

**2024**

- [**利用深度学习从无人机影像中自动检测甘蔗种植行**（Automated detection of sugarcane crop lines from UAV images using deep learning） ![Paper][venue-paper]](https://doi.org/10.1016/j.inpa.2023.04.001) <!-- 24 -->
- [**结合深度学习与遥感划定地下水人工补给区**（Hybrid deep learning and remote sensing for the delineation of artificial groundwater recharge zones） ![Paper][venue-paper]](https://doi.org/10.1016/j.ejrs.2024.02.006) <!-- 24 -->
- [**构建 GeoAI 模型，评估农业用地对 PM2.5 浓度空间分布的影响**（Implementation of a GEOAI model to assess the impact of agricultural land on the spatial distribution of PM2.5 concentration） ![Paper][venue-chemosphere]](https://doi.org/10.1016/j.chemosphere.2024.141438) <!-- 24 -->
- [**利用深度学习管理沙特阿拉伯干旱地区阿卜哈市的城市生态系统：面向生态状况评估与决策的遥感建模**（Applying deep learning to manage urban ecosystems in arid Abha, Saudi Arabia: Remote sensing-based modelling for ecological condition assessment and decision-making） ![Paper][venue-heliyon]](https://doi.org/10.1016/j.heliyon.2024.e25731) <!-- 24 -->
- [**利用 Sentinel 时间序列数据与 Google Earth Engine 自动绘制生长季水稻分布图：以易受气候风险影响的孟加拉国为例**（Automated in-season rice crop mapping using Sentinel time-series data and Google Earth Engine: A case study in climate-risk prone Bangladesh） ![Paper][venue-paper]](https://doi.org/10.1016/j.jenvman.2023.119615) <!-- 24 -->
- [**在低起伏地形中利用深度卷积神经网络从激光雷达数据提取排水沟网络**（Drainage ditch network extraction from lidar data using deep convolutional neural networks in a low relief landscape） ![Paper][venue-journal-of-hydrology]](https://doi.org/10.1016/j.jhydrol.2023.130591) <!-- 24 -->
- [**预测城区太阳辐射：利用人工神经网络进行可持续城市规划的数据驱动分析**（Predicting solar radiation in the urban area: A data-driven analysis for sustainable city planning using artificial neural networking） ![Paper][venue-paper]](https://doi.org/10.1016/j.scs.2023.105042) <!-- 24 -->
- [**基于深度神经网络与多源地理空间数据的地下水出泉潜力空间预测新方法**（A New Approach Based on Deep Neural Networks and Multisource Geospatial Data for Spatial Prediction of Groundwater Spring Potential） ![Paper][venue-ieee-access]](https://doi.org/10.1109/ACCESS.2024.3360337) <!-- 24 -->
- [**基于反射率变换与卷积神经网络生成长距离河流水深数据的新框架：以中国南方北江为例**（A novel reflectance transformation and convolutional neural network framework for generating bathymetric data for long rivers: A case study on the Bei River in South China） ![Paper][venue-jag]](https://doi.org/10.1016/j.jag.2024.103682) <!-- 24 -->
- [**利用遥感与机器学习对越南得农省的森林覆盖进行分类并绘制森林火灾易发性图**（Classifying forest cover and mapping forest fire susceptibility in Dak Nong province, Vietnam utilizing remote sensing and machine learning） ![Paper][venue-ecol-informatics]](https://doi.org/10.1016/j.ecoinf.2023.102392) <!-- 24 -->
- [**IODRNN：通过增量输出分解，利用 GNSS 数据有效预测交通流**（IODRNN - Incremental output decomposition for a valid traffic flow prediction with GNSS data） ![Paper][venue-eaai]](https://doi.org/10.1016/j.engappai.2023.107520) <!-- 24 -->
- [**融合多模态信息的降水临近预报时空推理网络**（SpatioTemporal Inference Network for Precipitation Nowcasting With Multimodal Fusion） ![Paper][venue-jstars]](https://doi.org/10.1109/JSTARS.2023.3321963) <!-- 24 -->
- [**可持续协作：绿色物联网（IoT）中面向环境友好型森林火灾分类的联邦学习**（Sustainable collaboration: Federated learning for environmentally conscious forest fire classification in Green Internet of Things (IoT)） ![Paper][venue-internet-things]](https://doi.org/10.1016/j.iot.2023.101013) <!-- 24 -->

**2023**

- [**利用时间序列 SAR 影像的时空多级注意力作物制图方法**（Spatio-temporal multi-level attention crop mapping method using time-series SAR imagery） ![Paper][venue-isprs-jprs]](https://doi.org/10.1016/j.isprsjprs.2023.11.016) <!-- 23 -->
- [**用于模拟城市增密的长短期记忆模型与注意力模型**（Long Short-Term Memory and Attention Models for Simulating Urban Densification） ![Paper][venue-paper]](https://doi.org/10.1016/j.scs.2023.104852) <!-- 23 -->
- [**利用机器学习评估土壤与卫星遥感变量重要性以预测棉花产量**（Soil and satellite remote sensing variables importance using machine learning to predict cotton yield） ![Paper][venue-paper]](https://doi.org/10.1016/j.atech.2023.100292) <!-- 23 -->
- [**用于铁路环境点云全景分割的多模态深度学习**（Multimodal deep learning for point cloud panoptic segmentation of railway environments） ![Paper][venue-autcon]](https://doi.org/10.1016/j.autcon.2023.104854) <!-- 23 -->
- [**深度学习揭示了 1988 年至 2018 年气候变化背景下青藏高原植被的快速增绿**（Deep learning reveals rapid vegetation greening in changing climate from 1988 to 2018 on the Qinghai-Tibet Plateau） ![Paper][venue-ecological-indicators]](https://doi.org/10.1016/j.ecolind.2023.110020) <!-- 23 -->
- [**通过有效监督深度神经网络改进基于卫星图像时间序列的作物制图**（Improvement in crop mapping from satellite image time series by effectively supervising deep neural networks） ![Paper][venue-isprs-jprs]](https://doi.org/10.1016/j.isprsjprs.2023.03.007) <!-- 23 -->
- [**利用深度学习从高分辨率遥感图像开展巴西全国城市树冠制图与覆盖评估**（Nationwide urban tree canopy mapping and coverage assessment in Brazil from high-resolution remote sensing images using deep learning） ![Paper][venue-isprs-jprs]](https://doi.org/10.1016/j.isprsjprs.2023.02.007) <!-- 23 -->
- [**利用 3D 卷积神经网络与 Sentinel-2 时间序列进行生长季作物动态制图**（In-season and dynamic crop mapping using 3D convolution neural networks and sentinel-2 time series） ![Paper][venue-isprs-jprs]](https://doi.org/10.1016/j.isprsjprs.2022.12.005) <!-- 23 -->
- [**利用卫星影像估算巴基斯坦茶叶产量：一种基于多模态数据融合与深度神经网络的技术**（A Multimodal Data Fusion and Deep Neural Networks Based Technique for Tea Yield Estimation in Pakistan Using Satellite Imagery） ![Paper][venue-ieee-access]](https://doi.org/10.1109/ACCESS.2023.3271410) <!-- 23 -->
- [**面向城市数字孪生的时空智能框架与实验平台**（A spatiotemporal intelligent framework and experimental platform for urban digital twins） ![Paper][venue-vrih]](https://doi.org/10.1016/j.vrih.2022.08.018) <!-- 23 -->
- [**利用开放 LiDAR 点云对道路边坡进行自动检测与编目**（Automatic detection to inventory road slopes using open LiDAR point clouds） ![Paper][venue-jag]](https://doi.org/10.1016/j.jag.2023.103225) <!-- 23 -->
- [**使用单时相 PlanetScope 影像与基于深度学习的方法进行过火区制图**（Burned Area Mapping Using Unitemporal PlanetScope Imagery With a Deep Learning Based Approach） ![Paper][venue-jstars]](https://doi.org/10.1109/JSTARS.2022.3225070) <!-- 23 -->
- [**结合 UAV 与深度学习估算成熟期小麦产量：表型特征的潜力**（Combination of UAV and deep learning to estimate wheat yield at ripening stage: The potential of phenotypic features） ![Paper][venue-jag]](https://doi.org/10.1016/j.jag.2023.103494) <!-- 23 -->
- [**利用无人机辅助热成像制图对局部干旱斑块实施选择性灌溉**（Drone Aided Thermal Mapping for Selective Irrigation of Localized Dry Spots） ![Paper][venue-ieee-access]](https://doi.org/10.1109/ACCESS.2023.3237546) <!-- 23 -->
- [**GeoChat：具备视觉定位能力的遥感大型视觉语言模型**（GeoChat: Grounded Large Vision-Language Model for Remote Sensing） ![Paper][venue-cvpr]](https://arxiv.org/abs/2311.15826) [![Star](https://img.shields.io/github/stars/mbzuai-oryx/GeoChat.svg?style=social&label=Star)](https://github.com/mbzuai-oryx/GeoChat) <!-- 11-23 -->
- [**气候变化对农业土地适宜性的影响：基于可解释机器学习的欧亚案例研究**（Climate Change Impact on Agricultural Land Suitability: An Interpretable Machine Learning-Based Eurasia Case Study） ![Paper][venue-ieee-access]](https://arxiv.org/abs/2310.15912) [![Star](https://img.shields.io/github/stars/makboard/ArableLandSuitability.svg?style=social&label=Star)](https://github.com/makboard/ArableLandSuitability) <!-- 10-23 -->
- [**面向通用地理空间人工智能的基础模型**（Foundation Models for Generalist Geospatial Artificial Intelligence） ![Paper][venue-arxiv]](https://arxiv.org/abs/2310.18660) [![Star](https://img.shields.io/github/stars/ClarkCGA/cloud-gap-filling-td.svg?style=social&label=Star)](https://github.com/ClarkCGA/cloud-gap-filling-td) <!-- 10-23 -->
- [**RemoteCLIP：面向遥感的视觉语言基础模型**（RemoteCLIP: A Vision Language Foundation Model for Remote Sensing） ![Paper][venue-tgrs]](https://arxiv.org/abs/2306.11029) [![Star](https://img.shields.io/github/stars/ChenDelong1999/RemoteCLIP.svg?style=social&label=Star)](https://github.com/ChenDelong1999/RemoteCLIP) <!-- 06-23 -->

**2022**

- [**Scale-MAE：面向多尺度地理空间表征学习的尺度感知掩码自编码器**（Scale-MAE: A Scale-Aware Masked Autoencoder for Multiscale Geospatial Representation Learning） ![Paper][venue-iccv]](https://arxiv.org/abs/2212.14532) [![Star](https://img.shields.io/github/stars/bair-climate-initiative/scale-mae.svg?style=social&label=Star)](https://github.com/bair-climate-initiative/scale-mae) <!-- 12-22 -->
- [**SatMAE：面向时序与多光谱卫星影像的 Transformer 预训练**（SatMAE: Pre-training Transformers for Temporal and Multi-Spectral Satellite Imagery） ![Paper][venue-neurips]](https://arxiv.org/abs/2207.08051) [![Star](https://img.shields.io/github/stars/sustainlab-group/SatMAE.svg?style=social&label=Star)](https://github.com/sustainlab-group/SatMAE) <!-- 07-22 -->

<a name="sec-11-3"></a>

### 11.3. 航空航天工程

<p align="center">
  <img src="assets/figures/fig-11-12.jpg" width="72%" alt="图 11.12 — 航空航天领域的空间智能形成一个闭环，从机载与地面感知出发，经由“感知–推理–决策”核心，产生位姿、结构与语义、规划和表面作业等相互补充的输出。">
</p>
<p align="center"><sub><b>图 11.12.</b> 航空航天领域的空间智能形成一个闭环，从机载与地面感知出发，经由“感知–推理–决策”核心，产生位姿、结构与语义、规划和表面作业等相互补充的输出。</sub></p>

**2025**

- [**“毅力号”火星车的增强型自主导航**（Enhanced Autonomous Navigation on the Perseverance Mars Rover） ![Paper][venue-paper]](https://doi.org/10.1109/tfr.2025.3636366) <!-- 25 -->
- [**面向非合作空间目标感知的大规模合成基准数据集**（A Large-Scale Synthetic Benchmark Dataset for Non-Cooperative Space Target Perception） ![Paper][venue-scientific-data]](https://doi.org/10.1038/s41597-025-06056-8) <!-- 25 -->
- [**利用扩散先验实现可泛化的少样本卫星图像语义分割**（Exploiting Diffusion Priors for Generalizable Few-Shot Satellite Image Semantic Segmentation） ![Paper][venue-remote-sensing]](https://doi.org/10.3390/rs17223706) <!-- 25 -->
- [**SpaceMind：一种融合大小模型、基于 MCP 的在轨服务智能体架构**（SpaceMind: An MCP-based Agent Architecture Fusing Large and Small Models for On-orbit Servicing） ![Paper][venue-paper]](https://doi.org/10.36227/techrxiv.176184709.92373655/v1) <!-- 25 -->
- [**利用 Segment Anything Model 与目标检测提示的空间目标自动分割标注**（Automatic Segmentation Annotation of Space Target Using Segment Anything Model and Object Detection Prompts） ![Paper][venue-taes]](https://doi.org/10.1109/TAES.2024.3512533) <!-- 25 -->
- [**将语言建模与检索增强生成集成到航天任务决策支持工具中**（Language Modeling and Retrieval-Augmented Generation for Integration in Space Operation Decision Support Tools） ![Paper][venue-paper]](https://doi.org/10.52202/083095-0016) <!-- 25 -->
- [**面向可解释卫星调度的知识图谱问答**（Question Answering over Knowledge Graphs for Explainable Satellite Scheduling） ![Paper][venue-j-aerosp-inf-syst]](https://doi.org/10.2514/1.i011531) <!-- 25 -->
- [**让大语言模型在《坎巴拉太空计划》中担任自主航天器操作员**（Large Language Models as Autonomous Spacecraft Operators in Kerbal Space Program） ![Paper][venue-arxiv]](https://arxiv.org/abs/2505.19896) <!-- 05-25 -->
- [**面向非合作航天器的双目事件相机 6-DOF 位姿跟踪**（Stereo Event-Based, 6-DOF Pose Tracking for Uncooperative Spacecraft） ![Paper][venue-tgrs]](https://arxiv.org/abs/2503.12732) [![Star](https://img.shields.io/github/stars/Zibin6/SE6PT.svg?style=social&label=Star)](https://github.com/Zibin6/SE6PT) <!-- 03-25 -->
- [**将微调后的语言模型用作航天系统控制器**（Fine-Tuned Language Models as Space Systems Controllers） ![Paper][venue-arxiv]](https://arxiv.org/abs/2501.16588) <!-- 01-25 -->
- [**视觉语言模型作为航天领域的操作智能体**（Visual Language Models as Operator Agents in the Space Domain） ![Paper][venue-arxiv]](https://arxiv.org/abs/2501.07802) <!-- 01-25 -->

**2023**

- [**SpaceGym：非合作航天任务中的离散博弈与微分博弈**（SpaceGym: Discrete and Differential Games in Non-Cooperative Space Operations） ![Paper][venue-paper]](https://doi.org/10.1109/aero55745.2023.10115968) <!-- 23 -->
- [**卫星部件语义分割：视频数据集与实时金字塔注意力及解耦注意力网络**（Satellite Component Semantic Segmentation: Video Dataset and Real-Time Pyramid Attention and Decoupled Attention Network） ![Paper][venue-taes]](https://doi.org/10.1109/TAES.2023.3282608) <!-- 23 -->

**2022**

- [**面向非合作航天器的 3D 部件分割网络与数据集**（3D Component Segmentation Network and Dataset for Non-Cooperative Spacecraft） ![Paper][venue-aerospace]](https://doi.org/10.3390/aerospace9050248) <!-- 22 -->
- [**CubeSat-CDT：面向对称航天器 6-DoF 轨迹估计的跨域数据集**（CubeSat-CDT: A Cross-Domain Dataset for 6-DoF Trajectory Estimation of a Symmetric Spacecraft） ![Paper][venue-eccvw]](https://doi.org/10.1007/978-3-031-25056-9_8) <!-- 22 -->
- [**跨域航天器位姿估计中的鲁棒多任务学习与在线优化**（Robust Multi-Task Learning and Online Refinement for Spacecraft Pose Estimation across Domain Gap） ![Paper][venue-arxiv]](https://arxiv.org/abs/2203.04275) [![Star](https://img.shields.io/github/stars/tpark94/spnv2.svg?style=social&label=Star)](https://github.com/tpark94/spnv2) <!-- 03-22 -->

**2021**

- [**利用空间环境知识的航天器识别：仿真器、数据集、竞赛设计与分析**（Spacecraft Recognition Leveraging Knowledge of Space Environment: Simulator, Dataset, Competition Design and Analysis） ![Paper][venue-paper]](https://doi.org/10.1109/icipc53495.2021.9620184) <!-- 21 -->
- [**SPEED+：面向跨域航天器位姿估计的下一代数据集**（SPEED+: Next-Generation Dataset for Spacecraft Pose Estimation across Domain Gap） ![Paper][venue-arxiv]](https://arxiv.org/abs/2110.03101) [![Star](https://img.shields.io/github/stars/tpark94/speedplusbaseline.svg?style=social&label=Star)](https://github.com/tpark94/speedplusbaseline) <!-- 10-21 -->

**2020 年以前**

- [**卫星位姿估计挑战赛：数据集、竞赛设计与结果**（Satellite Pose Estimation Challenge: Dataset, Competition Design, and Results） ![Paper][venue-taes]](https://arxiv.org/abs/1911.02050) <!-- 11-19 -->
- [**火星探测车视觉里程计的两年应用实践**（Two years of Visual Odometry on the Mars Exploration Rovers） ![Paper][venue-jfr]](https://doi.org/10.1002/rob.20184) <!-- 07 -->
- [**面向航天器自主运行的 Remote Agent 实验设计**（Design of the Remote Agent experiment for spacecraft autonomy） ![Paper][venue-paper]](https://doi.org/10.1109/aero.1998.687914) <!-- 98 -->

<a name="sec-12"></a>

## 12. 面向生物医学与自然科学的空间智能

[阅读第 12 章](https://spatial-agi.github.io/read/chapter-12/) · [本章参考文献](bib/chapters/12.zh-CN.md) · [本章英文清单](README.md#sec-12)

<a name="sec-12-1"></a>

### 12.1. 医学与临床医疗

<p align="center">
  <img src="assets/figures/fig-12-1.jpg" width="72%" alt="图 12.1 — 临床空间智能包含两条相互连接的信息路径：采集到的观测数据支持解剖结构感知和针对患者的个性化规划，实时成像与跟踪则更新介入操作引导所需的配准关系。">
</p>
<p align="center"><sub><b>图 12.1.</b> 临床空间智能包含两条相互连接的信息路径：采集到的观测数据支持解剖结构感知和针对患者的个性化规划，实时成像与跟踪则更新介入操作引导所需的配准关系。</sub></p>

**2023**

- [**SegVol：通用交互式三维医学影像分割**（SegVol: Universal and Interactive Volumetric Medical Image Segmentation） ![Paper][venue-neurips]](https://arxiv.org/abs/2311.13385) [![Star](https://img.shields.io/github/stars/BAAI-DCAI/SegVol.svg?style=social&label=Star)](https://github.com/BAAI-DCAI/SegVol) <!-- 11-23 -->
- [**SAM-Med3D：迈向三维医学影像的通用分割模型**（SAM-Med3D: Towards General-Purpose Segmentation Models for Volumetric Medical Images） ![Paper][venue-eccvw]](https://arxiv.org/abs/2310.15161) [![Star](https://img.shields.io/github/stars/uni-medical/SAM-Med3D.svg?style=social&label=Star)](https://github.com/uni-medical/SAM-Med3D) <!-- 10-23 -->
- [**医学影像中的任意目标分割**（Segment Anything in Medical Images） ![Paper][venue-arxiv]](https://arxiv.org/abs/2304.12306) [![Star](https://img.shields.io/github/stars/bowang-lab/MedSAM.svg?style=social&label=Star)](https://github.com/bowang-lab/MedSAM) <!-- 04-23 -->

**2022**

- [**MONAI：面向医疗健康深度学习的开源框架**（MONAI: An open-source framework for deep learning in healthcare） ![Paper][venue-arxiv]](https://arxiv.org/abs/2211.02701) [![Star](https://img.shields.io/github/stars/Project-MONAI/MONAI.svg?style=social&label=Star)](https://github.com/Project-MONAI/MONAI) <!-- 11-22 -->
- [**NAF：面向稀疏视角 CBCT 重建的神经衰减场**（NAF: Neural Attenuation Fields for Sparse-View CBCT Reconstruction） ![Paper][venue-miccai]](https://arxiv.org/abs/2209.14540) [![Star](https://img.shields.io/github/stars/Ruyi-Zha/naf_cbct.svg?style=social&label=Star)](https://github.com/Ruyi-Zha/naf_cbct) <!-- 09-22 -->
- [**TotalSegmentator：CT 图像中 104 个解剖结构的稳健分割**（TotalSegmentator: robust segmentation of 104 anatomical structures in CT images） ![Paper][venue-arxiv]](https://arxiv.org/abs/2208.05868) [![Star](https://img.shields.io/github/stars/wasserth/TotalSegmentator.svg?style=social&label=Star)](https://github.com/wasserth/TotalSegmentator) <!-- 08-22 -->
- [**AMOS：面向通用医学图像分割的大规模腹部多器官基准**（AMOS: A Large-Scale Abdominal Multi-Organ Benchmark for Versatile Medical Image Segmentation） ![Paper][venue-neurips]](https://arxiv.org/abs/2206.08023) [![Star](https://img.shields.io/github/stars/JiYuanFeng/AMOS.svg?style=social&label=Star)](https://github.com/JiYuanFeng/AMOS) <!-- 06-22 -->
- [**机器人手术中可变形组织立体 3D 重建的神经渲染**（Neural Rendering for Stereo 3D Reconstruction of Deformable Tissues in Robotic Surgery） ![Paper][venue-miccai]](https://arxiv.org/abs/2206.15255) [![Star](https://img.shields.io/github/stars/med-air/EndoNeRF.svg?style=social&label=Star)](https://github.com/med-air/EndoNeRF) <!-- 06-22 -->

**2021**

- [**nnU-Net：基于深度学习的生物医学图像分割自配置方法**（nnU-Net: a self-configuring method for deep learning-based biomedical image segmentation） ![Paper][venue-nature-methods]](https://doi.org/10.1038/s41592-020-01008-z) [![Star](https://img.shields.io/github/stars/MIC-DKFZ/nnUNet.svg?style=social&label=Star)](https://github.com/MIC-DKFZ/nnUNet) <!-- 21 -->
- [**TransMorph：用于无监督医学图像配准的 Transformer**（TransMorph: Transformer for unsupervised medical image registration） ![Paper][venue-media]](https://arxiv.org/abs/2111.10480) [![Star](https://img.shields.io/github/stars/junyuchen245/TransMorph_Transformer_for_Medical_Image_Registration.svg?style=social&label=Star)](https://github.com/junyuchen245/TransMorph_Transformer_for_Medical_Image_Registration) <!-- 11-21 -->
- [**UNETR：用于 3D 医学图像分割的 Transformer**（UNETR: Transformers for 3D Medical Image Segmentation） ![Paper][venue-wacv]](https://arxiv.org/abs/2103.10504) <!-- 03-21 -->
- [**直接重建全心脏网格的深度学习方法**（A deep-learning approach for direct whole-heart mesh reconstruction） ![Paper][venue-media]](https://arxiv.org/abs/2102.07899) [![Star](https://img.shields.io/github/stars/fkong7/MeshDeformNet.svg?style=social&label=Star)](https://github.com/fkong7/MeshDeformNet) <!-- 02-21 -->

**2020**

- [**Voxel2Mesh：从体数据生成 3D 网格模型**（Voxel2Mesh: 3D Mesh Model Generation from Volumetric Data） ![Paper][venue-miccai]](https://doi.org/10.1007/978-3-030-59719-1_30) [![Star](https://img.shields.io/github/stars/cvlab-epfl/voxel2mesh.svg?style=social&label=Star)](https://github.com/cvlab-epfl/voxel2mesh) <!-- 20 -->

**2020 年以前**

- [**增强 CT 成像中肾脏与肾肿瘤分割的最新进展：KiTS19 挑战赛结果**（The state of the art in kidney and kidney tumor segmentation in contrast-enhanced CT imaging: Results of the KiTS19 challenge） ![Paper][venue-media]](https://arxiv.org/abs/1912.01054) [![Star](https://img.shields.io/github/stars/neheller/kits19.svg?style=social&label=Star)](https://github.com/neheller/kits19) <!-- 12-19 -->
- [**VoxelMorph：一种可变形医学图像配准的学习框架**（VoxelMorph: A Learning Framework for Deformable Medical Image Registration） ![Paper][venue-tmi]](https://arxiv.org/abs/1809.05231) [![Star](https://img.shields.io/github/stars/voxelmorph/voxelmorph.svg?style=social&label=Star)](https://github.com/voxelmorph/voxelmorph) <!-- 09-18 -->
- [**V-Net：用于三维医学影像分割的全卷积神经网络**（V-Net: Fully Convolutional Neural Networks for Volumetric Medical Image Segmentation） ![Paper][venue-3dv]](https://arxiv.org/abs/1606.04797) [![Star](https://img.shields.io/github/stars/faustomilletari/VNet.svg?style=social&label=Star)](https://github.com/faustomilletari/VNet) <!-- 06-16 -->

<a name="sec-12-2"></a>

### 12.2. 自然科学

<p align="center">
  <img src="assets/figures/fig-12-5.jpg" width="60%" alt="图 12.5 — 物理学、化学与生命科学中的空间智能（按列排列），各领域都对应相同的三项能力（按行排列）。">
</p>
<p align="center"><sub><b>图 12.5.</b> 物理学、化学与生命科学中的空间智能（按列排列），各领域都对应相同的三项能力（按行排列）。</sub></p>

**2024**

- [**使用 AlphaFold 3 准确预测生物分子相互作用结构**（Accurate structure prediction of biomolecular interactions with AlphaFold 3） ![Paper][venue-nature]](https://doi.org/10.1038/s41586-024-07487-w) [![Star](https://img.shields.io/github/stars/google-deepmind/alphafold3.svg?style=social&label=Star)](https://github.com/google-deepmind/alphafold3) <!-- 24 -->

**2023**

- [**使用 RFdiffusion 从头设计蛋白质结构与功能**（De novo design of protein structure and function with RFdiffusion） ![Paper][venue-nature]](https://doi.org/10.1038/s41586-023-06415-8) [![Star](https://img.shields.io/github/stars/RosettaCommons/RFdiffusion.svg?style=social&label=Star)](https://github.com/RosettaCommons/RFdiffusion) <!-- 23 -->
- [**MatterGen：一种用于无机材料设计的生成模型**（MatterGen: a generative model for inorganic materials design） ![Paper][venue-nature]](https://arxiv.org/abs/2312.03687) [![Star](https://img.shields.io/github/stars/janosh/pymatviz.svg?style=social&label=Star)](https://github.com/janosh/pymatviz) <!-- 12-23 -->
- [**通过联合等变扩散进行晶体结构预测**（Crystal Structure Prediction by Joint Equivariant Diffusion） ![Paper][venue-neurips]](https://arxiv.org/abs/2309.04475) [![Star](https://img.shields.io/github/stars/jiaor17/DiffCSP.svg?style=social&label=Star)](https://github.com/jiaor17/DiffCSP) <!-- 07-23 -->

**2022**

- [**ProteinMPNN：基于深度学习的鲁棒蛋白质序列设计**（Robust deep learning based protein sequence design using ProteinMPNN） ![Paper][venue-paper]](https://doi.org/10.1101/2022.06.03.494563) [![Star](https://img.shields.io/github/stars/dauparas/ProteinMPNN.svg?style=social&label=Star)](https://github.com/dauparas/ProteinMPNN) <!-- 22 -->
- [**覆盖元素周期表的通用原子间势：一种图深度学习方法**（A universal graph deep learning interatomic potential for the periodic table） ![Paper][venue-nature-computational-science]](https://doi.org/10.1038/s43588-022-00349-3) [![Star](https://img.shields.io/github/stars/materialyzeai/m3gnet.svg?style=social&label=Star)](https://github.com/materialyzeai/m3gnet) <!-- 22 -->
- [**用于高数据效率、高精度原子间势建模的 SE(3) 等变图神经网络**（SE(3)-Equivariant Graph Neural Networks for Data-Efficient and Accurate Interatomic Potentials） ![Paper][venue-paper]](https://doi.org/10.21203/rs.3.rs-244137/v1) <!-- 22 -->
- [**DiffDock：面向分子对接的扩散步骤、扭转与转动**（DiffDock: Diffusion Steps, Twists, and Turns for Molecular Docking） ![Paper][venue-iclr]](https://arxiv.org/abs/2210.01776) [![Star](https://img.shields.io/github/stars/gcorso/DiffDock.svg?style=social&label=Star)](https://github.com/gcorso/DiffDock) <!-- 10-22 -->
- [**用于生成分子构象的扭转角扩散**（Torsional Diffusion for Molecular Conformer Generation） ![Paper][venue-neurips]](https://arxiv.org/abs/2206.01729) [![Star](https://img.shields.io/github/stars/gcorso/torsional-diffusion.svg?style=social&label=Star)](https://github.com/gcorso/torsional-diffusion) <!-- 06-22 -->
- [**学习用于大规模原子级动力学的局部等变表征**（Learning Local Equivariant Representations for Large-Scale Atomistic Dynamics） ![Paper][venue-arxiv]](https://arxiv.org/abs/2204.05249) [![Star](https://img.shields.io/github/stars/mir-group/allegro.svg?style=social&label=Star)](https://github.com/mir-group/allegro) <!-- 04-22 -->
- [**用于 3D 分子生成的等变扩散**（Equivariant Diffusion for Molecule Generation in 3D） ![Paper][venue-icml]](https://arxiv.org/abs/2203.17003) [![Star](https://img.shields.io/github/stars/ehoogeboom/e3_diffusion_for_molecules.svg?style=social&label=Star)](https://github.com/ehoogeboom/e3_diffusion_for_molecules) <!-- 03-22 -->
- [**GeoDiff：一种用于分子构象生成的几何扩散模型**（GeoDiff: A Geometric Diffusion Model for Molecular Conformation Generation） ![Paper][venue-iclr]](https://arxiv.org/abs/2203.02923) [![Star](https://img.shields.io/github/stars/MinkaiXu/GeoDiff.svg?style=social&label=Star)](https://github.com/MinkaiXu/GeoDiff) <!-- 03-22 -->
- [**EquiBind：用于药物结合结构预测的几何深度学习**（EquiBind: Geometric Deep Learning for Drug Binding Structure Prediction） ![Paper][venue-icml]](https://arxiv.org/abs/2202.05146) [![Star](https://img.shields.io/github/stars/HannesStark/EquiBind.svg?style=social&label=Star)](https://github.com/HannesStark/EquiBind) <!-- 02-22 -->

**2021**

- [**CryoDRGN：使用神经网络重建异质性冷冻电镜结构**（CryoDRGN: reconstruction of heterogeneous cryo-EM structures using neural networks） ![Paper][venue-nature-methods]](https://doi.org/10.1038/s41592-020-01049-4) <!-- 21 -->
- [**用于周期性材料生成的晶体扩散变分自编码器**（Crystal Diffusion Variational Autoencoder for Periodic Material Generation） ![Paper][venue-iclr]](https://arxiv.org/abs/2110.06197) [![Star](https://img.shields.io/github/stars/txie-93/cdvae.svg?style=social&label=Star)](https://github.com/txie-93/cdvae) <!-- 10-21 -->
- [**用于张量性质与分子光谱预测的等变消息传递**（Equivariant message passing for the prediction of tensorial properties and molecular spectra） ![Paper][venue-icml]](https://arxiv.org/abs/2102.03150) <!-- 02-21 -->

**2020**

- [**使用图网络学习基于网格的仿真**（Learning Mesh-Based Simulation with Graph Networks） ![Paper][venue-iclr]](https://arxiv.org/abs/2010.03409) [![Star](https://img.shields.io/github/stars/google-deepmind/deepmind-research.svg?style=social&label=Star)](https://github.com/google-deepmind/deepmind-research/tree/master/meshgraphnets) <!-- 10-20 -->
- [**面向参数化偏微分方程的傅里叶神经算子**（Fourier Neural Operator for Parametric Partial Differential Equations） ![Paper][venue-iclr]](https://arxiv.org/abs/2010.08895) <!-- 10-20 -->
- [**使用周期激活函数的隐式神经表征**（Implicit Neural Representations with Periodic Activation Functions） ![Paper][venue-neurips]](https://arxiv.org/abs/2006.09661) [![Star](https://img.shields.io/github/stars/vsitzmann/siren.svg?style=social&label=Star)](https://github.com/vsitzmann/siren) <!-- 06-20 -->
- [**面向分子图的方向性消息传递**（Directional Message Passing for Molecular Graphs） ![Paper][venue-iclr]](https://arxiv.org/abs/2003.03123) [![Star](https://img.shields.io/github/stars/gasteigerjo/dimenet.svg?style=social&label=Star)](https://github.com/gasteigerjo/dimenet) <!-- 03-20 -->
- [**用图网络学习模拟复杂物理过程**（Learning to Simulate Complex Physics with Graph Networks） ![Paper][venue-icml]](https://arxiv.org/abs/2002.09405) [![Star](https://img.shields.io/github/stars/google-deepmind/deepmind-research.svg?style=social&label=Star)](https://github.com/google-deepmind/deepmind-research/tree/master/learning_to_simulate) <!-- 02-20 -->

**2020 年以前**

- [**哈密顿神经网络**（Hamiltonian Neural Networks） ![Paper][venue-neurips]](https://arxiv.org/abs/1906.01563) [![Star](https://img.shields.io/github/stars/greydanus/hamiltonian-nn.svg?style=social&label=Star)](https://github.com/greydanus/hamiltonian-nn) <!-- 06-19 -->
- [**MoleculeNet：分子机器学习的基准**（MoleculeNet: a benchmark for molecular machine learning） ![Paper][venue-paper]](https://doi.org/10.1039/c7sc02664a) [![Star](https://img.shields.io/github/stars/deepchem/deepchem.svg?style=social&label=Star)](https://github.com/deepchem/deepchem/tree/master/deepchem/molnet) <!-- 18 -->
- [**神经常微分方程**（Neural Ordinary Differential Equations） ![Paper][venue-neurips]](https://arxiv.org/abs/1806.07366) [![Star](https://img.shields.io/github/stars/rtqichen/torchdiffeq.svg?style=social&label=Star)](https://github.com/rtqichen/torchdiffeq) <!-- 06-18 -->
- [**SchNet：用于建模量子相互作用的连续滤波卷积神经网络**（SchNet: A continuous-filter convolutional neural network for modeling quantum interactions） ![Paper][venue-neurips]](https://proceedings.neurips.cc/paper/2017/hash/303ed4c69846ab36c2904d3ba8573050-Abstract.html) [![Star](https://img.shields.io/github/stars/atomistic-machine-learning/schnetpack.svg?style=social&label=Star)](https://github.com/atomistic-machine-learning/schnetpack) <!-- 17 -->

<a name="sec-13"></a>

## 13. 面向智能辅助的空间智能

[阅读第 13 章](https://spatial-agi.github.io/read/chapter-13/) · [本章参考文献](bib/chapters/13.zh-CN.md) · [本章英文清单](README.md#sec-13)

<a name="sec-13-2"></a>

### 13.2. 系统概述

<p align="center">
  <img src="assets/figures/fig-13-1.jpg" width="86%" alt="图 13.1 — 助手将每次新观测的结果与有关房间、物体和人员的持久记忆联系起来。">
</p>
<p align="center"><sub><b>图 13.1.</b> 助手将每次新观测的结果与有关房间、物体和人员的持久记忆联系起来。</sub></p>

**2025**

- [**EMMOE：开放环境中具身移动操作的综合基准**（EMMOE: A Comprehensive Benchmark for Embodied Mobile Manipulation in Open Environments） ![Paper][venue-arxiv]](https://arxiv.org/abs/2503.08604) [![Star](https://img.shields.io/github/stars/silence143/EMMOE.svg?style=social&label=Star)](https://github.com/silence143/EMMOE) <!-- 03-25 -->

<a name="sec-13-3"></a>

### 13.3. 关键任务 1：管理物理环境

<p align="center">
  <img src="assets/figures/fig-13-2.jpg" width="86%" alt="图 13.2 — 助手借助同一张家庭地图寻找物体，并判断它应该放在哪里。">
</p>
<p align="center"><sub><b>图 13.2.</b> 助手借助同一张家庭地图寻找物体，并判断它应该放在哪里。</sub></p>

**2024**

- [**OpenEQA：基础模型时代的具身问答**（OpenEQA: Embodied Question Answering in the Era of Foundation Models） ![Paper][venue-cvpr]](https://doi.org/10.1109/CVPR52733.2024.01560) [![Star](https://img.shields.io/github/stars/facebookresearch/open-eqa.svg?style=social&label=Star)](https://github.com/facebookresearch/open-eqa) <!-- 24 -->
- [**ConceptGraphs：面向感知与规划的开放词汇 3D 场景图**（ConceptGraphs: Open-Vocabulary 3D Scene Graphs for Perception and Planning） ![Paper][venue-icra]](https://doi.org/10.1109/icra57147.2024.10610243) [![Star](https://img.shields.io/github/stars/concept-graphs/concept-graphs.svg?style=social&label=Star)](https://github.com/concept-graphs/concept-graphs) <!-- 24 -->
- [**π₀：面向通用机器人控制的视觉-语言-动作流模型**（π₀: A Vision-Language-Action Flow Model for General Robot Control） ![Paper][venue-rss]](https://arxiv.org/abs/2410.24164) [![Star](https://img.shields.io/github/stars/Physical-Intelligence/openpi.svg?style=social&label=Star)](https://github.com/Physical-Intelligence/openpi) <!-- 10-24 -->
- [**OpenVLA：开源视觉-语言-动作模型**（OpenVLA: An Open-Source Vision-Language-Action Model） ![Paper][venue-corl]](https://arxiv.org/abs/2406.09246) [![Star](https://img.shields.io/github/stars/openvla/openvla.svg?style=social&label=Star)](https://github.com/openvla/openvla) <!-- 06-24 -->
- [**OK-Robot：为机器人集成开放知识模型时，什么才真正重要？**（OK-Robot: What Really Matters in Integrating Open-Knowledge Models for Robotics） ![Paper][venue-arxiv]](https://arxiv.org/abs/2401.12202) [![Star](https://img.shields.io/github/stars/ok-robot/ok-robot.svg?style=social&label=Star)](https://github.com/ok-robot/ok-robot) <!-- 01-24 -->
- [**Mobile ALOHA：通过低成本全身遥操作学习双臂移动操作**（Mobile ALOHA: Learning Bimanual Mobile Manipulation with Low-Cost Whole-Body Teleoperation） ![Paper][venue-corl]](https://arxiv.org/abs/2401.02117) [![Star](https://img.shields.io/github/stars/MarkFzp/mobile-aloha.svg?style=social&label=Star)](https://github.com/MarkFzp/mobile-aloha) <!-- 01-24 -->

**2023**

- [**HomeRobot：开放词汇移动操作**（HomeRobot: Open-Vocabulary Mobile Manipulation） ![Paper][venue-corl]](https://arxiv.org/abs/2306.11565) [![Star](https://img.shields.io/github/stars/facebookresearch/home-robot.svg?style=social&label=Star)](https://github.com/facebookresearch/home-robot) <!-- 06-23 -->
- [**TidyBot：基于大语言模型的个性化机器人辅助**（TidyBot: personalized robot assistance with large language models） ![Paper][venue-autonomous-robots]](https://arxiv.org/abs/2305.05658) [![Star](https://img.shields.io/github/stars/jimmyyhwu/tidybot.svg?style=social&label=Star)](https://github.com/jimmyyhwu/tidybot) <!-- 05-23 -->
- [**ConceptFusion：开放集多模态 3D 建图**（ConceptFusion: Open-set multimodal 3D mapping） ![Paper][venue-rss]](https://arxiv.org/abs/2302.07241) [![Star](https://img.shields.io/github/stars/concept-fusion/concept-fusion.svg?style=social&label=Star)](https://github.com/concept-fusion/concept-fusion) <!-- 02-23 -->

**2022**

- [**TIDEE：利用视觉-语义常识先验整理陌生房间**（TIDEE: Tidying Up Novel Rooms Using Visuo-Semantic Commonsense Priors） ![Paper][venue-eccv]](https://doi.org/10.1007/978-3-031-19842-7_28) [![Star](https://img.shields.io/github/stars/GabeSarch/TIDEE.svg?style=social&label=Star)](https://github.com/GabeSarch/TIDEE) <!-- 22 -->
- [**Housekeep：利用常识推理整理虚拟家庭**（Housekeep: Tidying Virtual Households Using Commonsense Reasoning） ![Paper][venue-eccv]](https://arxiv.org/abs/2205.10712) [![Star](https://img.shields.io/github/stars/yashkant/housekeep.svg?style=social&label=Star)](https://github.com/yashkant/housekeep) <!-- 05-22 -->
- [**Hydra：用于 3D 场景图构建与优化的实时空间感知系统**（Hydra: A Real-time Spatial Perception System for 3D Scene Graph Construction and Optimization） ![Paper][venue-rss]](https://arxiv.org/abs/2201.13360) [![Star](https://img.shields.io/github/stars/MIT-SPARK/Hydra.svg?style=social&label=Star)](https://github.com/MIT-SPARK/Hydra) <!-- 01-22 -->

**2021**

- [**基于视觉的房间物品重排**（Visual Room Rearrangement） ![Paper][venue-cvpr]](https://doi.org/10.1109/cvpr46437.2021.00586) [![Star](https://img.shields.io/github/stars/allenai/ai2thor-rearrangement.svg?style=social&label=Star)](https://github.com/allenai/ai2thor-rearrangement) <!-- 21 -->
- [**Ego4D：通过 3,000 小时的第一人称视频环游世界**（Ego4D: Around the World in 3, 000 Hours of Egocentric Video） ![Paper][venue-cvpr]](https://arxiv.org/abs/2110.07058) [![Star](https://img.shields.io/github/stars/facebookresearch/Ego4d.svg?style=social&label=Star)](https://github.com/facebookresearch/Ego4d) <!-- 10-21 -->

**2020**

- [**重排：具身智能的一项挑战**（Rearrangement: A Challenge for Embodied AI） ![Paper][venue-arxiv]](https://arxiv.org/abs/2011.01975) <!-- 11-20 -->
- [**利用目标导向的语义探索实现以物体为目标的导航**（Object Goal Navigation using Goal-Oriented Semantic Exploration） ![Paper][venue-neurips]](https://arxiv.org/abs/2007.00643) [![Star](https://img.shields.io/github/stars/devendrachaplot/Object-Goal-Navigation.svg?style=social&label=Star)](https://github.com/devendrachaplot/Object-Goal-Navigation) <!-- 07-20 -->

**2020 年以前**

- [**3D 场景图：统一表示语义、3D 空间与相机的结构**（3D Scene Graph: A Structure for Unified Semantics, 3D Space, and Camera） ![Paper][venue-iccv]](https://arxiv.org/abs/1910.02527) [![Star](https://img.shields.io/github/stars/StanfordVL/3DSceneGraph.svg?style=social&label=Star)](https://github.com/StanfordVL/3DSceneGraph) <!-- 10-19 -->
- [**具身问答**（Embodied Question Answering） ![Paper][venue-cvpr]](https://doi.org/10.1109/cvpr.2018.00008) [![Star](https://img.shields.io/github/stars/facebookresearch/EmbodiedQA.svg?style=social&label=Star)](https://github.com/facebookresearch/EmbodiedQA) <!-- 18 -->

<a name="sec-13-4"></a>

### 13.4. 关键任务 2：共同居住与协作

<p align="center">
  <img src="assets/figures/fig-13-3.jpg" width="86%" alt="图 13.3 — 物品交接取决于对方的视角、伸手可及的范围和偏好的距离。">
</p>
<p align="center"><sub><b>图 13.3.</b> 物品交接取决于对方的视角、伸手可及的范围和偏好的距离。</sub></p>

**2025**

- [**一种具身 AR 导航智能体：集成 BIM 与检索增强生成以实现语言引导**（An Embodied AR Navigation Agent: Integrating BIM with Retrieval-Augmented Generation for Language Guidance） ![Paper][venue-ismar]](https://arxiv.org/abs/2508.16602) <!-- 08-25 -->

**2024**

- [**SpatialVLM：赋予视觉语言模型空间推理能力**（SpatialVLM: Endowing Vision-Language Models with Spatial Reasoning Capabilities） ![Paper][venue-cvpr]](https://arxiv.org/abs/2401.12168) <!-- 01-24 -->

**2023**

- [**PIT：用于行人过街意图预测的渐进交互 Transformer**（PIT: Progressive Interaction Transformer for Pedestrian Crossing Intention Prediction） ![Paper][venue-paper]](https://doi.org/10.1109/tits.2023.3309309) <!-- 23 -->

**2022**

- [**符合社会规范的导航数据集（SCAND）：面向社会化导航的大规模示范数据集**（Socially CompliAnt Navigation Dataset (SCAND): A Large-Scale Dataset of Demonstrations for Social Navigation） ![Paper][venue-ra--l]](https://doi.org/10.1109/lra.2022.3184025) <!-- 22 -->

**2021**

- [**TEACh：任务驱动的可对话具身智能体**（TEACh: Task-Driven Embodied Agents That Chat） ![Paper][venue-aaai]](https://arxiv.org/abs/2110.00534) [![Star](https://img.shields.io/github/stars/alexa/teach.svg?style=social&label=Star)](https://github.com/alexa/teach) <!-- 10-21 -->
- [**Ego4D：通过 3,000 小时的第一人称视频环游世界**（Ego4D: Around the World in 3, 000 Hours of Egocentric Video） ![Paper][venue-cvpr]](https://arxiv.org/abs/2110.07058) [![Star](https://img.shields.io/github/stars/facebookresearch/Ego4d.svg?style=social&label=Star)](https://github.com/facebookresearch/Ego4d) <!-- 10-21 -->

**2020**

- [**ReferIt3D：面向真实场景细粒度 3D 物体识别的神经倾听者**（ReferIt3D: Neural Listeners for Fine-Grained 3D Object Identification in Real-World Scenes） ![Paper][venue-eccv]](https://doi.org/10.1007/978-3-030-58452-8_25) [![Star](https://img.shields.io/github/stars/referit3d/referit3d.svg?style=social&label=Star)](https://github.com/referit3d/referit3d) <!-- 20 -->

**2020 年以前**

- [**人群-机器人交互：基于注意力深度强化学习的人群感知机器人导航**（Crowd-Robot Interaction: Crowd-Aware Robot Navigation With Attention-Based Deep Reinforcement Learning） ![Paper][venue-icra]](https://doi.org/10.1109/icra.2019.8794134) [![Star](https://img.shields.io/github/stars/vita-epfl/CrowdNav.svg?style=social&label=Star)](https://github.com/vita-epfl/CrowdNav) <!-- 19 -->
- [**ALFRED：理解日常任务中与环境相关联的指令的评测基准**（ALFRED: A Benchmark for Interpreting Grounded Instructions for Everyday Tasks） ![Paper][venue-cvpr]](https://arxiv.org/abs/1912.01734) [![Star](https://img.shields.io/github/stars/askforalfred/alfred.svg?style=social&label=Star)](https://github.com/askforalfred/alfred) <!-- 12-19 -->
- [**ScanRefer：使用自然语言在 RGB-D 扫描中进行 3D 物体定位**（ScanRefer: 3D Object Localization in RGB-D Scans using Natural Language） ![Paper][venue-eccv]](https://arxiv.org/abs/1912.08830) [![Star](https://img.shields.io/github/stars/daveredrum/ScanRefer.svg?style=social&label=Star)](https://github.com/daveredrum/ScanRefer) <!-- 12-19 -->
- [**通过事后优化实现遥操作与协作中的共享自主**（Shared autonomy via hindsight optimization for teleoperation and teaming） ![Paper][venue-ijrr]](https://doi.org/10.1177/0278364918776060) <!-- 18 -->
- [**视觉与语言导航：在真实环境中理解以视觉信息为依据的导航指令**（Vision-and-Language Navigation: Interpreting visually-grounded navigation instructions in real environments） ![Paper][venue-cvpr]](https://arxiv.org/abs/1711.07280) [![Star](https://img.shields.io/github/stars/peteanderson80/Matterport3DSimulator.svg?style=social&label=Star)](https://github.com/peteanderson80/Matterport3DSimulator) <!-- 11-17 -->
- [**Social LSTM：拥挤空间中的人类轨迹预测**（Social LSTM: Human Trajectory Prediction in Crowded Spaces） ![Paper][venue-cvpr]](https://doi.org/10.1109/cvpr.2016.110) <!-- 16 -->
- [**机器人运动的可读性与可预测性**（Legibility and predictability of robot motion） ![Paper][venue-paper]](https://doi.org/10.1109/HRI.2013.6483603) <!-- 13 -->
- [**一种用于共享控制的策略混合形式化方法**（A policy-blending formalism for shared control） ![Paper][venue-ijrr]](https://doi.org/10.1177/0278364913490324) <!-- 13 -->
- [**迈向无缝的人-机器人交接**（Towards Seamless Human-Robot Handovers） ![Paper][venue-paper]](https://doi.org/10.5898/JHRI.2.1.Strabala) <!-- 13 -->
- [**让机器人摆脱停滞：在密集且互动频繁的人群中导航**（Unfreezing the robot: Navigation in dense, interacting crowds） ![Paper][venue-iros]](https://doi.org/10.1109/iros.2010.5654369) <!-- 10 -->
- [**行人动力学的社会力模型**（Social force model for pedestrian dynamics） ![Paper][venue-paper]](https://doi.org/10.1103/physreve.51.4282) <!-- 95 -->
- [**隐藏的维度**（The Hidden Dimension） ![Paper][venue-book]](https://books.google.com/books?vid=ISBN9780385084765) <!-- 66 -->

<a name="sec-13-5"></a>

### 13.5. 关键任务 3：增强弱势用户的自主能力

<p align="center">
  <img src="assets/figures/fig-13-4.jpg" width="86%" alt="图 13.4 — 即使在同一场景中，也需要根据用户的目标、无障碍需求和同意情况提供不同的引导。">
</p>
<p align="center"><sub><b>图 13.4.</b> 即使在同一场景中，也需要根据用户的目标、无障碍需求和同意情况提供不同的引导。</sub></p>

**2024**

- [**OpenEQA：基础模型时代的具身问答**（OpenEQA: Embodied Question Answering in the Era of Foundation Models） ![Paper][venue-cvpr]](https://doi.org/10.1109/CVPR52733.2024.01560) [![Star](https://img.shields.io/github/stars/facebookresearch/open-eqa.svg?style=social&label=Star)](https://github.com/facebookresearch/open-eqa) <!-- 24 -->

**2022**

- [**Stretch 的设计：适用于人类室内活动环境的紧凑型轻量化移动操作机器人**（The Design of Stretch: A Compact, Lightweight Mobile Manipulator for Indoor Human Environments） ![Paper][venue-icra]](https://doi.org/10.1109/icra46639.2022.9811922) <!-- 22 -->

**2020**

- [**Assistive Gym：面向辅助机器人学的物理仿真框架**（Assistive Gym: A Physics Simulation Framework for Assistive Robotics） ![Paper][venue-icra]](https://doi.org/10.1109/icra40945.2020.9197411) [![Star](https://img.shields.io/github/stars/Healthcare-Robotics/assistive-gym.svg?style=social&label=Star)](https://github.com/Healthcare-Robotics/assistive-gym) <!-- 20 -->

**2020 年以前**

- [**迈向机器人辅助进食：触觉在使用餐叉操控食物中的作用**（Towards Robotic Feeding: Role of Haptics in Fork-Based Food Manipulation） ![Paper][venue-ra--l]](https://doi.org/10.1109/lra.2019.2894592) <!-- 19 -->
- [**VizWiz 大挑战：回答盲人提出的视觉问题**（VizWiz Grand Challenge: Answering Visual Questions from Blind People） ![Paper][venue-cvpr]](https://doi.org/10.1109/cvpr.2018.00380) <!-- 18 -->
- [**一种用于智能轮椅协同控制的决策论方法**（A Decision-Theoretic Approach for the Collaborative Control of a Smart Wheelchair） ![Paper][venue-paper]](https://doi.org/10.1007/s12369-017-0434-7) <!-- 18 -->
- [**NavCog：面向盲人的导航认知助手**（NavCog: A Navigational Cognitive Assistant for the Blind） ![Paper][venue-paper]](https://doi.org/10.1145/2935334.2935361) <!-- 16 -->
- [**CASAS：盒中智能家居**（CASAS: A Smart Home in a Box） ![Paper][venue-paper]](https://doi.org/10.1109/mc.2012.328) <!-- 13 -->
- [**服务人类的机器人：利用辅助机器人赋能残障人士**（Robots for humanity: using assistive robotics to empower people with disabilities） ![Paper][venue-paper]](https://doi.org/10.1109/mra.2012.2229950) <!-- 13 -->
- [**VizWiz：近乎实时的视觉问题解答**（VizWiz: nearly real-time answers to visual questions） ![Paper][venue-paper]](https://doi.org/10.1145/1866029.1866080) <!-- 10 -->
- [**基于阈值的三轴加速度计跌倒检测算法评估**（Evaluation of a threshold-based tri-axial accelerometer fall detection algorithm） ![Paper][venue-paper]](https://doi.org/10.1016/j.gaitpost.2006.09.012) <!-- 07 -->
- [**智能轮椅：文献综述**（Smart wheelchairs: A literature review） ![Paper][venue-paper]](https://doi.org/10.1682/jrrd.2004.08.0101) <!-- 05 -->
- [**一种利用听觉表征图像的实验系统**（An experimental system for auditory image representations） ![Paper][venue-paper]](https://doi.org/10.1109/10.121642) <!-- 92 -->

<a name="sec-13-7"></a>

### 13.7. 挑战

**2026**

- [**EmbodiedGovBench：具身智能体系统中治理、恢复与升级安全的基准**（EmbodiedGovBench: A Benchmark for Governance, Recovery, and Upgrade Safety in Embodied Agent Systems） ![Paper][venue-arxiv]](https://arxiv.org/abs/2604.11174) [![Star](https://img.shields.io/github/stars/s20sc/embodied-gov-bench.svg?style=social&label=Star)](https://github.com/s20sc/embodied-gov-bench) <!-- 04-26 -->

<a name="sec-14"></a>

## 14. 面向其他领域的空间智能

[阅读第 14 章](https://spatial-agi.github.io/read/chapter-14/) · [本章参考文献](bib/chapters/14.zh-CN.md) · [本章英文清单](README.md#sec-14)

<a name="sec-14-1"></a>

### 14.1. 建筑、工程与施工

<p align="center">
  <img src="assets/figures/fig-14-1.jpg" width="78%" alt="图 14.1 — 将现场扫描数据与建筑信息模型配准，用于进度监测与检查。">
</p>
<p align="center"><sub><b>图 14.1.</b> 将现场扫描数据与建筑信息模型配准，用于进度监测与检查。</sub></p>

**2022**

- [**连点成图：基于两级查询的建筑平面图重建**（Connecting the Dots: Floorplan Reconstruction Using Two-Level Queries） ![Paper][venue-cvpr]](https://arxiv.org/abs/2211.15658) [![Star](https://img.shields.io/github/stars/ywyue/RoomFormer.svg?style=social&label=Star)](https://github.com/ywyue/RoomFormer) <!-- 11-22 -->

**2020**

- [**Structured3D：面向结构化 3D 建模的大规模照片级真实数据集**（Structured3D: A Large Photo-Realistic Dataset for Structured 3D Modeling） ![Paper][venue-eccv]](https://doi.org/10.1007/978-3-030-58545-7_30) [![Star](https://img.shields.io/github/stars/bertjiazheng/Structured3D.svg?style=social&label=Star)](https://github.com/bertjiazheng/Structured3D) <!-- 20 -->

**2020 年以前**

- [**1:1 比例的移动机器人建造：现场建造机器人 In situ Fabricator**（Mobile robotic fabrication at 1:1 scale: the In situ Fabricator） ![Paper][venue-paper]](https://doi.org/10.1007/s41693-017-0003-5) <!-- 17 -->
- [**利用卷积神经网络进行基于深度学习的裂缝损伤检测**（Deep Learning‐Based Crack Damage Detection Using Convolutional Neural Networks） ![Paper][venue-paper]](https://doi.org/10.1111/mice.12263) <!-- 17 -->
- [**ScanNet：标注丰富的室内场景 3D 重建**（ScanNet: Richly-Annotated 3D Reconstructions of Indoor Scenes） ![Paper][venue-cvpr]](https://arxiv.org/abs/1702.04405) [![Star](https://img.shields.io/github/stars/ScanNet/ScanNet.svg?style=social&label=Star)](https://github.com/ScanNet/ScanNet) <!-- 02-17 -->
- [**大规模室内空间的 3D 语义解析**（3D Semantic Parsing of Large-Scale Indoor Spaces） ![Paper][venue-cvpr]](https://doi.org/10.1109/cvpr.2016.170) <!-- 16 -->
- [**利用无序的日常施工照片和基于 IFC 的建筑信息模型自动监测施工进度**（Automated Progress Monitoring Using Unordered Daily Construction Photographs and IFC-Based Building Information Models） ![Paper][venue-paper]](https://doi.org/10.1061/%28asce%29cp.1943-5487.0000205) <!-- 15 -->

<a name="sec-14-2"></a>

### 14.2. 体育分析与运动表现

<p align="center">
  <img src="assets/figures/fig-14-2.jpg" width="78%" alt="图 14.2 — 在赛场上跟踪球员和球，进行多视角姿态估计与战术分析。">
</p>
<p align="center"><sub><b>图 14.2.</b> 在赛场上跟踪球员和球，进行多视角姿态估计与战术分析。</sub></p>

**2023**

- [**OpenCap：从智能手机视频获取人体运动动力学**（OpenCap: Human movement dynamics from smartphone videos） ![Paper][venue-plos-comp.-biol.]](https://doi.org/10.1371/journal.pcbi.1011462) [![Star](https://img.shields.io/github/stars/opencap-org/opencap-core.svg?style=social&label=Star)](https://github.com/opencap-org/opencap-core) <!-- 23 -->
- [**SportsMOT：涵盖多种体育场景的大规模多目标跟踪数据集**（SportsMOT: A Large Multi-Object Tracking Dataset in Multiple Sports Scenes） ![Paper][venue-iccv]](https://arxiv.org/abs/2304.05170) [![Star](https://img.shields.io/github/stars/MCG-NJU/SportsMOT.svg?style=social&label=Star)](https://github.com/MCG-NJU/SportsMOT) <!-- 04-23 -->

**2022**

- [**SoccerNet-Tracking：足球视频中的多目标跟踪数据集与基准**（SoccerNet-Tracking: Multiple Object Tracking Dataset and Benchmark in Soccer Videos） ![Paper][venue-cvprw]](https://arxiv.org/abs/2204.06918) [![Star](https://img.shields.io/github/stars/SoccerNet/sn-tracking.svg?style=social&label=Star)](https://github.com/SoccerNet/sn-tracking) <!-- 04-22 -->

**2020 年以前**

- [**人体姿态的可学习三角测量**（Learnable Triangulation of Human Pose） ![Paper][venue-iccv]](https://doi.org/10.1109/iccv.2019.00781) [![Star](https://img.shields.io/github/stars/karfly/learnable-triangulation-pytorch.svg?style=social&label=Star)](https://github.com/karfly/learnable-triangulation-pytorch) <!-- 19 -->
- [**分解难以量化的运动：基于深度学习的足球预期控球价值框架**（Decomposing the Immeasurable Sport: A Deep Learning Expected Possession Value Framework for Soccer） ![Paper][venue-paper]](https://www.sloansportsconference.com/research-papers/decomposing-the-immeasurable-sport-a-deep-learning-expected-possession-value-framework-for-soccer) <!-- 19 -->
- [**多智能体体育比赛场景的多样化生成**（Diverse Generation for Multi-Agent Sports Games） ![Paper][venue-cvpr]](https://doi.org/10.1109/cvpr.2019.00474) <!-- 19 -->
- [**通过学习误差优化以实现准确的体育场地配准**（Optimizing Through Learned Errors for Accurate Sports Field Registration） ![Paper][venue-wacv]](https://arxiv.org/abs/1909.08034) [![Star](https://img.shields.io/github/stars/vcg-uvic/sportsfield_release.svg?style=social&label=Star)](https://github.com/vcg-uvic/sportsfield_release) <!-- 09-19 -->

<a name="sec-14-3"></a>

### 14.3. 文化遗产与考古学

<p align="center">
  <img src="assets/figures/fig-14-3.jpg" width="78%" alt="图 14.3 — 将文物数字化，重新拼合其碎片并重建缺失的表面。">
</p>
<p align="center"><sub><b>图 14.3.</b> 将文物数字化，重新拼合其碎片并重建缺失的表面。</sub></p>

**2024**

- [**重新拼合过去：面向真实世界 2D 与 3D 拼图求解的 RePAIR 数据集与基准**（Re-assembling the past: The RePAIR dataset and benchmark for real world 2D and 3D puzzle solving） ![Paper][venue-neurips]](https://arxiv.org/abs/2410.24010) <!-- 10-24 -->

**2023**

- [**用于实时辐射场渲染的 3D 高斯溅射**（3D Gaussian Splatting for Real-Time Radiance Field Rendering） ![Paper][venue-tog]](https://arxiv.org/abs/2308.04079) [![Star](https://img.shields.io/github/stars/graphdeco-inria/gaussian-splatting.svg?style=social&label=Star)](https://github.com/graphdeco-inria/gaussian-splatting) <!-- 08-23 -->

**2022**

- [**Breaking Bad：面向几何断裂与重新组装的数据集**（Breaking Bad: A Dataset for Geometric Fracture and Reassembly） ![Paper][venue-neurips]](https://arxiv.org/abs/2210.11463) [![Star](https://img.shields.io/github/stars/Wuziyi616/multi_part_assembly.svg?style=social&label=Star)](https://github.com/Wuziyi616/multi_part_assembly) <!-- 10-22 -->

**2020**

- [**NeRF：将场景表示为用于视角合成的神经辐射场**（NeRF: representing scenes as neural radiance fields for view synthesis） ![Paper][venue-cacm]](https://arxiv.org/abs/2003.08934) [![Star](https://img.shields.io/github/stars/bmild/nerf.svg?style=social&label=Star)](https://github.com/bmild/nerf) <!-- 03-20 -->

**2020 年以前**

- [**危地马拉北部的机载激光扫描揭示古代低地玛雅社会的复杂性**（Ancient lowland Maya complexity as revealed by airborne laser scanning of northern Guatemala） ![Paper][venue-science]](https://doi.org/10.1126/science.aau0137) <!-- 18 -->
- [**重新审视运动恢复结构（SfM）**（Structure-from-Motion Revisited） ![Paper][venue-cvpr]](https://doi.org/10.1109/CVPR.2016.445) [![Star](https://img.shields.io/github/stars/colmap/colmap.svg?style=social&label=Star)](https://github.com/colmap/colmap) <!-- 16 -->
- [**机载激光雷达、考古学与伯利兹卡拉科尔的古代玛雅景观**（Airborne LiDAR, archaeology, and the ancient Maya landscape at Caracol, Belize） ![Paper][venue-paper]](https://doi.org/10.1016/j.jas.2010.09.018) <!-- 11 -->
- [**数字米开朗基罗计划：大型雕像的 3D 扫描**（The Digital Michelangelo Project: 3D Scanning of Large Statues） ![Paper][venue-paper]](https://doi.org/10.1145/344779.344849) <!-- 00 -->

<a name="sec-14-4"></a>

### 14.4. 海洋与水下系统

<p align="center">
  <img src="assets/figures/fig-14-4.jpg" width="78%" alt="图 14.4 — 结合视觉、声学与惯性观测数据，开展水下建图与检查。">
</p>
<p align="center"><sub><b>图 14.4.</b> 结合视觉、声学与惯性观测数据，开展水下建图与检查。</sub></p>

**2022**

- [**FathomNet：赋能海洋人工智能的全球图像数据库**（FathomNet: A global image database for enabling artificial intelligence in the ocean） ![Paper][venue-scientific-reports]](https://doi.org/10.1038/s41598-022-19939-2) [![Star](https://img.shields.io/github/stars/fathomnet/fathomnet-py.svg?style=social&label=Star)](https://github.com/fathomnet/fathomnet-py) <!-- 22 -->

**2020**

- [**快速水下图像增强以提升视觉感知**（Fast Underwater Image Enhancement for Improved Visual Perception） ![Paper][venue-ra--l]](https://doi.org/10.1109/lra.2020.2974710) [![Star](https://img.shields.io/github/stars/xahidbuffon/FUnIE-GAN.svg?style=social&label=Star)](https://github.com/xahidbuffon/FUnIE-GAN) <!-- 20 -->
- [**水下图像增强基准数据集及其扩展**（An Underwater Image Enhancement Benchmark Dataset and Beyond） ![Paper][venue-tip]](https://doi.org/10.1109/tip.2019.2955241) [![Star](https://img.shields.io/github/stars/Li-Chongyi/Water-Net_Code.svg?style=social&label=Star)](https://github.com/Li-Chongyi/Water-Net_Code) <!-- 20 -->

**2020 年以前**

- [**AQUALOC：用于视觉-惯性-压力定位的水下数据集**（AQUALOC: An underwater dataset for visual–inertial–pressure localization） ![Paper][venue-ijrr]](https://doi.org/10.1177/0278364919883346) <!-- 19 -->
- [**Sea-Thru：一种从水下图像中消除水体影响的方法**（Sea-Thru: A Method for Removing Water From Underwater Images） ![Paper][venue-cvpr]](https://doi.org/10.1109/cvpr.2019.00178) <!-- 19 -->
- [**AUV 导航与定位：综述**（AUV Navigation and Localization: A Review） ![Paper][venue-paper]](https://doi.org/10.1109/joe.2013.2278891) <!-- 14 -->
- [**面向水中自主船体检查的先进感知、导航与规划**（Advanced perception, navigation and planning for autonomous in-water ship hull inspection） ![Paper][venue-ijrr]](https://doi.org/10.1177/0278364912461059) <!-- 12 -->
- [**利用 SLAM 信息滤波器对“泰坦尼克号”（RMS Titanic）进行视觉导航**（Visually Navigating the RMS Titanic with SLAM Information Filters） ![Paper][venue-paper]](https://doi.org/10.15607/rss.2005.i.008) <!-- 05 -->

<a name="sec-14-5"></a>

### 14.5. 零售与智能空间

<p align="center">
  <img src="assets/figures/fig-14-5.jpg" width="78%" alt="图 14.5 — 利用多个摄像头进行跨镜跟踪，确定哪位顾客在哪个货架上拿起了商品。">
</p>
<p align="center"><sub><b>图 14.5.</b> 利用多个摄像头进行跨镜跟踪，确定哪位顾客在哪个货架上拿起了商品。</sub></p>

**2023**

- [**MMPTRACK：大规模密集标注的多相机多人跟踪基准**（MMPTRACK: Large-scale Densely Annotated Multi-camera Multiple People Tracking Benchmark） ![Paper][venue-wacv]](https://doi.org/10.1109/wacv56688.2023.00484) <!-- 23 -->

**2020**

- [**使用特征透视变换的多视角检测**（Multiview Detection with Feature Perspective Transformation） ![Paper][venue-eccv]](https://arxiv.org/abs/2007.07247) [![Star](https://img.shields.io/github/stars/hou-yz/MVDet.svg?style=social&label=Star)](https://github.com/hou-yz/MVDet) <!-- 07-20 -->

**2020 年以前**

- [**密集拥挤场景中的精确检测**（Precise Detection in Densely Packed Scenes） ![Paper][venue-cvpr]](https://arxiv.org/abs/1904.00853) [![Star](https://img.shields.io/github/stars/eg4000/SKU110K_CVPR19.svg?style=social&label=Star)](https://github.com/eg4000/SKU110K_CVPR19) <!-- 04-19 -->
- [**WILDTRACK：用于密集场景下自然行为行人检测的多相机高清数据集**（WILDTRACK: A Multi-camera HD Dataset for Dense Unscripted Pedestrian Detection） ![Paper][venue-cvpr]](https://doi.org/10.1109/cvpr.2018.00528) <!-- 18 -->
- [**作为子图同构问题的货架商品识别**（Product Recognition in Store Shelves as a Sub-Graph Isomorphism Problem） ![Paper][venue-paper]](https://doi.org/10.1007/978-3-319-68560-1_61) <!-- 17 -->
- [**可扩展行人重识别：一个基准**（Scalable Person Re-identification: A Benchmark） ![Paper][venue-iccv]](https://doi.org/10.1109/iccv.2015.133) <!-- 15 -->

---

<a name="sec-P5"></a>

# 🔮 第五部分 · 讨论与未来

<p align="center">
  <img src="assets/part5.jpg" width="90%" alt="当物品移出视野时，家用机器人仍在跟踪厨房中的变化。">
</p>
<p align="center"><sub><b>图 V.</b> 当物品移出视野时，家用机器人仍在跟踪厨房中的变化。</sub></p>

<a name="sec-15"></a>

## 15. 基础：空间智能需要什么

[阅读第 15 章](https://spatial-agi.github.io/read/chapter-15/) · [本章参考文献](bib/chapters/15.zh-CN.md) · [本章英文清单](README.md#sec-15)

<a name="sec-15-1"></a>

### 15.1. 空间可观测性与可辨识性

**2026**

- [**VABench：通过视觉示范、主动感知与度量控制测量具身空间智能**（VABench: Measuring Embodied Spatial Intelligence through Visual Demonstrations, Active Perception, and Metric Control） ![Paper][venue-arxiv]](https://arxiv.org/abs/2609.19554) [![Star](https://img.shields.io/github/stars/zhangzhongbo2213/VABench.svg?style=social&label=Star)](https://github.com/zhangzhongbo2213/VABench) <!-- 09-26 -->
- [**空间理论：基础模型能否通过主动探索构建空间信念？**（Theory of Space: Can Foundation Models Construct Spatial Beliefs through Active Exploration?） ![Paper][venue-iclr]](https://arxiv.org/abs/2602.07055) <!-- 02-26 -->

<a name="sec-15-2"></a>

### 15.2. 表征与状态的充分性

**2026**

- [**理解潜在世界模型的局限**（Understanding the limits of latent world models） ![Paper][venue-arxiv]](https://arxiv.org/abs/2610.37588) <!-- 10-26 -->
- [**思维链会削弱多模态 LLM 的视觉空间推理能力**（Chain-of-Thought Degrades Visual Spatial Reasoning Capabilities of Multimodal LLMs） ![Paper][venue-acl]](https://arxiv.org/abs/2604.16060) <!-- 04-26 -->

**2025**

- [**多模态 LLM 空间智能的整体评估**（Holistic Evaluation of Multimodal LLMs on Spatial Intelligence） ![Paper][venue-arxiv]](https://arxiv.org/abs/2508.13142) [![Star](https://img.shields.io/github/stars/EvolvingLMMs-Lab/EASI.svg?style=social&label=Star)](https://github.com/EvolvingLMMs-Lab/EASI) <!-- 08-25 -->

**2023**

- [**语言模型表征空间与时间**（Language Models Represent Space and Time） ![Paper][venue-iclr]](https://arxiv.org/abs/2310.02207) [![Star](https://img.shields.io/github/stars/wesg52/world-models.svg?style=social&label=Star)](https://github.com/wesg52/world-models) <!-- 10-23 -->

<a name="sec-15-3"></a>

### 15.3. 持久世界状态与信念更新

**2026**

- [**WorldProbe：当视频世界模型在长时程空间探索中崩溃时**（WorldProbe: When Video World Models Fall Apart under Long-Horizon Spatial Exploration） ![Paper][venue-arxiv]](https://arxiv.org/abs/2610.39721) <!-- 10-26 -->
- [**是否为同一空间？通过跨视角矛盾评测空间智能**（Same Space or Not: Benchmarking Spatial Intelligence Through Cross-View Contradictions） ![Paper][venue-arxiv]](https://arxiv.org/abs/2610.23959) <!-- 10-26 -->
- [**理解潜在世界模型的局限**（Understanding the limits of latent world models） ![Paper][venue-arxiv]](https://arxiv.org/abs/2610.37588) <!-- 10-26 -->
- [**GROME：将分解式记忆融入视频世界模型**（GROME: GROunding Factorized MEmory into Video World Models） ![Paper][venue-arxiv]](https://arxiv.org/abs/2610.39812) <!-- 10-26 -->
- [**状态世界模型：执行规则，生成像素**（State World Models: Execute the Rules, Generate the Pixels） ![Paper][venue-arxiv]](https://arxiv.org/abs/2610.26811) [![Star](https://img.shields.io/github/stars/Zhangyr2022/StateWorldModel.svg?style=social&label=Star)](https://github.com/Zhangyr2022/StateWorldModel) <!-- 10-26 -->
- [**KilometerVision：VLM 大规模空间智能的新前沿**（KilometerVision: A New Frontier for Large-Scale Spatial Intelligence in VLMs） ![Paper][venue-arxiv]](https://arxiv.org/abs/2609.39588) <!-- 09-26 -->
- [**铭记于心：第一视角视频流中以用户为中心的持续空间智能推理**（Keep It in Mind: User Centric Continual Spatial Intelligence Reasoning in Egocentric Video Streams） ![Paper][venue-icml]](https://arxiv.org/abs/2606.15200) [![Star](https://img.shields.io/github/stars/cocowy1/UCS-Bench.svg?style=social&label=Star)](https://github.com/cocowy1/UCS-Bench) <!-- 06-26 -->
- [**OVO-S-Bench：多模态 LLM 流式空间智能的分层基准**（OVO-S-Bench: A Hierarchical Benchmark for Streaming Spatial Intelligence in Multimodal LLMs） ![Paper][venue-emnlp]](https://arxiv.org/abs/2606.03890) [![Star](https://img.shields.io/github/stars/InternLM/OVO-S-Bench.svg?style=social&label=Star)](https://github.com/InternLM/OVO-S-Bench) <!-- 06-26 -->
- [**空间理论：基础模型能否通过主动探索构建空间信念？**（Theory of Space: Can Foundation Models Construct Spatial Beliefs through Active Exploration?） ![Paper][venue-iclr]](https://arxiv.org/abs/2602.07055) <!-- 02-26 -->

<a name="sec-15-4"></a>

### 15.4. 预测有效性与物理基础

**2026**

- [**视觉-语言-动作还是世界-动作？只需动作模型**（Vision-Language-Action or World-Action? Just Action Models） ![Paper][venue-arxiv]](https://arxiv.org/abs/2610.37219) <!-- 10-26 -->
- [**为哪种策略校准？干预下固定世界模型的共形不确定性**（Calibrated for Which Policy? Conformal Uncertainty for Fixed World Models Under Intervention） ![Paper][venue-arxiv]](https://arxiv.org/abs/2610.35877) [![Star](https://img.shields.io/github/stars/noumenal-ai/conformal-realrobot-lab.svg?style=social&label=Star)](https://github.com/noumenal-ai/conformal-realrobot-lab) <!-- 08-26 -->
- [**图像生成器是通用视觉学习器**（Image Generators are Generalist Vision Learners） ![Paper][venue-arxiv]](https://arxiv.org/abs/2604.20329) <!-- 04-26 -->

**2025**

- [**可扩展的 Real2Sim：利用机器人抓取与放置装置生成具备物理属性的资产**（Scalable Real2Sim: Physics-Aware Asset Generation Via Robotic Pick-and-Place Setups） ![Paper][venue-iros]](https://arxiv.org/abs/2503.00370) [![Star](https://img.shields.io/github/stars/nepfaff/scalable-real2sim.svg?style=social&label=Star)](https://github.com/nepfaff/scalable-real2sim) <!-- 03-25 -->

<a name="sec-15-5"></a>

### 15.5. 情境化与交互式空间智能

**2026**

- [**Rollback：通过在世界模型中回溯经验改进策略**（Rollback: Experience Backtracking in World Models for Policy Improvement） ![Paper][venue-arxiv]](https://arxiv.org/abs/2610.36068) <!-- 10-26 -->
- [**VABench：通过视觉示范、主动感知与度量控制测量具身空间智能**（VABench: Measuring Embodied Spatial Intelligence through Visual Demonstrations, Active Perception, and Metric Control） ![Paper][venue-arxiv]](https://arxiv.org/abs/2609.19554) [![Star](https://img.shields.io/github/stars/zhangzhongbo2213/VABench.svg?style=social&label=Star)](https://github.com/zhangzhongbo2213/VABench) <!-- 09-26 -->
- [**心智世界建模**（Mental World Modeling） ![Paper][venue-arxiv]](https://arxiv.org/abs/2607.27201) [![Star](https://img.shields.io/github/stars/mental-world/Mentis.svg?style=social&label=Star)](https://github.com/mental-world/Mentis) <!-- 07-26 -->
- [**空间理论：基础模型能否通过主动探索构建空间信念？**（Theory of Space: Can Foundation Models Construct Spatial Beliefs through Active Exploration?） ![Paper][venue-iclr]](https://arxiv.org/abs/2602.07055) <!-- 02-26 -->

**2020**

- [**习惯性使用 GPS 会对自行导航时的空间记忆产生负面影响**（Habitual use of GPS negatively impacts spatial memory during self-guided navigation） ![Paper][venue-scientific-reports]](https://doi.org/10.1038/s41598-020-62877-0) <!-- 20 -->

<a name="sec-16"></a>

## 16. 研究空白与未来方向

[阅读第 16 章](https://spatial-agi.github.io/read/chapter-16/) · [本章参考文献](bib/chapters/16.zh-CN.md) · [本章英文清单](README.md#sec-16)

<a name="sec-16-1"></a>

### 16.1. 闭环各环节中的研究空白

- [**是否为同一空间？通过跨视角矛盾评测空间智能**（Same Space or Not: Benchmarking Spatial Intelligence Through Cross-View Contradictions） ![Paper][venue-arxiv]](https://arxiv.org/abs/2610.23959) <!-- 10-26 -->
- [**KilometerVision：VLM 大规模空间智能的新前沿**（KilometerVision: A New Frontier for Large-Scale Spatial Intelligence in VLMs） ![Paper][venue-arxiv]](https://arxiv.org/abs/2609.39588) <!-- 09-26 -->
- [**空间理论：基础模型能否通过主动探索构建空间信念？**（Theory of Space: Can Foundation Models Construct Spatial Beliefs through Active Exploration?） ![Paper][venue-iclr]](https://arxiv.org/abs/2602.07055) <!-- 02-26 -->
- [**理解潜在世界模型的局限**（Understanding the limits of latent world models） ![Paper][venue-arxiv]](https://arxiv.org/abs/2610.37588) <!-- 10-26 -->
- [**视觉-语言-动作还是世界-动作？只需动作模型**（Vision-Language-Action or World-Action? Just Action Models） ![Paper][venue-arxiv]](https://arxiv.org/abs/2610.37219) <!-- 10-26 -->
- [**VABench：通过视觉示范、主动感知与度量控制测量具身空间智能**（VABench: Measuring Embodied Spatial Intelligence through Visual Demonstrations, Active Perception, and Metric Control） ![Paper][venue-arxiv]](https://arxiv.org/abs/2609.19554) [![Star](https://img.shields.io/github/stars/zhangzhongbo2213/VABench.svg?style=social&label=Star)](https://github.com/zhangzhongbo2213/VABench) <!-- 09-26 -->

<a name="sec-16-2"></a>

### 16.2. 基准评测中的空白

- [**空间理论：基础模型能否通过主动探索构建空间信念？**（Theory of Space: Can Foundation Models Construct Spatial Beliefs through Active Exploration?） ![Paper][venue-iclr]](https://arxiv.org/abs/2602.07055) <!-- 02-26 -->
- [**OVO-S-Bench：多模态 LLM 流式空间智能的分层基准**（OVO-S-Bench: A Hierarchical Benchmark for Streaming Spatial Intelligence in Multimodal LLMs） ![Paper][venue-emnlp]](https://arxiv.org/abs/2606.03890) [![Star](https://img.shields.io/github/stars/InternLM/OVO-S-Bench.svg?style=social&label=Star)](https://github.com/InternLM/OVO-S-Bench) <!-- 06-26 -->
- [**WorldProbe：当视频世界模型在长时程空间探索中崩溃时**（WorldProbe: When Video World Models Fall Apart under Long-Horizon Spatial Exploration） ![Paper][venue-arxiv]](https://arxiv.org/abs/2610.39721) <!-- 10-26 -->

<a name="sec-16-3"></a>

### 16.3. 部署瓶颈

- [**GeoThinker-F：面向快速空间智能的内生预测世界表征**（GeoThinker-F: Endogenous Predictive World Representations for Fast Spatial Intelligence） ![Paper][venue-arxiv]](https://arxiv.org/abs/2610.20592) <!-- 10-26 -->
- [**PASA-KV：攻击世界动作模型中面向动作的视觉路径**（PASA-KV: Attacking Action-Facing Visual Routes in World Action Models） ![Paper][venue-arxiv]](https://arxiv.org/abs/2610.39816) <!-- 10-26 -->

<a name="sec-16-4"></a>

### 16.4. 未来方向

- [**GROME：将分解式记忆融入视频世界模型**（GROME: GROunding Factorized MEmory into Video World Models） ![Paper][venue-arxiv]](https://arxiv.org/abs/2610.39812) <!-- 10-26 -->
- [**空间理论：基础模型能否通过主动探索构建空间信念？**（Theory of Space: Can Foundation Models Construct Spatial Beliefs through Active Exploration?） ![Paper][venue-iclr]](https://arxiv.org/abs/2602.07055) <!-- 02-26 -->
- [**代数世界模型：从探索到证明**（Algebraic World Model: From Exploration to Proofs） ![Paper][venue-arxiv]](https://arxiv.org/abs/2610.40503) <!-- 10-26 -->
- [**为哪种策略校准？干预下固定世界模型的共形不确定性**（Calibrated for Which Policy? Conformal Uncertainty for Fixed World Models Under Intervention） ![Paper][venue-arxiv]](https://arxiv.org/abs/2610.35877) [![Star](https://img.shields.io/github/stars/noumenal-ai/conformal-realrobot-lab.svg?style=social&label=Star)](https://github.com/noumenal-ai/conformal-realrobot-lab) <!-- 08-26 -->
- [**理解潜在世界模型的局限**（Understanding the limits of latent world models） ![Paper][venue-arxiv]](https://arxiv.org/abs/2610.37588) <!-- 10-26 -->
- [**CoCoSI：面向空间智能的协同认知地图构建**（CoCoSI: Collaborative Cognitive Map Construction for Spatial Intelligence） ![Paper][venue-arxiv]](https://arxiv.org/abs/2606.10401) <!-- 06-26 -->

<a name="sec-links"></a>

# 🚀 实用链接

[手册](https://spatial-agi.github.io/) · [文献浏览器](https://spatial-agi.github.io/explore/literature/) · [BibTeX](bib/refs.bib)

### 综述与延伸阅读

**第一部分 · 引言与背景**

- [大语言模型驱动的跨尺度空间智能综述：具身智能体、智慧城市与地球科学的进展（A Survey of Large Language Model-Powered Spatial Intelligence Across Scales: Advances in Embodied Agents, Smart Cities, and Earth Science）](https://arxiv.org/abs/2504.09848) <!-- 04-25 -->
- [3D 与 4D 世界建模综述（3D and 4D World Modeling: A Survey）](https://arxiv.org/abs/2509.07996) <!-- 09-25 -->
- [人类认知能力：因素分析研究综述（Human Cognitive Abilities: A Survey of Factor-Analytic Studies）](https://doi.org/10.1017/cbo9780511571312) <!-- 93 -->

**第二部分 · 空间感知表征：构成空间的基本单元**

- [基于 Transformer 的视觉分割综述（Transformer-Based Visual Segmentation: A Survey）](https://arxiv.org/abs/2304.09854) <!-- 04-23 -->
- [基于深度学习的人体姿态估计综述（Deep Learning-based Human Pose Estimation: A Survey）](https://arxiv.org/abs/2012.13392) [![Star](https://img.shields.io/github/stars/zczcwh/DL-HPE.svg?style=social&label=Star)](https://github.com/zczcwh/DL-HPE) <!-- 12-20 -->
- [锁相式飞行时间（ToF）相机综述（Lock-in Time-of-Flight (ToF) Cameras: A Survey）](https://doi.org/10.1109/jsen.2010.2101060) <!-- 11 -->
- [面向移动机器人导航的视觉综述（Vision for Mobile Robot Navigation: A Survey）](https://doi.org/10.1109/34.982903) <!-- 02 -->
- [机器人抓取与接触：综述（Robotic Grasping and Contact: A Review）](https://doi.org/10.1109/ROBOT.2000.844081) <!-- 00 -->

**第三部分 · 空间智能：从感知到生成**

- [基于 NeRF 与 3DGS 的 3D 编辑综述（A survey on 3D editing based on NeRF and 3DGS）](https://doi.org/10.1007/s11704-025-41176-9) <!-- 26 -->
- [面向 2D 与 3D 人体姿态估计的深度学习综述（A survey on deep learning for 2D and 3D human pose estimation）](https://doi.org/10.1007/s10462-025-11430-4) <!-- 26 -->
- [生成式 3D 外观设计：人工智能生成、分割与编辑综述（Generative 3D appearance design: A survey of generation, segmentation and editing by artificial intelligence）](https://doi.org/10.1093/jcde/qwaf128) <!-- 26 -->
- [面向具身智能的世界模型综合综述（A Comprehensive Survey on World Models for Embodied AI）](https://arxiv.org/abs/2510.16732) <!-- 10-25 -->
- [单目 3D 人体姿态估计研究现状综述：方法、基准与挑战（A Survey of the State of the Art in Monocular 3D Human Pose Estimation: Methods, Benchmarks, and Challenges）](https://doi.org/10.3390/s25082409) <!-- 25 -->
- [前馈式 3D 重建与视角合成进展综述（Advances in Feed-Forward 3D Reconstruction and View Synthesis: A Survey）](https://arxiv.org/abs/2507.14501) <!-- 07-25 -->
- [从 2D 到 3D 认知：通用世界模型概述（From 2D to 3D Cognition: A Brief Survey of General World Models）](https://arxiv.org/abs/2506.20134) <!-- 06-25 -->
- [纯视觉-语言-动作（VLA）模型综合综述（Pure Vision Language Action (VLA) Models: A Comprehensive Survey）](https://arxiv.org/abs/2509.19012) <!-- 09-25 -->
- [基于深度学习的人体姿态估计研究所报告的挑战：系统综述（Reported Challenges in Deep Learning-Based Human Pose Estimation: A Systematic Review）](https://doi.org/10.1109/ACCESS.2025.3567337) <!-- 25 -->
- [基于优化的任务与运动规划综述：从经典方法到学习方法（A Survey of Optimization-based Task and Motion Planning: From Classical To Learning Approaches）](https://arxiv.org/abs/2404.02817) <!-- 04-24 -->
- [大语言模型提示工程系统综述：技术与应用（A Systematic Survey of Prompt Engineering in Large Language Models: Techniques and Applications）](https://arxiv.org/abs/2402.07927) <!-- 02-24 -->
- [基于事件的立体深度估计综述（Event-Based Stereo Depth Estimation: A Survey）](https://arxiv.org/abs/2409.17680) [![Star](https://img.shields.io/github/stars/tub-rip/EventStereoSurvey.svg?style=social&label=Star)](https://github.com/tub-rip/EventStereoSurvey) <!-- 09-24 -->
- [理解世界还是预测未来？世界模型综合综述（Understanding World or Predicting Future? A Comprehensive Survey of World Models）](https://arxiv.org/abs/2411.14499) [![Star](https://img.shields.io/github/stars/tsinghua-fib-lab/World-Model.svg?style=social&label=Star)](https://github.com/tsinghua-fib-lab/World-Model) <!-- 11-24 -->
- [场景图综合综述：生成与应用（A Comprehensive Survey of Scene Graphs: Generation and Application）](https://doi.org/10.1109/TPAMI.2021.3137605) <!-- 23 -->
- [开放词汇检测与分割综述：过去、现在与未来（A Survey on Open-Vocabulary Detection and Segmentation: Past, Present, and Future）](https://arxiv.org/abs/2307.09220) <!-- 07-23 -->
- [基于事件的同步定位与建图（SLAM）：综合综述（Event-based Simultaneous Localization and Mapping: A Comprehensive Survey）](https://arxiv.org/abs/2304.09793) [![Star](https://img.shields.io/github/stars/kun150kun/ESLAM-survey.svg?style=social&label=Star)](https://github.com/kun150kun/ESLAM-survey) <!-- 04-23 -->
- [迈向开放词汇学习：综述（Towards Open Vocabulary Learning: A Survey）](https://arxiv.org/abs/2306.15880) <!-- 06-23 -->
- [场景图生成：综合综述（Scene Graph Generation: A comprehensive survey）](https://arxiv.org/abs/2201.00443) <!-- 01-22 -->
- [面向场景分类的深度学习综述（Deep Learning for Scene Classification: A Survey）](https://arxiv.org/abs/2101.10531) <!-- 01-21 -->
- [快速面部关键点检测及其应用综述（Fast Facial Landmark Detection and Applications: A Survey）](https://arxiv.org/abs/2101.10808) <!-- 01-21 -->
- [DCASE 2019 中声事件定位与检测的概述和评估（Overview and Evaluation of Sound Event Localization and Detection in DCASE 2019）](https://arxiv.org/abs/2009.02792) <!-- 09-20 -->
- [目标检测 20 年：综述（Object Detection in 20 Years: A Survey）](https://arxiv.org/abs/1905.05055) <!-- 05-19 -->
- [视频监控中目标跟踪的图像处理技术综述（Image processing techniques for object tracking in video surveillance- A survey）](https://doi.org/10.1109/pervasive.2015.7087180) <!-- 15 -->
- [多视角立体视觉教程（Multi-View Stereo: A Tutorial）](https://doi.org/10.1561/0600000052) <!-- 15 -->
- [视觉跟踪：实验性综述（Visual Tracking: An Experimental Survey）](https://doi.org/10.1109/TPAMI.2013.230) <!-- 14 -->
- [机器人覆盖路径规划综述（A survey on coverage path planning for robotics）](https://doi.org/10.1016/j.robot.2013.09.004) <!-- 13 -->
- [增强现实综述（A Survey of Augmented Reality）](https://doi.org/10.1162/pres.1997.6.4.355) <!-- 97 -->
- [计算机视觉中的传感器规划综述（A survey of sensor planning in computer vision）](https://doi.org/10.1109/70.345940) <!-- 95 -->
- [大型凸二次规划的迭代方法综述（Iterative Methods for Large Convex Quadratic Programs: A Survey）](https://doi.org/10.1137/0325023) <!-- 87 -->

**第四部分 · 应用**

- [智能电影摄影：面向电影制作的 AI 研究综述（Intelligent Cinematography: a review of AI research for cinematographic production）](https://doi.org/10.1007/s10462-024-11089-3) <!-- 25 -->
- [基于 UAV 的行人重识别：UAV 数据集、方法与挑战综述（UAV-based person re-identification: A survey of UAV datasets, approaches, and challenges）](https://doi.org/10.1016/j.cviu.2024.104261) <!-- 25 -->
- [GeoAI 综合评述：进展、挑战与展望（A comprehensive GeoAI review: Progress, Challenges and Outlooks）](https://arxiv.org/abs/2412.11643) <!-- 12-24 -->
- [通过终身学习提升自主性：自主智能系统综述（Advancing autonomy through lifelong learning: a survey of autonomous intelligent systems）](https://doi.org/10.3389/fnbot.2024.1385778) <!-- 24 -->
- [面向健康的数字孪生：范围综述（Digital twins for health: a scoping review）](https://doi.org/10.1038/s41746-024-01073-0) <!-- 24 -->
- [不利天气下自动驾驶车辆中的目标检测：传统方法与深度学习方法综述（Object Detection in Autonomous Vehicles under Adverse Weather: A Review of Traditional and Deep Learning Approaches）](https://doi.org/10.3390/a17030103) <!-- 24 -->
- [基于 UAV 的包裹配送导航方法综述（Review of Navigation Methods for UAV-Based Parcel Delivery）](https://doi.org/10.1109/TASE.2022.3232025) <!-- 23 -->
- [数字孪生综述：架构、使能技术、安全与隐私及未来展望（A Survey on Digital Twins: Architecture, Enabling Technologies, Security and Privacy, and Future Prospects）](https://arxiv.org/abs/2301.13350) <!-- 01-23 -->
- [不利天气条件下自动驾驶车辆的感知与传感综述（Perception and sensing for autonomous vehicles under adverse weather conditions: A survey）](https://doi.org/10.1016/j.isprsjprs.2022.12.021) <!-- 23 -->
- [面向医学图像分类的自监督学习：系统综述与实施指南（Self-supervised learning for medical image classification: a systematic review and implementation guidelines）](https://doi.org/10.1038/s41746-023-00811-0) <!-- 23 -->
- [自动驾驶中概率目标检测的综述与比较研究（A Review and Comparative Study on Probabilistic Object Detection in Autonomous Driving）](https://arxiv.org/abs/2011.10671) [![Star](https://img.shields.io/github/stars/asharakeh/pod_compare.svg?style=social&label=Star)](https://github.com/asharakeh/pod_compare) <!-- 11-20 -->
- [逆散射问题的深度学习方法综述（特邀综述）（A REVIEW OF DEEP LEARNING APPROACHES FOR INVERSE SCATTERING PROBLEMS (INVITED REVIEW)）](https://doi.org/10.2528/pier20030705) <!-- 20 -->
- [精准灌溉监测与先进控制策略综述（A review on monitoring and advanced control strategies for precision irrigation）](https://doi.org/10.1016/j.compag.2020.105441) <!-- 20 -->
- [雨天条件下自动驾驶车辆的目标检测：最新技术与新兴技术综述（Object Detection Under Rainy Conditions for Autonomous Vehicles: A Review of State-of-the-Art and Emerging Techniques）](https://arxiv.org/abs/2006.16471) <!-- 06-20 -->
- [自动驾驶综述：常见实践与新兴技术（A Survey of Autonomous Driving: Common Practices and Emerging Technologies）](https://arxiv.org/abs/1906.05113) <!-- 06-19 -->
- [制造业中的数字孪生：分类文献综述与分类体系（Digital Twin in manufacturing: A categorical literature review and classification）](https://doi.org/10.1016/j.ifacol.2018.08.474) <!-- 18 -->
- [面向指尖与手部的可穿戴触觉系统：分类体系、综述与展望（Wearable Haptic Systems for the Fingertip and the Hand: Taxonomy, Review, and Perspectives）](https://doi.org/10.1109/TOH.2017.2689006) <!-- 17 -->
- [计算伦理：以计算为主题的文献综述（The Ethics of Computing: A Survey of the Computing-Oriented Literature）](https://doi.org/10.1145/2871196) <!-- 16 -->
- [AUV 导航与定位：综述（AUV Navigation and Localization: A Review）](https://doi.org/10.1109/joe.2013.2278891) <!-- 14 -->
- [利用无人机开展大象航空调查（Unmanned Aerial Survey of Elephants）](https://doi.org/10.1371/journal.pone.0054700) <!-- 13 -->
- [可穿戴传感器与系统及其康复应用综述（A review of wearable sensors and systems with application in rehabilitation）](https://doi.org/10.1186/1743-0003-9-21) <!-- 12 -->
- [3D 医学图像分割的统计形状模型综述（Statistical shape models for 3D medical image segmentation: A review）](https://doi.org/10.1016/j.media.2009.05.004) <!-- 09 -->
- [智能轮椅：文献综述（Smart wheelchairs: A literature review）](https://doi.org/10.1682/jrrd.2004.08.0101) <!-- 05 -->
- [GLONASS 系统概述（The GLONASS System – An Overview）](https://doi.org/10.1017/s0373463300010675) <!-- 92 -->

---

<a name="sec-citation"></a>

# ❤️ 引用

如果你在工作中使用了本手册或这份清单，请引用本书。

```bibtex
@book{wu2026spatial,
  title     = {Spatial Intelligence: Foundations, Architectures, Methodologies,
               Applications and Challenges},
  author    = {Wu, Shengqiong and Zhao, Yu and Ju, Tianjie and Xu, Jundong and
               Li, Bobo and Yang, Jingkang and Tian, Shulin and Zhang, Daoan and
               Zhao, Yanguang and Ju, Xuan and Zhao, Haoyu and Zhou, Yuchen and
               Li, Xiangtai and Zheng, Zhedong and Hsu, Joy and Kong, Xin and
               Li, Ruining and Zhang, Cheng and Li, Chengzu and Duan, Jiafei and
               Zhou, Yu and Li, Kenneth and Zheng, Chuanxia and Cui, Lei and
               Wei, Furu and Ricci, Elisa and Peng, Nanyun and Liang, Paul Pu and
               Liu, Ziwei and Ji, Heng and Feiner, Steven K. and
               Chang, Kai-Wei and Cai, Jianfei and Lee, Yong Jae and
               Luo, Jiebo and Sebe, Nicu and Yang, Ming-Hsuan and Fei, Hao},
  year      = {2026},
  eprint    = {2612.31362},
  archivePrefix = {arXiv},
  url       = {https://arxiv.org/abs/2612.31362}
}
```

[venue-3dv]: https://img.shields.io/badge/3DV-4169E1
[venue-aaai]: https://img.shields.io/badge/AAAI-c71585
[venue-aamas]: https://img.shields.io/badge/AAMAS-c71585
[venue-acl]: https://img.shields.io/badge/ACL-191970
[venue-acmmm]: https://img.shields.io/badge/ACMMM-FFD700
[venue-aerospace]: https://img.shields.io/badge/Aerospace-808080
[venue-aij]: https://img.shields.io/badge/AIJ-808080
[venue-annals-of-gis]: https://img.shields.io/badge/Annals%20of%20GIS-2E8B57
[venue-annual-review-cras]: https://img.shields.io/badge/Annual%20Review%20CRAS-6B8E23
[venue-applied-sciences]: https://img.shields.io/badge/Applied%20Sciences-808080
[venue-artificial-intelligence]: https://img.shields.io/badge/Artificial%20Intelligence-808080
[venue-arxiv]: https://img.shields.io/badge/arXiv-b22222
[venue-autcon]: https://img.shields.io/badge/AutCon-808080
[venue-autonomous-robots]: https://img.shields.io/badge/Autonomous%20Robots-6B8E23
[venue-biomimetics]: https://img.shields.io/badge/Biomimetics-808080
[venue-bmvc]: https://img.shields.io/badge/BMVC-708090
[venue-book]: https://img.shields.io/badge/Book-808080
[venue-cacm]: https://img.shields.io/badge/CACM-808080
[venue-cade]: https://img.shields.io/badge/CADE-2F4F4F
[venue-caws]: https://img.shields.io/badge/CAWS-2F4F4F
[venue-chemosphere]: https://img.shields.io/badge/Chemosphere-808080
[venue-cl]: https://img.shields.io/badge/CL-191970
[venue-cognition-%26-emotion]: https://img.shields.io/badge/Cognition%20%26%20Emotion-808080
[venue-conll]: https://img.shields.io/badge/CoNLL-191970
[venue-corl]: https://img.shields.io/badge/CoRL-4682B4
[venue-cvpr]: https://img.shields.io/badge/CVPR-8A2BE2
[venue-cvprw]: https://img.shields.io/badge/CVPRW-8A2BE2
[venue-eaai]: https://img.shields.io/badge/EAAI-808080
[venue-eccv]: https://img.shields.io/badge/ECCV-1e90ff
[venue-eccvw]: https://img.shields.io/badge/ECCVW-1e90ff
[venue-ecol-informatics]: https://img.shields.io/badge/Ecol%20Informatics-808080
[venue-ecological-indicators]: https://img.shields.io/badge/Ecological%20Indicators-808080
[venue-emnlp]: https://img.shields.io/badge/EMNLP-191970
[venue-gcpr]: https://img.shields.io/badge/GCPR-708090
[venue-google-deepmind]: https://img.shields.io/badge/Google%20DeepMind-808080
[venue-graph-model]: https://img.shields.io/badge/Graph%20Model-808080
[venue-heliyon]: https://img.shields.io/badge/Heliyon-808080
[venue-icaps]: https://img.shields.io/badge/ICAPS-c71585
[venue-icassp]: https://img.shields.io/badge/ICASSP-FFC0CB
[venue-iccv]: https://img.shields.io/badge/ICCV-00CED1
[venue-iccvw]: https://img.shields.io/badge/ICCVW-00CED1
[venue-iclr]: https://img.shields.io/badge/ICLR-355C7D
[venue-icme]: https://img.shields.io/badge/ICME-808080
[venue-icml]: https://img.shields.io/badge/ICML-FF7F50
[venue-icpr]: https://img.shields.io/badge/ICPR-708090
[venue-icra]: https://img.shields.io/badge/ICRA-3CB371
[venue-ieee-access]: https://img.shields.io/badge/IEEE%20Access-708090
[venue-ieee-commun-mag]: https://img.shields.io/badge/IEEE%20Commun%20Mag-808080
[venue-ieee-trans-syst-sci-cybern]: https://img.shields.io/badge/IEEE%20Trans%20Syst%20Sci%20Cybern-808080
[venue-ijcai]: https://img.shields.io/badge/IJCAI-228b22
[venue-ijcv]: https://img.shields.io/badge/IJCV-9370DB
[venue-ijgis]: https://img.shields.io/badge/IJGIS-2E8B57
[venue-ijrr]: https://img.shields.io/badge/IJRR-6B8E23
[venue-inf-softw-technol]: https://img.shields.io/badge/Inf%20Softw%20Technol-808080
[venue-int-j-man-mach-stud]: https://img.shields.io/badge/Int%20J%20Man%20Mach%20Stud-808080
[venue-internet-things]: https://img.shields.io/badge/Internet%20Things-808080
[venue-interspeech]: https://img.shields.io/badge/Interspeech-FFC0CB
[venue-iros]: https://img.shields.io/badge/IROS-20B2AA
[venue-ismar]: https://img.shields.io/badge/ISMAR-9932CC
[venue-isprs-jprs]: https://img.shields.io/badge/ISPRS%20JPRS-2E8B57
[venue-its-magazine]: https://img.shields.io/badge/ITS%20Magazine-6B8E23
[venue-j-aerosp-inf-syst]: https://img.shields.io/badge/J%20Aerosp%20Inf%20Syst-808080
[venue-j-comput-phys]: https://img.shields.io/badge/J%20Comput%20Phys-808080
[venue-jag]: https://img.shields.io/badge/JAG-2E8B57
[venue-jfr]: https://img.shields.io/badge/JFR-6B8E23
[venue-jmlr]: https://img.shields.io/badge/JMLR-FF7F50
[venue-journal-of-hydrology]: https://img.shields.io/badge/Journal%20of%20Hydrology-808080
[venue-jstars]: https://img.shields.io/badge/JSTARS-2E8B57
[venue-kbs]: https://img.shields.io/badge/KBS-808080
[venue-machine-learning]: https://img.shields.io/badge/Machine%20Learning-808080
[venue-media]: https://img.shields.io/badge/MedIA-B22222
[venue-miccai]: https://img.shields.io/badge/MICCAI-B22222
[venue-multimodal-technol-interact]: https://img.shields.io/badge/Multimodal%20Technol%20Interact-808080
[venue-naacl]: https://img.shields.io/badge/NAACL-191970
[venue-nature]: https://img.shields.io/badge/Nature-2F4F4F
[venue-nature-computational-science]: https://img.shields.io/badge/Nature%20Computational%20Science-2F4F4F
[venue-nature-electronics]: https://img.shields.io/badge/Nature%20Electronics-808080
[venue-nature-methods]: https://img.shields.io/badge/Nature%20Methods-2F4F4F
[venue-neural-networks]: https://img.shields.io/badge/Neural%20Networks-808080
[venue-neurips]: https://img.shields.io/badge/NeurIPS-CD5C5C
[venue-neurocomputing]: https://img.shields.io/badge/Neurocomputing-808080
[venue-numerische-mathematik]: https://img.shields.io/badge/Numerische%20Mathematik-808080
[venue-openai]: https://img.shields.io/badge/OpenAI-808080
[venue-optical-engineering]: https://img.shields.io/badge/Optical%20Engineering-808080
[venue-paper]: https://img.shields.io/badge/Paper-808080
[venue-pattern-recognition]: https://img.shields.io/badge/Pattern%20Recognition-483D8B
[venue-plos-comp.-biol.]: https://img.shields.io/badge/PLOS%20Comp.%20Biol.-B22222
[venue-plos-one]: https://img.shields.io/badge/PLOS%20ONE-808080
[venue-proc.-ieee]: https://img.shields.io/badge/Proc.%20IEEE-808080
[venue-project]: https://img.shields.io/badge/Project-808080
[venue-ra--l]: https://img.shields.io/badge/RA--L-5F9EA0
[venue-remote-sensing]: https://img.shields.io/badge/Remote%20Sensing-2E8B57
[venue-rss]: https://img.shields.io/badge/RSS-2E8B57
[venue-science]: https://img.shields.io/badge/Science-2F4F4F
[venue-science-robotics]: https://img.shields.io/badge/Science%20Robotics-2F4F4F
[venue-scientific-data]: https://img.shields.io/badge/Scientific%20Data-808080
[venue-scientific-reports]: https://img.shields.io/badge/Scientific%20Reports-808080
[venue-scis]: https://img.shields.io/badge/SCIS-808080
[venue-sdm]: https://img.shields.io/badge/SDM-2F4F4F
[venue-sgp]: https://img.shields.io/badge/SGP-DAA520
[venue-siam-j-optim]: https://img.shields.io/badge/SIAM%20J%20Optim-808080
[venue-siggraph]: https://img.shields.io/badge/SIGGRAPH-DAA520
[venue-siggraph-asia]: https://img.shields.io/badge/SIGGRAPH%20Asia-DAA520
[venue-smc]: https://img.shields.io/badge/SMC-2F4F4F
[venue-socs]: https://img.shields.io/badge/SoCS-c71585
[venue-t--ase]: https://img.shields.io/badge/T--ASE-6B8E23
[venue-t--its]: https://img.shields.io/badge/T--ITS-6B8E23
[venue-t--iv]: https://img.shields.io/badge/T--IV-6B8E23
[venue-t--ro]: https://img.shields.io/badge/T--RO-556B2F
[venue-tacas]: https://img.shields.io/badge/TACAS-2F4F4F
[venue-tacl]: https://img.shields.io/badge/TACL-191970
[venue-taes]: https://img.shields.io/badge/TAES-808080
[venue-tcsvt]: https://img.shields.io/badge/TCSVT-483D8B
[venue-tgrs]: https://img.shields.io/badge/TGRS-2E8B57
[venue-tim]: https://img.shields.io/badge/TIM-808080
[venue-tip]: https://img.shields.io/badge/TIP-483D8B
[venue-tmi]: https://img.shields.io/badge/TMI-B22222
[venue-tmlr]: https://img.shields.io/badge/TMLR-FFA07A
[venue-tog]: https://img.shields.io/badge/TOG-DAA520
[venue-tpami]: https://img.shields.io/badge/TPAMI-BC8F8F
[venue-tvcg]: https://img.shields.io/badge/TVCG-DAA520
[venue-uist]: https://img.shields.io/badge/UIST-9932CC
[venue-vrih]: https://img.shields.io/badge/VRIH-808080
[venue-wacv]: https://img.shields.io/badge/WACV-6a5acd
[venue-wafr]: https://img.shields.io/badge/WAFR-6B8E23
[venue-wea]: https://img.shields.io/badge/WEA-2F4F4F
[venue-world-labs]: https://img.shields.io/badge/World%20Labs-808080
[venue-www]: https://img.shields.io/badge/WWW-808080
