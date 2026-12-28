<h2 align="center">空间智能：基础、架构、方法论、<br>应用与挑战</h2>
<div align="center">

[![arXiv](https://img.shields.io/badge/arXiv-2612.31362-b31b1b?style=plastic&logo=arxiv)](https://arxiv.org/abs/2612.31362)
[![手册网站](https://img.shields.io/badge/Web%20Page-Handbook-1f6feb?style=plastic&logo=googlechrome&logoColor=white)](https://spatial-agi.github.io/)
[![问题反馈](https://img.shields.io/badge/Maintenance-FF9800?style=plastic&logo=maintenance&logoColor=white)](https://github.com/spatial-agi/awesome-spatial-intelligence/issues)
[![欢迎贡献](https://img.shields.io/badge/PRs-Welcome-brightgreen?style=plastic&logo=github)](CONTRIBUTING.zh-CN.md)

</div>

<p align="center"><a href="https://github.com/spatial-agi/awesome-spatial-intelligence#readme">English</a> · <b>简体中文</b></p>

<p align="center">
  <img src="assets/cover.jpg" width="72%" alt="《空间智能手册》五个部分的结构图">
</p>

# 🎇 引言

这是[《空间智能手册》](https://spatial-agi.github.io/)的阅读清单，按章节和主题编排。中文清单按章展示，论文译名旁保留英文原题，方便检索和引用。

---

### 最新动态

> **2026-12-14** · 更新了章节目录、插图、空间推理评测基准和手册引用信息。
>
> **2026-11-12** · 发布首版阅读清单。

---

<a name="chapters"></a>

# 📕 目录

[引言与背景](#sec-P1) · [空间表征](#sec-P2) · [感知、推理与生成](#sec-P3) · [应用](#sec-P4) · [讨论与未来](#sec-P5) · [实用链接](#sec-links) · [引用](#sec-citation)

<details>
<summary>展开完整目录，直达各小节</summary>

- [🏛 第一部分 · 引言与背景](#sec-P1)
  - [1. 空间智能：一种新兴的 AI 范式](zh-CN/01.md#sec-1)
    - [1.1. 为什么是空间智能？为什么是现在？](zh-CN/01.md#sec-1-1)
    - [1.2. 历史演进与里程碑](zh-CN/01.md#sec-1-2)
      - [1.2.1. 时代 1：符号与认知空间计算（20 世纪 50 年代至 80 年代）](zh-CN/01.md#sec-1-2-1)
      - [1.2.2. 时代 2：几何与概率空间建模（20 世纪 80 年代至 2012 年）](zh-CN/01.md#sec-1-2-2)
      - [1.2.3. 时代 3：基于学习的空间建模（2012–2019）](zh-CN/01.md#sec-1-2-3)
      - [1.2.4. 时代 4：大型基础模型空间建模（2019–2023）](zh-CN/01.md#sec-1-2-4)
      - [1.2.5. 时代 5：以世界为中心的空间智能（2023 年至今）](zh-CN/01.md#sec-1-2-5)
  - [2. 重新审视空间智能的定义](zh-CN/02.md#sec-2)
    - [2.1. 空间智能全景](zh-CN/02.md#sec-2-1)
    - [2.2. 界定空间智能框架](zh-CN/02.md#sec-2-2)
  - [3. 本手册的范围与结构](bib/chapters/03.zh-CN.md)
- [🧱 第二部分 · 空间感知表征：如何描述空间](#sec-P2)
  - [4. 单模态空间表征](zh-CN/04.md#sec-4)
    - [4.1. 2D](zh-CN/04.md#sec-4-1)
    - [4.2. 3D](zh-CN/04.md#sec-4-2)
      - [4.2.1–4.2.4. RGB-D 图像、体素网格、点云与多边形网格](zh-CN/04.md#sec-4-2-1)
      - [4.2.5–4.2.8. 隐式表征、神经辐射场、3D 高斯溅射与混合方法](zh-CN/04.md#sec-4-2-5)
    - [4.3. 4D](zh-CN/04.md#sec-4-3)
    - [4.4. 语言](zh-CN/04.md#sec-4-4)
    - [4.5. 音频](zh-CN/04.md#sec-4-5)
    - [4.6. 领域特定表征](zh-CN/04.md#sec-4-6)
  - [5. 跨模态空间表征](zh-CN/05.md#sec-5)
    - [5.1. 概述](zh-CN/05.md#sec-5-1)
    - [5.2. 2D-文本](zh-CN/05.md#sec-5-2)
    - [5.3. 3D-文本](zh-CN/05.md#sec-5-3)
    - [5.4. 音频-文本](zh-CN/05.md#sec-5-4)
    - [5.5. 视觉-视觉](zh-CN/05.md#sec-5-5)
- [🧠 第三部分 · 空间智能：从感知到生成](#sec-P3)
  - [6. 空间感知](zh-CN/06.md#sec-6)
    - [6.1. 空间实体识别](zh-CN/06.md#sec-6-1)
      - [6.1.1. 目标检测](zh-CN/06.md#sec-6-1-1)
      - [6.1.2. 分割](zh-CN/06.md#sec-6-1-2)
      - [6.1.3. 关键点与地标检测](zh-CN/06.md#sec-6-1-3)
      - [6.1.4. 场景分类](zh-CN/06.md#sec-6-1-4)
    - [6.2. 空间定位与位置估计](zh-CN/06.md#sec-6-2)
      - [6.2.1. 深度估计](zh-CN/06.md#sec-6-2-1)
      - [6.2.2. 表面法线估计](zh-CN/06.md#sec-6-2-2)
      - [6.2.3. 高度与距离估计](zh-CN/06.md#sec-6-2-3)
      - [6.2.4. 视觉里程计与相机位姿估计](zh-CN/06.md#sec-6-2-4)
      - [6.2.5. 位姿估计](zh-CN/06.md#sec-6-2-5)
    - [6.3. 空间结构构建](zh-CN/06.md#sec-6-3)
      - [6.3.1. 空间关系抽取](zh-CN/06.md#sec-6-3-1)
      - [6.3.2. 场景图生成](zh-CN/06.md#sec-6-3-2)
      - [6.3.3. 布局估计与房间解析](zh-CN/06.md#sec-6-3-3)
      - [6.3.4. 动作检测](zh-CN/06.md#sec-6-3-4)
      - [6.3.5. 建图与 SLAM](zh-CN/06.md#sec-6-3-5)
    - [6.4. 时空感知](zh-CN/06.md#sec-6-4)
      - [6.4.1. 场景流估计](zh-CN/06.md#sec-6-4-1)
      - [6.4.2. 目标跟踪](zh-CN/06.md#sec-6-4-2)
      - [6.4.3. 时序定位](zh-CN/06.md#sec-6-4-3)
    - [6.5. 多模态空间感知](zh-CN/06.md#sec-6-5)
      - [6.5.1. 音视频空间定位](zh-CN/06.md#sec-6-5-1)
      - [6.5.2. 视觉语言定位](zh-CN/06.md#sec-6-5-2)
  - [7. 空间推理](zh-CN/07.md#sec-7)
    - [7.1. 基于规则的符号空间推理](zh-CN/07.md#sec-7-1)
      - [7.1.1. 几何与代数推理](zh-CN/07.md#sec-7-1-1)
      - [7.1.2. 物理推理](zh-CN/07.md#sec-7-1-2)
      - [7.1.3. 拓扑与基于图的推理](zh-CN/07.md#sec-7-1-3)
      - [7.1.4. 基于约束的空间求解](zh-CN/07.md#sec-7-1-4)
      - [7.1.5. 基于规则与程序化的推理](zh-CN/07.md#sec-7-1-5)
      - [7.1.6. 因果推理](zh-CN/07.md#sec-7-1-6)
    - [7.2. 基于学习的空间推理](zh-CN/07.md#sec-7-2)
      - [7.2.1. 隐式神经空间推理](zh-CN/07.md#sec-7-2-1)
      - [7.2.2. 显式结构化神经推理](zh-CN/07.md#sec-7-2-2)
      - [7.2.3. 几何感知的神经空间推理](zh-CN/07.md#sec-7-2-3)
      - [7.2.4. 面向空间推理的可微优化层](zh-CN/07.md#sec-7-2-4)
      - [7.2.5. 具有空间归纳偏置的强化学习](zh-CN/07.md#sec-7-2-5)
      - [7.2.6. 多智能体空间推理](zh-CN/07.md#sec-7-2-6)
    - [7.3. 基础模型驱动的空间推理](zh-CN/07.md#sec-7-3)
      - [7.3.1. 以 LLM/VLM 为中心的空间推理](zh-CN/07.md#sec-7-3-1)
      - [7.3.2. 基于 VLA 的空间推理](zh-CN/07.md#sec-7-3-2)
      - [7.3.3. 空间推理中的思维链](zh-CN/07.md#sec-7-3-3)
      - [7.3.4. 面向空间推理的代码/DSL 生成](zh-CN/07.md#sec-7-3-4)
      - [7.3.5. 工具增强推理](zh-CN/07.md#sec-7-3-5)
      - [7.3.6. 检索与记忆增强的空间推理](zh-CN/07.md#sec-7-3-6)
      - [7.3.7. 基于智能体的空间推理](zh-CN/07.md#sec-7-3-7)
      - [7.3.8. 基于世界模型的空间推理](zh-CN/07.md#sec-7-3-8)
    - [7.4. 混合空间推理](zh-CN/07.md#sec-7-4)
    - [7.5. 空间推理基准测试](zh-CN/07.md#sec-7-5)
  - [8. 空间重建与生成](zh-CN/08.md#sec-8)
    - [8.1. 2D 空间生成](zh-CN/08.md#sec-8-1)
      - [8.1.1. 文本到图像生成](zh-CN/08.md#sec-8-1-1)
      - [8.1.2. 2D 空间感知图像生成](zh-CN/08.md#sec-8-1-2)
      - [8.1.3. 2D 空间修补与编辑](zh-CN/08.md#sec-8-1-3)
    - [8.2. 3D 空间重建与生成](zh-CN/08.md#sec-8-2)
      - [8.2.1. 3D 物体合成](zh-CN/08.md#sec-8-2-1)
      - [8.2.2. 3D 场景合成](zh-CN/08.md#sec-8-2-2)
      - [8.2.3. 3D 场景重建](zh-CN/08.md#sec-8-2-3)
      - [8.2.4. 3D 全景合成](zh-CN/08.md#sec-8-2-4)
      - [8.2.5. 3D 场景编辑](zh-CN/08.md#sec-8-2-5)
    - [8.3. 视频空间生成](zh-CN/08.md#sec-8-3)
      - [8.3.1. 文本到视频生成](zh-CN/08.md#sec-8-3-1)
      - [8.3.2. 空间可控视频生成](zh-CN/08.md#sec-8-3-2)
      - [8.3.3. 时间可控视频生成](zh-CN/08.md#sec-8-3-3)
      - [8.3.4. 其他可控视频生成](zh-CN/08.md#sec-8-3-4)
      - [8.3.5. 视频编辑](zh-CN/08.md#sec-8-3-5)
    - [8.4. 运动生成](zh-CN/08.md#sec-8-4)
      - [8.4.1. 人体运动生成](zh-CN/08.md#sec-8-4-1)
      - [8.4.2. 动物运动生成](zh-CN/08.md#sec-8-4-2)
      - [8.4.3. 车辆运动规划](zh-CN/08.md#sec-8-4-3)
      - [8.4.4. 运动编辑](zh-CN/08.md#sec-8-4-4)
    - [8.5. 4D 空间生成](zh-CN/08.md#sec-8-5)
      - [8.5.1. 文本到 4D 生成](zh-CN/08.md#sec-8-5-1)
      - [8.5.2. 图像到 4D 生成](zh-CN/08.md#sec-8-5-2)
      - [8.5.3. 视频到 4D 生成](zh-CN/08.md#sec-8-5-3)
      - [8.5.4. 3D 到 4D 生成](zh-CN/08.md#sec-8-5-4)
      - [8.5.5. 多条件 4D 生成](zh-CN/08.md#sec-8-5-5)
    - [8.6. 世界建模](zh-CN/08.md#sec-8-6)
      - [8.6.1. 表征式世界模型](zh-CN/08.md#sec-8-6-1)
      - [8.6.2. 生成式世界模型](zh-CN/08.md#sec-8-6-2)
      - [8.6.3. 心智世界建模](zh-CN/08.md#sec-8-6-3)
    - [8.7. 程序化与符号空间生成](zh-CN/08.md#sec-8-7)
- [🤖 第四部分 · 应用](#sec-P4)
  - [9. 面向具身系统的空间智能](zh-CN/09.md#sec-9)
    - [9.1. 机器人操作](zh-CN/09.md#sec-9-1)
    - [9.2. 自动驾驶](zh-CN/09.md#sec-9-2)
    - [9.3. 可穿戴 AI 系统](zh-CN/09.md#sec-9-3)
    - [9.4. 空中智能体](zh-CN/09.md#sec-9-4)
    - [9.5. 仓储与工业物流](zh-CN/09.md#sec-9-5)
  - [10. 面向虚拟现实的空间智能](zh-CN/10.md#sec-10)
    - [10.1. AR/VR/XR](zh-CN/10.md#sec-10-1)
    - [10.2. 娱乐](zh-CN/10.md#sec-10-2)
  - [11. 面向地理空间系统的空间智能](zh-CN/11.md#sec-11)
    - [11.1. 数字孪生](zh-CN/11.md#sec-11-1)
    - [11.2. GeoAI](zh-CN/11.md#sec-11-2)
    - [11.3. 航空航天工程](zh-CN/11.md#sec-11-3)
  - [12. 面向生物医学与自然科学的空间智能](zh-CN/12.md#sec-12)
    - [12.1. 医学与临床医疗](zh-CN/12.md#sec-12-1)
    - [12.2. 自然科学](zh-CN/12.md#sec-12-2)
  - [13. 面向智能辅助的空间智能](zh-CN/13.md#sec-13)
    - [13.2. 系统概述](zh-CN/13.md#sec-13-2)
    - [13.3. 关键任务 1：管理物理环境](zh-CN/13.md#sec-13-3)
    - [13.4. 关键任务 2：共同居住与协作](zh-CN/13.md#sec-13-4)
    - [13.5. 关键任务 3：为弱势群体提供支持](zh-CN/13.md#sec-13-5)
    - [13.7. 挑战](zh-CN/13.md#sec-13-7)
  - [14. 面向其他领域的空间智能](zh-CN/14.md#sec-14)
    - [14.1. 建筑、工程与施工](zh-CN/14.md#sec-14-1)
    - [14.2. 体育分析与运动表现](zh-CN/14.md#sec-14-2)
    - [14.3. 文化遗产与考古学](zh-CN/14.md#sec-14-3)
    - [14.4. 海洋与水下系统](zh-CN/14.md#sec-14-4)
    - [14.5. 零售与智能空间](zh-CN/14.md#sec-14-5)
- [🔮 第五部分 · 讨论与未来](#sec-P5)
  - [15. 空间智能需要哪些基础能力？](zh-CN/15.md#sec-15)
    - [15.1. 空间可观测性与可辨识性](zh-CN/15.md#sec-15-1)
    - [15.2. 表征与状态充分性](zh-CN/15.md#sec-15-2)
    - [15.3. 持久世界状态与信念更新](zh-CN/15.md#sec-15-3)
    - [15.4. 预测有效性与物理基础](zh-CN/15.md#sec-15-4)
    - [15.5. 情境化与交互式空间智能](zh-CN/15.md#sec-15-5)
  - [16. 研究空白与未来方向](zh-CN/16.md#sec-16)
    - [16.1. 闭环系统中的研究空白](zh-CN/16.md#sec-16-1)
    - [16.2. 评测基准的不足](zh-CN/16.md#sec-16-2)
    - [16.3. 部署瓶颈](zh-CN/16.md#sec-16-3)
    - [16.4. 未来方向](zh-CN/16.md#sec-16-4)
  - [17. 结论](bib/chapters/17.zh-CN.md)
- [🚀 实用链接](#sec-links)
- [❤️ 引用](#sec-citation)

</details>

<details>
<summary>按研究方向选读</summary>

- **了解空间智能**　从[空间智能的定义](zh-CN/02.md)读起，再看[空间表征的五个时代](zh-CN/01.md#sec-1-2)。
- **研究模型和方法**　从[深度估计](zh-CN/06.md#sec-6-2-1)到[空间推理中的思维链](zh-CN/07.md#sec-7-3-3)，再到[三维场景重建](zh-CN/08.md#sec-8-2-3)和[世界建模](zh-CN/08.md#sec-8-6)。
- **选择评测任务**　打开[空间推理基准表](zh-CN/07.md#sec-7-5)，按模态、视角、数据来源和任务对照不同基准，再查阅[评测基准的不足](zh-CN/16.md#sec-16-2)。

</details>

---

<a name="sec-P1"></a>

# 🏛 第一部分 · 引言与背景

<p align="center">
<img src="assets/part1.jpg" width="90%" alt="空间表征的五个时代：从符号地图到世界模型。">
</p>
<p align="center"><sub><b>图 I.</b> 空间表征的五个时代：从符号地图到世界模型。</sub></p>

| 章节 | 文献 | 英文原文 |
|:---|:---|:---|
| [1. 空间智能：一种新兴的 AI 范式](zh-CN/01.md) | [参考文献](bib/chapters/01.zh-CN.md) | [第 1 章](https://spatial-agi.github.io/read/chapter-1/) |
| [2. 重新审视空间智能的定义](zh-CN/02.md) | [参考文献](bib/chapters/02.zh-CN.md) | [第 2 章](https://spatial-agi.github.io/read/chapter-2/) |
| [3. 本手册的范围与结构](bib/chapters/03.zh-CN.md) | 导读 | [第 3 章](https://spatial-agi.github.io/read/chapter-3/) |

---

<a name="sec-P2"></a>

# 🧱 第二部分 · 空间感知表征：如何描述空间

<p align="center">
<img src="assets/part2.jpg" width="90%" alt="同一对象在图像、深度图、点云、网格、体素、高斯、语言与音频中的表征。">
</p>
<p align="center"><sub><b>图 II.</b> 同一对象在图像、深度图、点云、网格、体素、高斯、语言与音频中的表征。</sub></p>

| 章节 | 文献 | 英文原文 |
|:---|:---|:---|
| [4. 单模态空间表征](zh-CN/04.md) | [参考文献](bib/chapters/04.zh-CN.md) | [第 4 章](https://spatial-agi.github.io/read/chapter-4/) |
| [5. 跨模态空间表征](zh-CN/05.md) | [参考文献](bib/chapters/05.zh-CN.md) | [第 5 章](https://spatial-agi.github.io/read/chapter-5/) |

---

<a name="sec-P3"></a>

# 🧠 第三部分 · 空间智能：从感知到生成

<p align="center">
<img src="assets/part3.jpg" width="90%" alt="以绕过障碍物移动杯子为例，展示感知、推理和生成如何配合。">
</p>
<p align="center"><sub><b>图 III.</b> 以绕过障碍物移动杯子为例，展示感知、推理和生成如何配合。</sub></p>

| 章节 | 文献 | 英文原文 |
|:---|:---|:---|
| [6. 空间感知](zh-CN/06.md) | [参考文献](bib/chapters/06.zh-CN.md) | [第 6 章](https://spatial-agi.github.io/read/chapter-6/) |
| [7. 空间推理](zh-CN/07.md) | [参考文献](bib/chapters/07.zh-CN.md) | [第 7 章](https://spatial-agi.github.io/read/chapter-7/) |
| [8. 空间重建与生成](zh-CN/08.md) | [参考文献](bib/chapters/08.zh-CN.md) | [第 8 章](https://spatial-agi.github.io/read/chapter-8/) |

---

<a name="sec-P4"></a>

# 🤖 第四部分 · 应用

<p align="center">
<img src="assets/part4.jpg" width="90%" alt="在机器人学、扩展现实、地理空间系统、生物医学与辅助技术中的应用。">
</p>
<p align="center"><sub><b>图 IV.</b> 在机器人学、扩展现实、地理空间系统、生物医学与辅助技术中的应用。</sub></p>

| 章节 | 文献 | 英文原文 |
|:---|:---|:---|
| [9. 面向具身系统的空间智能](zh-CN/09.md) | [参考文献](bib/chapters/09.zh-CN.md) | [第 9 章](https://spatial-agi.github.io/read/chapter-9/) |
| [10. 面向虚拟现实的空间智能](zh-CN/10.md) | [参考文献](bib/chapters/10.zh-CN.md) | [第 10 章](https://spatial-agi.github.io/read/chapter-10/) |
| [11. 面向地理空间系统的空间智能](zh-CN/11.md) | [参考文献](bib/chapters/11.zh-CN.md) | [第 11 章](https://spatial-agi.github.io/read/chapter-11/) |
| [12. 面向生物医学与自然科学的空间智能](zh-CN/12.md) | [参考文献](bib/chapters/12.zh-CN.md) | [第 12 章](https://spatial-agi.github.io/read/chapter-12/) |
| [13. 面向智能辅助的空间智能](zh-CN/13.md) | [参考文献](bib/chapters/13.zh-CN.md) | [第 13 章](https://spatial-agi.github.io/read/chapter-13/) |
| [14. 面向其他领域的空间智能](zh-CN/14.md) | [参考文献](bib/chapters/14.zh-CN.md) | [第 14 章](https://spatial-agi.github.io/read/chapter-14/) |

---

<a name="sec-P5"></a>

# 🔮 第五部分 · 讨论与未来

<p align="center">
<img src="assets/part5.jpg" width="90%" alt="即使物品离开视野，家用机器人也要持续跟踪厨房里的变化。">
</p>
<p align="center"><sub><b>图 V.</b> 即使物品离开视野，家用机器人也要持续跟踪厨房里的变化。</sub></p>

| 章节 | 文献 | 英文原文 |
|:---|:---|:---|
| [15. 空间智能需要哪些基础能力？](zh-CN/15.md) | [参考文献](bib/chapters/15.zh-CN.md) | [第 15 章](https://spatial-agi.github.io/read/chapter-15/) |
| [16. 研究空白与未来方向](zh-CN/16.md) | [参考文献](bib/chapters/16.zh-CN.md) | [第 16 章](https://spatial-agi.github.io/read/chapter-16/) |
| [17. 结论](bib/chapters/17.zh-CN.md) | 小结 | [第 17 章](https://spatial-agi.github.io/read/chapter-17/) |

---

<a name="sec-links"></a>

# 🚀 实用链接

[英文手册](https://spatial-agi.github.io/) · [检索手册文献](https://spatial-agi.github.io/explore/literature/) · [BibTeX](bib/refs.bib)

### 综述与延伸阅读

**第一部分 · 引言与背景**

- [大语言模型驱动的跨尺度空间智能综述：具身智能体、智慧城市与地球科学的进展（A Survey of Large Language Model-Powered Spatial Intelligence Across Scales: Advances in Embodied Agents, Smart Cities, and Earth Science）](https://arxiv.org/abs/2504.09848) <!-- 04-25 -->
- [3D 与 4D 世界建模综述（3D and 4D World Modeling: A Survey）](https://arxiv.org/abs/2509.07996) <!-- 09-25 -->
- [人类认知能力：因素分析研究综述（Human Cognitive Abilities: A Survey of Factor-Analytic Studies）](https://doi.org/10.1017/cbo9780511571312) <!-- 93 -->

**第二部分 · 空间感知表征：如何描述空间**

- [基于 Transformer 的视觉分割综述（Transformer-Based Visual Segmentation: A Survey）](https://arxiv.org/abs/2304.09854) <!-- 04-23 -->
- [基于深度学习的人体位姿估计综述（Deep Learning-based Human Pose Estimation: A Survey）](https://arxiv.org/abs/2012.13392) [![Star](https://img.shields.io/github/stars/zczcwh/DL-HPE.svg?style=social&label=Star)](https://github.com/zczcwh/DL-HPE) <!-- 12-20 -->
- [Lock-in 飞行时间（ToF）相机综述（Lock-in Time-of-Flight (ToF) Cameras: A Survey）](https://doi.org/10.1109/jsen.2010.2101060) <!-- 11 -->
- [面向移动机器人导航的视觉综述（Vision for Mobile Robot Navigation: A Survey）](https://doi.org/10.1109/34.982903) <!-- 02 -->
- [机器人抓取与接触：综述（Robotic Grasping and Contact: A Review）](https://doi.org/10.1109/ROBOT.2000.844081) <!-- 00 -->

**第三部分 · 空间智能：从感知到生成**

- [基于 NeRF 与 3DGS 的 3D 编辑综述（A survey on 3D editing based on NeRF and 3DGS）](https://doi.org/10.1007/s11704-025-41176-9) <!-- 26 -->
- [面向 2D 与 3D 人体位姿估计的深度学习综述（A survey on deep learning for 2D and 3D human pose estimation）](https://doi.org/10.1007/s10462-025-11430-4) <!-- 26 -->
- [生成式 3D 外观设计：人工智能生成、分割与编辑综述（Generative 3D appearance design: A survey of generation, segmentation and editing by artificial intelligence）](https://doi.org/10.1093/jcde/qwaf128) <!-- 26 -->
- [面向具身智能的世界模型综合综述（A Comprehensive Survey on World Models for Embodied AI）](https://arxiv.org/abs/2510.16732) <!-- 10-25 -->
- [单目 3D 人体位姿估计研究现状综述：方法、基准与挑战（A Survey of the State of the Art in Monocular 3D Human Pose Estimation: Methods, Benchmarks, and Challenges）](https://doi.org/10.3390/s25082409) <!-- 25 -->
- [前馈式 3D 重建与视角合成进展综述（Advances in Feed-Forward 3D Reconstruction and View Synthesis: A Survey）](https://arxiv.org/abs/2507.14501) <!-- 07-25 -->
- [从 2D 到 3D 认知：通用世界模型概述（From 2D to 3D Cognition: A Brief Survey of General World Models）](https://arxiv.org/abs/2506.20134) <!-- 06-25 -->
- [纯视觉-语言-动作（VLA）模型综合综述（Pure Vision Language Action (VLA) Models: A Comprehensive Survey）](https://arxiv.org/abs/2509.19012) <!-- 09-25 -->
- [基于深度学习的人体位姿估计中报告的挑战：系统综述（Reported Challenges in Deep Learning-Based Human Pose Estimation: A Systematic Review）](https://doi.org/10.1109/ACCESS.2025.3567337) <!-- 25 -->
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
- [DCASE 2019 声事件定位与检测概述与评估（Overview and Evaluation of Sound Event Localization and Detection in DCASE 2019）](https://arxiv.org/abs/2009.02792) <!-- 09-20 -->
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
- [制造业中的数字孪生：范畴化文献综述与归类（Digital Twin in manufacturing: A categorical literature review and classification）](https://doi.org/10.1016/j.ifacol.2018.08.474) <!-- 18 -->
- [面向指尖与手部的可穿戴触觉系统：分类体系、综述与展望（Wearable Haptic Systems for the Fingertip and the Hand: Taxonomy, Review, and Perspectives）](https://doi.org/10.1109/TOH.2017.2689006) <!-- 17 -->
- [计算伦理：面向计算的文献综述（The Ethics of Computing: A Survey of the Computing-Oriented Literature）](https://doi.org/10.1145/2871196) <!-- 16 -->
- [AUV 导航与定位：综述（AUV Navigation and Localization: A Review）](https://doi.org/10.1109/joe.2013.2278891) <!-- 14 -->
- [大象无人机航空调查（Unmanned Aerial Survey of Elephants）](https://doi.org/10.1371/journal.pone.0054700) <!-- 13 -->
- [可穿戴传感器与系统及其康复应用综述（A review of wearable sensors and systems with application in rehabilitation）](https://doi.org/10.1186/1743-0003-9-21) <!-- 12 -->
- [3D 医学图像分割的统计形状模型综述（Statistical shape models for 3D medical image segmentation: A review）](https://doi.org/10.1016/j.media.2009.05.004) <!-- 09 -->
- [智能轮椅：文献综述（Smart wheelchairs: A literature review）](https://doi.org/10.1682/jrrd.2004.08.0101) <!-- 05 -->
- [GLONASS 系统概述（The GLONASS System – An Overview）](https://doi.org/10.1017/s0373463300010675) <!-- 92 -->

<a name="sec-citation"></a>

# ❤️ 引用

如在研究中使用本手册或阅读清单，请引用英文原著。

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

[返回目录](#chapters) · [贡献指南](CONTRIBUTING.zh-CN.md) · [English](https://github.com/spatial-agi/awesome-spatial-intelligence#readme)
